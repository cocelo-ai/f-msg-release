# f-msg-release

Shared Core interface packages for Ubuntu 22.04 and ROS 2 Humble (ARM64 and AMD64).

`f-core-msg 0.2.0-2` provides the native DDS `vector_obs` topic type `core_dds::VectorObs` and the matching ROS 2 interfaces.

## Download

```bash
version=0.2.0-2
arch=$(case "$(uname -m)" in aarch64) echo arm64 ;; x86_64) echo amd64 ;; *) echo 'Unsupported architecture.' >&2; exit 1 ;; esac)
git clone --branch "f-core-msg_${version}_${arch}" --single-branch https://github.com/cocelo-ai/f-msg-release.git
```

## Install

After configuring the ROS 2 Humble APT repository, run the install command in the same shell.

```bash
(cd f-msg-release && sha256sum --check SHA256SUMS)
sudo apt install "./f-msg-release/f-core-msg_${version}_${arch}.deb"
```
