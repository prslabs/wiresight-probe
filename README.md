# Wiresight Probe

Remote probe agent for [Wiresight](https://wiresight.prslabs.tech) — network forensics and monitoring.
Put a probe in a branch office, data center or cloud VPC and control it from Wiresight Desktop:
latency and TWAMP tests, speed tests, cloud/SaaS checks, path trace, app QoE and live packet capture
streamed (TLS-encrypted) to your desktop.

This repository only hosts the public documentation and the container image. Releases are built from
the Wiresight source.

## Container (Linux, amd64 / arm64)

```bash
docker pull ghcr.io/prslabs/wiresight-probe:latest
```

The easiest way to start a probe is to copy the ready-made command from **Live Stream & Probes** in
Wiresight Desktop: it already contains your hub address, token and TLS fingerprint. It looks like this:

```bash
docker run -d --name wiresight-probe --restart unless-stopped \
  --network host --cap-drop ALL --cap-add NET_RAW --cap-add NET_ADMIN \
  --read-only --tmpfs /tmp -v wiresight-probe-data:/data \
  -e WIRESIGHT_HUB_URL=wss://<desktop-ip>:57013/probe \
  -e WIRESIGHT_PROBE_TOKEN=<token> \
  -e WIRESIGHT_PCAP_RECEIVER=<desktop-ip>:57012 \
  -e WIRESIGHT_DESKTOP_FINGERPRINT=<sha256> \
  -e WIRESIGHT_PROBE_ID=probe-01 -e WIRESIGHT_SITE=HQ \
  -e WIRESIGHT_API_URL=https://wiresight.prslabs.tech \
  ghcr.io/prslabs/wiresight-probe:latest
```

Without `WIRESIGHT_LICENSE_KEY` the probe prints a login code in its log (`docker logs wiresight-probe`):
open the link, sign in to your Wiresight account and approve it. Keep the `/data` volume: it holds the
device id and license, so a recreated container does not use another seat.

Tags: `latest` (newest stable), `X.Y.Z`, `X.Y`.

Prefer Docker Compose? Download [`docker-compose.yml`](docker-compose.yml) and [`.env.example`](.env.example),
copy `.env.example` to `.env`, fill it in and run `docker compose up -d`.

## Native binaries

Linux, macOS and Windows builds of the same agent are on the download page:
<https://wiresight.prslabs.tech/#download>. Each release folder has a `SHA256SUMS.txt`.

## Requirements

| Option | Why |
| --- | --- |
| `--network host` | capture sees the host's real interfaces; path trace and TWAMP use the host IP |
| `--cap-add NET_RAW` | packet capture and ICMP |
| `--cap-add NET_ADMIN` | promiscuous mode for capture |

The agent runs as a non-root user (uid 10001). Do not add `--security-opt no-new-privileges`: it disables
the file capabilities that let the agent capture.

On macOS/Windows Docker Desktop the container only sees the Docker VM's network; use the native binary to
monitor the laptop itself.

## Main settings

| Variable | Purpose |
| --- | --- |
| `WIRESIGHT_HUB_URL` | Probe Hub in Wiresight Desktop (`wss://…:57013/probe`) |
| `WIRESIGHT_PROBE_TOKEN` | Hub token |
| `WIRESIGHT_PCAP_RECEIVER` | Live capture receiver (`<desktop-ip>:57012`) |
| `WIRESIGHT_DESKTOP_FINGERPRINT` | Pins the desktop's TLS certificate |
| `WIRESIGHT_PROBE_ID`, `WIRESIGHT_SITE` | Stable probe id and site label |
| `WIRESIGHT_IFACE` | Capture interface (default `any`) |
| `WIRESIGHT_API_URL`, `WIRESIGHT_LICENSE_KEY` | Wiresight account licensing |

## Support

support@wiresight.prslabs.tech · <https://wiresight.prslabs.tech/legal/kontak.html>

© PT Faharas Datatech Solusi. The image is provided for use with a Wiresight subscription; see the
[terms of service](https://wiresight.prslabs.tech/legal/syarat.html).
