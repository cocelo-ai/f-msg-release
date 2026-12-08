# f-core-msg-release

Shared Core interface package for Ubuntu 22.04 and ROS 2 Humble (ARM64).

## Download

```bash
git clone -b "f-core-msg_0.2.0-1_arm64" --single-branch https://github.com/cocelo-ai/f-core-msg-release.git
```

## Install

Install the package after configuring the ROS 2 Humble APT repository.

```bash
cd f-core-msg-release
sha256sum -c SHA256SUMS
sudo apt install "./f-core-msg_0.2.0-1_arm64.deb"
```

Built from [f-core-msg `15438eb`](https://github.com/cocelo-ai/f-core-msg/commit/15438eb3642f5b642cfcbadcaa21f406697d81d3).
