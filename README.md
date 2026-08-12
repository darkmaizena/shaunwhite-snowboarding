# Shaun White Snowboarding Server

A reimplementation of the Ubisoft "gatorservice" backend for **Shaun White
Snowboarding** (PS3, `BLUS30178`). The original service is long dead; this lets
the game reach its online content through your own machine to unlock the
following trophy:

> **Generation 2.0**
>
> Thanks for putting a video online. I bet it will totally be the best one on the internet.

## Running

1. Install uv: https://docs.astral.sh/uv/getting-started/installation/
2. Download the project.
3. From the project folder:

```bash
uv sync
cd src
uv run fastapi run --host 0.0.0.0 --port 3074
```

## DNS Redirection

You must redirect `gconnect.ubi.com` to your machine. Example using NextDNS
(Windows): https://gist.github.com/darkmaizena/0a89ab083c18528274982a23b2bc8d1d
