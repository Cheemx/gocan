# Learning to Create a Container from Scratch Using Linux Namespaces and Cgroups

This document outlines my learning process for creating a Linux container from scratch using `cgroups` and `namespaces`. The implementation requires a **Virtual Machine** running **Ubuntu**, as WSL and Windows environments do not support the necessary kernel features.

## Prerequisites

The following components are required for this implementation:

1. A **Virtual Machine** running **Ubuntu**
2. Terminal access with root privileges

## Implementation Process

### 1. Directory Structure Preparation

The first step involves creating the necessary directories for the container filesystem:

```bash
mkdir -p /tmp/container-1/{lower,upper,work,merged}
cd /tmp/container-1
```

**Rationale for `/tmp` Usage:**
The `/tmp` directory is automatically cleared upon system reboot, making it suitable for temporary container creation while preventing system clutter.

### 2. Alpine Minirootfs Acquisition

The next phase requires downloading the Alpine Linux minirootfs, which provides a minimal filesystem containing essential UNIX utilities:

```bash
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-3.20.3-x86_64.tar.gz -C lower
```

### 3. OverlayFS Filesystem Mounting

The implementation utilizes OverlayFS to combine the filesystem layers. OverlayFS functions as a union mount filesystem that merges multiple directories into a unified view:

```bash
sudo mount -t overlay overlay -o lowerdir=lower,upperdir=upper,workdir=work merged
```

Mount verification can be performed through directory listing:

```bash
ls
```

Expected output:
```
alpine-minirootfs-3.20.3-x86_64.tar.gz  lower  merged  upper  work
```

### 4. Merged Directory Navigation

The `merged` directory serves as the container's root filesystem location:

```bash
cd merged && ls
```

The expected directory structure includes:
```
bin  etc   lib   mnt  proc  run   srv  tmp  var
dev  home  media  opt  root  sbin  sys  usr
```

### 5. Cgroup Implementation for Resource Control

Resource consumption limitation requires the creation of a **cgroup** (control group):

```bash
sudo mkdir -p /sys/fs/cgroup/gocan.slice/gocan
cd /sys/fs/cgroup/gocan.slice/gocan
```

CPU and memory configuration modification is enabled through:

```bash
sudo -- sh -c 'echo "+memory +cpu" > cgroup.subtree_control'
```

Resource limits are established as follows:

```bash
sudo -- sh -c 'echo "10000 100000" > cpu.max'
sudo -- sh -c 'echo "500M" > memory.max'
sudo -- sh -c 'echo "0" > memory.swap.max'
```

Cgroup configuration verification:

```bash
ls
```

The output should display cgroup-related files including `cpu.max`, `memory.max`, and associated configuration files.

### 6. Process Addition to Cgroup

The current process is added to the created cgroup:

```bash
echo $$ > /sys/fs/cgroup/gocan.slice/gocan/cgroup.procs
```

### 7. Namespace Creation

Namespaces provide resource isolation capabilities. The implementation creates new namespaces for UTS (hostname), PID, mount, network, IPC, and cgroup isolation:

```bash
sudo -i
unshare \
    --uts \
    --pid \
    --mount \
    --mount-proc \
    --net \
    --ipc \
    --cgroup \
    --fork \
    /bin/bash
```

### 8. Isolation Verification

#### 8.1 UTS Namespace Verification

The UTS namespace functionality can be verified through hostname modification:

```bash
hostname
hostname gocan
hostname
```

The hostname should transition from `UBUNTU` to `gocan`, demonstrating successful UTS namespace isolation.

#### 8.2 PID Namespace Verification

The container maintains its own PID namespace. Process examination within the container:

```bash
ps
```

Expected output showing PID namespace isolation:
```
PID TTY          TIME CMD
  1 pts/1    00:00:00 bash
 11 pts/1    00:00:00 ps
```

#### 8.3 Host System Process Verification

The host system maintains a separate process namespace:

```bash
ps
```

Host system output example:
```
PID TTY          TIME CMD
 3777 pts/2    00:00:00 bash
 3835 pts/2    00:00:00 ps
```

### 9. Summary

This implementation demonstrates the successful creation of a container using Linux kernel features including cgroups and namespaces. The key understanding gained is that containers represent kernel-level process isolation mechanisms rather than virtualization technologies, utilizing cgroups for resource control and namespaces for process isolation.

### Additional Learning Resources

Further exploration of Linux container technologies can be pursued through the following resource:

[Linux Container from Scratch](https://michalpitr.substack.com/p/linux-container-from-scratch)