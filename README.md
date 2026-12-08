# f-core-msg-release

Ubuntu 22.04 · ROS 2 Humble packages for the shared COCELO F Core interfaces.

| Architecture | Release branch |
| --- | --- |
| ARM64 (Jetson) | [f-core-msg_0.2.0-1_arm64](https://github.com/cocelo-ai/f-core-msg-release/tree/f-core-msg_0.2.0-1_arm64) |
| AMD64 | [f-core-msg_0.2.0-1_amd64](https://github.com/cocelo-ai/f-core-msg-release/tree/f-core-msg_0.2.0-1_amd64) |

## Install

Set up the ROS 2 Humble APT repository, then check out the release branch for your architecture.

```sh
arch=$(dpkg --print-architecture)
git clone --single-branch --branch "f-core-msg_0.2.0-1_${arch}" https://github.com/cocelo-ai/f-core-msg-release.git
cd f-core-msg-release
sha256sum -c SHA256SUMS
sudo apt install "./f-core-msg_0.2.0-1_${arch}.deb"
```

The package provides the existing `core` ROS 2 types and the `core_dds` raw DDS types.

Source revision for this build: [15438eb](https://github.com/cocelo-ai/f-core-msg/commit/15438eb3642f5b642cfcbadcaa21f406697d81d3).
