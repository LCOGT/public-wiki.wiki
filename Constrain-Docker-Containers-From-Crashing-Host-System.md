If you have lot's of heavy Docker containers running, you might run into system reliability issues like halts and freezes.

On a Systemd based Linux distro, you can constrain these containers to give priority to the host system by putting them in
a separate Cgroup.

First, create a slice/cgroup for these containers:

```sh
sudo systemctl edit container.slice --full --force
```

```
[Unit]
Description=For running containers

[Slice]

# Tweak this according to your CPU layout.
# On my machine I have 8 cores.
# I'd like to keep 2 cores free from any containers.
# All other cores can be utilized 100% each.
CPUAccounting=on
CPUWeight=idle
AllowedCPUs=0-5
CPUQuota=600%


# Tweak this to your available memory.
MemoryAccounting=on
MemoryHigh=9.5G
MemoryMax=10G
# Disabling swap is a good idea
MemorySwapMax=0

IOAccounting=on

# Tweak this according to your disk layout
# I'm giving this slice the lowest priority to my SSD w/ a target latency of 100ms or less
IODeviceWeight=/dev/nvme0n1 1
IODeviceLatencyTargetSec=/dev/nvme0n1 100ms
```

Reload systemd:

```sh
systemctl daemon-reload
```

Configure Docker to use this slice by editing `/etc/docker/daemon.json`:

```json
{
 "cgroup-parent": "container.slice"
}
```

And restart Docker:

```sh
systemctl restart docker
```
