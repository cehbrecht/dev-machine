
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_architecture = "amd64"
  config.vm.hostname = "ubuntu-dev"

  # Vagrant manages SSH port forwarding automatically.
  config.vm.usable_port_range = (2200..2999)

  # 100 GB maximum, dynamically allocated
  config.vm.disk :disk, size: "100GB", primary: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "ubuntu-dev"
    vb.memory = 8192
    vb.cpus = 2
    vb.gui = false
  end

  config.vm.provision "shell", inline: <<-'SHELL'
    set -eux

    export DEBIAN_FRONTEND=noninteractive

    apt-get update
    apt-get install -y \
      ca-certificates curl git bzip2 vim \
      byobu fish software-properties-common \
      python3 python3-pip python3-venv \
      datalad git-annex podman pipx

    # Miniforge
    if [ ! -x /opt/conda/bin/conda ]; then
      curl -fsSL \
        https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh \
        -o /tmp/miniforge.sh

      bash /tmp/miniforge.sh -b -p /opt/conda
      rm -f /tmp/miniforge.sh
    fi

    # Make conda available in interactive bash sessions
    cat > /etc/profile.d/miniforge.sh <<'EOF'
export PATH="/opt/conda/bin:$PATH"
EOF

    # Configure conda
    /opt/conda/bin/conda config --system \
      --set channel_priority strict
    /opt/conda/bin/conda config --system \
      --set auto_activate_base false

    # Allow vagrant user to manage conda environments
    chown -R vagrant:vagrant /opt/conda

    # Podman rootless socket
    loginctl enable-linger vagrant
    runuser -u vagrant -- \
      env XDG_RUNTIME_DIR=/run/user/1000 \
      systemctl --user enable --now podman.socket || true

    # podman-compose without system-wide pip changes
    runuser -u vagrant -- pipx install podman-compose || true

    # Ensure fish is listed as a valid shell
    grep -qxF /usr/bin/fish /etc/shells || \
      echo /usr/bin/fish >> /etc/shells

    # Verify
    /opt/conda/bin/conda --version
    podman --version
    git annex version
    datalad --version
  SHELL
end
