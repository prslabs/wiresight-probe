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

## Sizing

Starting points (Linux, amd64 or arm64, Docker 20.10+ or the native binary). The agent itself idles at about
10 MB of RAM; captured packets are streamed to Wiresight Desktop, not written to the probe's disk.

| Use | vCPU | RAM | Disk | Network |
| --- | --- | --- | --- | --- |
| Tests and 24/7 monitors only (latency, TWAMP, cloud check, path trace, speed test) | 1 | 256 MB | 1 GB | any |
| + live capture streaming up to ~300 Mbps | 2 | 1 GB | 2 GB | uplink to the desktop ≥ the captured traffic |
| Continuous capture near 1 Gbps or more | 4 | 2 GB | 2 GB | dedicated capture NIC (mirror/SPAN port) |

A Raspberry Pi 4/5 or a 1 vCPU cloud VM fits the first row. Speed tests and live streaming use real bandwidth:
streaming sends the captured traffic (minus what a capture filter drops) to the desktop. In a VM, allow
promiscuous mode on the virtual switch/port group if the probe should see mirrored traffic.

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
