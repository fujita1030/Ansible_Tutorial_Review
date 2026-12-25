FROM debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y openssh-server python3 sudo \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash ansible \
    && echo "ansible:$(cat /proc/sys/kernel/random/uuid)" | chpasswd \
    && echo 'ansible ALL=(ALL) NOPASSWD:ALL' \
        > /etc/sudoers.d/ansible \
    && chmod 440 /etc/sudoers.d/ansible

RUN mkdir -p /run/sshd \
    && rm -f /etc/ssh/ssh_host_* \
    && printf '%s\n' \
        'PubkeyAuthentication yes' \
        'PasswordAuthentication no' \
        'KbdInteractiveAuthentication no' \
        'PermitRootLogin no' \
        > /etc/ssh/sshd_config.d/00-lab.conf

CMD ["sh", "-c", "ssh-keygen -A && exec /usr/sbin/sshd -D -e"]