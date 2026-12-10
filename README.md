# f-msg-release

`f-core-msg 0.2.0-2` for Ubuntu 22.04 and ROS 2 Humble (amd64). It includes the `vector_obs` DDS interface and matching ROS 2 messages.

```bash
git clone --branch f-core-msg_0.2.0-2_amd64 --single-branch https://github.com/cocelo-ai/f-msg-release.git
cd f-msg-release
sha256sum --check SHA256SUMS
sudo apt install ./f-core-msg_0.2.0-2_amd64.deb
```

Configure the ROS 2 Humble APT repository before installing. [f-msg source at 64f9742](https://github.com/cocelo-ai/f-msg/commit/64f9742c75b5eef0110af079367b406844609d16)
