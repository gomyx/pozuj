# pozuj

Dockerfile size auditor CLI: pozuj takes a built image and works out which instruction is responsible for each megabyte.

## Why the usual listing is not enough

`docker history` prints a size per layer, but it cannot say that 400 MB of one layer is a package cache, or that a later `rm` hid a file without reclaiming anything. Both cases make an image heavy while the Dockerfile looks tidy.

## Usage

```sh
docker save web:dev | pozuj -
```

```
layer  size     instruction                       waste
3      612 MB   RUN apt-get install build-essen…  apt lists 41 MB
5      388 MB   COPY . /app                       .git 290 MB
7      0 B      RUN rm -rf /app/.git              hides 290 MB, frees nothing
9      121 MB   RUN pip install -r reqs.txt       wheel cache 77 MB
```

Row seven is the classic mistake. Deleting in a new layer writes a marker on top; the bytes underneath still ship to every host that pulls the image.

## What counts as waste

- Package manager caches for apt, apk, dnf, pip, npm and cargo.
- Version control folders.
- Files written in one layer and overwritten or removed in a later one.
- Identical content stored twice under different paths.
- Debug symbols in shared objects, reported separately because removing them is a judgement call.

## Install

pozuj is one Python file using `tarfile` and `hashlib`, so Python 3.10 is all it asks for. It does not talk to the Docker daemon; you give it an archive, which also means archives produced by podman or buildah work the same way.

## Options

| Option | Meaning |
|---|---|
| `--min 5M` | ignore findings smaller than this |
| `--tree 7` | show the directory breakdown of one layer |
| `--budget 500M` | exit 1 when the final image is larger |
| `--diff old.tar` | compare two builds layer by layer |
| `--keep-symbols` | leave debug information out of the report |

## Fixing what it finds

Join cleanup to the command that made the mess, on one `RUN` line. Better still, compile in one stage and copy only the results into a slim second stage. A `.dockerignore` listing `.git`, virtual environments and local build output usually removes the largest single item with four lines of text.

## In a pipeline

A budget check after the build stops slow growth, the kind nobody notices until a deploy takes six minutes. Set the number slightly above today's size and lower it when you make progress.

## Limits

Compressed transfer size depends on the registry and is not shown; the figures are bytes on disk after unpacking. Squashed images have one layer, so attribution to instructions is lost and pozuj says so instead of inventing it. Multi platform manifests must be saved one architecture at a time.

## Reading the tree view

`--tree` lists directories by size with a column showing how much of each was added by that layer and how much was inherited. A folder that appears in several layers with similar figures is being rewritten each time, often by a recursive `chown`, which copies every file it touches. Setting ownership during the `COPY` instruction with `--chown` avoids the duplicate entirely.

Base image layers are listed too but marked as inherited. You rarely control them, so they are left out of the waste total.
