# f-core-msg-release

Shared Core interface packages for Ubuntu 22.04 and ROS 2 Humble (ARM64 and AMD64).

## Download

Replace `<lib_ver>` with the package version.

```bash
version='<lib_ver>'; arch=$(case "$(uname -m)" in aarch64) echo arm64 ;; x86_64) echo amd64 ;; *) echo 'Unsupported architecture.' >&2; exit 1 ;; esac) && git clone -b "f-core-msg_${version}_${arch}" --single-branch https://github.com/cocelo-ai/f-core-msg-release.git
```

## Install

After configuring the ROS 2 Humble APT repository, run the install command in the same shell.

```bash
sudo apt install "./f-core-msg-release/f-core-msg_${version}_${arch}.deb"
```
