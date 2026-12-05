# Foundry VTT containerized Helm chart

Helm chart for https://github.com/pgschk/foundryvtt-containerized.

## Usage

[Helm](https://helm.sh) must be installed to use the charts.  Please refer to
Helm's [documentation](https://helm.sh/docs) to get started.

Once Helm has been set up correctly, add the repo as follows:

```
helm repo add pgschk https://helm.gschk.de
```

If you had already added this repo earlier, run `helm repo update` to retrieve
the latest versions of the packages.  You can then run `helm search repo
foundryvtt-containerized` to see the charts.

To install the foundryvtt-containerized chart:

```
helm install my-foundryvtt-containerized pgschk/foundryvtt-containerized \
 --set foundryVTTDownloadURL="<your timed download URL>"
```

On its first start the container downloads FoundryVTT from that URL into
the install volume and unzips it, which takes a minute or two; the pod is
ready once Foundry answers. The URL is only valid for five
minutes, and only needed for that first start: later starts find Foundry in
the install volume.

Without a working install (no URL, or an expired one), the container
serves a page with instructions instead. By default that page counts as
ready, so you can see it. Once your install works, set
`probePath=/api/status`: only a running Foundry answers it, so a broken
install then shows as not ready.

To uninstall the chart:

```
helm delete my-foundryvtt-containerized
```

## Updating FoundryVTT

Minor updates can usually be installed with Foundry's own updater in the
setup screen. Some updates show "Manual Installation Required" instead.
For those, set `foundryVTTDownloadURL` to a fresh timed URL for the new
version and upgrade the release. Whenever the URL changes, the container
downloads it and replaces the installation; the old one is only removed
once the download has succeeded. Your data volume is not touched.

## Running behind an ingress or reverse proxy

Since FoundryVTT 14.371, Foundry rejects WebSocket connections whose
origin doesn't match the address it thinks it serves. Behind a
TLS-terminating ingress the browser then shows `WebSocket connection to
'wss://.../socket.io/...' failed`. Foundry needs `proxySSL: true` and
`proxyPort: 443` in its `Config/options.json`.

When `ingress.enabled` is set and `ingress.tls` is not empty, the chart
sets both for you. For any other setup, such as TLS terminated by a proxy
in front of a plain ingress, set them with `foundryOptions`:

```yaml
foundryOptions:
  proxySSL: true
  proxyPort: 443
```

`foundryOptions` is merged into `options.json` on every start, so these keys
override changes made on Foundry's setup screen. All other keys are kept.
See the
[foundryvtt-containerized README](https://github.com/pgschk/foundryvtt-containerized#running-behind-a-reverse-proxy)
for details.

## Important Helm values

| Helm value                | Description                                                                                   | Example     |
|---------------------------|-----------------------------------------------------------------------------------------------|-------------|
| `foundryVTTDownloadURL`   | Timed Download URL you obtained through your [FoundryVTT.com](https://foundryvtt.com) account | https://... |
| `persistence.installSize` | Size of the volume for the FoundryVTT installation as Kubernetes quantity                       | 2Gi         |
| `persistence.dataSize`    | Size of the volume for your FoundryVTT data as Kubernetes quantity                              | 20Gi        |
| `probePath`               | Page the probes request: `/` (also ready on the instructions page) or `/api/status`             | /api/status |
| `foundryOptions`          | Merged into FoundryVTT's `Config/options.json` on every start; defaults to `proxySSL`/`proxyPort` with a TLS ingress | proxySSL: true |
| `image.digest`            | Optional digest to pin the image build, appended to the tag                                   | sha256:...  |

You can find additional values in [values.yaml](values.yaml)
