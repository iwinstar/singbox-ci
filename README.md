# sing-box build for aarch64_cortex-a53

A GitHub Actions workflow that builds [sing-box](https://github.com/SagerNet/sing-box) from a stable release tag with a custom set of build tags, targeting `aarch64_cortex-a53`.

The build steps follow the official [`build.yml`](https://github.com/SagerNet/sing-box/blob/v1.14.12/.github/workflows/build.yml).

## Usage

1. Copy `build.yml` to `.github/workflows/` in your repository.
2. Commit it to the default branch. Scheduled runs only work from there.
3. To build on demand, open **Actions**, select **Build**, and click **Run workflow**.
4. Download the files from **Releases** when the run finishes.

| Input | Description | Default |
|---|---|---|
| `version` | sing-box tag, for example `v1.14.12` | Latest stable release |
| `tags` | Comma-separated `with_*` build tags | `DEFAULT_TAGS` (see below) |

## Scheduled builds and releases

The workflow runs daily at 18:17 UTC (02:17 UTC+8). GitHub may delay scheduled runs.

It reads the latest stable release of sing-box (pre-releases are excluded). If this repository has no published release with that tag, it builds and publishes one, using the same tag name.

Manual runs always build. If the release already exists, its files and notes are overwritten.

In public repositories, GitHub disables scheduled workflows after 60 days without repository activity. Re-enable the workflow from the **Actions** tab if that happens.

## Build tags

Default, set by `DEFAULT_TAGS` in the workflow and used for scheduled builds:

```
with_gvisor,with_quic,with_wireguard,with_utls,with_clash_api,with_naive_outbound
```

The workflow also appends:

- `with_musl`, when `with_naive_outbound` is selected.
- Every tag without the `with_` prefix in the upstream `release/DEFAULT_BUILD_TAGS` file (for v1.14.12: `http2legacy`, `badlinkname`, `tfogo_checklinkname0`).

Unknown tags fail the run, which catches typos that Go would otherwise silently ignore. A tag is known if the sing-box source or its `release/DEFAULT_BUILD_TAGS` file references it. `with_gvisor` is removed automatically when building sing-box 1.15 or later. It is kept for 1.14.x, where the default userspace WireGuard stack needs it.

Some optional tags left out of the default: `with_dhcp`, `with_acme`, `with_tailscale`, `with_cloudflared`, `with_usbip`, `with_openvpn`, `with_openconnect`. Add them to the `tags` input if your configuration needs them. See the [build documentation](https://sing-box.sagernet.org/installation/build-from-source/) for what each one does.

## Build modes

| `with_naive_outbound` | Toolchain | CGO |
|---|---|---|
| Included | cronet-go and Chromium musl toolchain | Enabled |
| Omitted | Standard Go toolchain | Disabled |

Both modes are expected to produce a statically linked binary. The workflow checks this and runs `sing-box version` under QEMU before packaging.

The Go version and linker flags are read from the selected sing-box tag.

## Output

- `sing-box-<version>-linux-arm64.tar.gz`: binary and license
- `sing-box_<version>_openwrt_aarch64_cortex-a53.apk`: package for apk-based OpenWrt (25.12)
- `sing-box-apk.pem`: public signing key (only when signing is enabled)
- `SHA256SUMS`: checksums

## Signing the APK

Generate a key pair once, on your own machine:

```sh
openssl ecparam -name prime256v1 -genkey -noout -out apk-private.pem
openssl ec -in apk-private.pem -pubout -out sing-box-apk.pem
```

Add the full contents of `apk-private.pem` as a repository secret named `APK_SIGN_KEY` (**Settings** > **Secrets and variables** > **Actions**). Keep the private key out of the repository. Without the secret, the APK is built unsigned.

## Installation

For signed builds, trust the public key on the router once:

```sh
cp sing-box-apk.pem /etc/apk/keys/
echo /etc/apk/keys/sing-box-apk.pem >> /etc/sysupgrade.conf
apk add ./sing-box_<version>_openwrt_aarch64_cortex-a53.apk
```

For unsigned builds:

```sh
apk add --allow-untrusted ./sing-box_<version>_openwrt_aarch64_cortex-a53.apk
```

Or replace only the binary and keep your existing service scripts (for example, when using homeproxy):

```sh
tar -xzf sing-box-<version>-linux-arm64.tar.gz
cp /usr/bin/sing-box /root/sing-box.bak   # if already installed
cp sing-box-<version>-linux-arm64/sing-box /usr/bin/sing-box
sing-box version
```

## Notes

- The APK is built with the upstream SagerNet packaging script, so its init script and configuration differ from the OpenWrt feed package.
- A later `apk upgrade` may replace this build with the feed version.

## License

sing-box is developed by SagerNet. See the upstream [LICENSE](https://github.com/SagerNet/sing-box/blob/v1.14.12/LICENSE) for its terms.
