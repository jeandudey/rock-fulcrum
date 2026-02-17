<!--
# SPDX-FileCopyrightText: 2026 Jean-Pierre De Jesus DIAZ <me@jeandudey.tech>
#
# SPDX-License-Identifier: GPL-3.0-or-later
-->

# Fulcrum rock

A distroless rock image for [Fulcrum](https://github.com/cculianu/Fulcrum).

## Usage

```bash
docker pull ghcr.io/jeandudey/fulcrum:latest
docker run -it ghcr.io/jeandudey/fulcrum:latest
```

The image expects the configuration to be at:

```
/etc/fulcrum/fulcrum.conf
```

From where you can set the `datadir` to whatever value suits you, I recommend
using:

```
datadir=/var/lib/fulcrum
```

## Size

The goal of this image is to reduce size and attack surface by having less
components in the final image, in comparation, the original Dockerfile from
the Fulcrum repository is about 232 MB and this image is around 109 MB.
