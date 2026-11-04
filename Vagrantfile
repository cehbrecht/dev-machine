
# Ubuntu 24.04 LTS development VM
# Intel macOS / VirtualBox / Vagrant

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_architecture = "amd64"
  config.vm.hostname = "ubuntu-dev"

  # Vagrant manages SSH forwarding automatically.
  config.vm.usable_port_range = (2200..2999)

  # Disable default shared folder to avoid Guest Additions issues.
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # Dynamically allocated disk, up to 100 GB.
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

    # --------------------------------------------------
    # System packages
    # --------------------------------------------------
    apt-get update
    apt-get install -y \
      ca-certificates \
      curl \
      git \
      bzip2 \
      vim \
      byobu \
      fish \
      software-properties-common \
      python3 \
      python3-pip \
      python3-venv \
      pipx \
      podman \
      uidmap \
      slirp4netns \
      fuse-overlayfs

    # --------------------------------------------------
    # Miniforge (Conda)
    # --------------------------------------------------
    if [ ! -x /opt/conda/bin/conda ]; then
      curl -fsSL \
        https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh \
        -o /tmp/miniforge.sh

      bash /tmp/miniforge.sh -b -p /opt/conda
      rm -f /tmp/miniforge.sh
    fi

    # Conda available in interactive login shells
    cat > /etc/profile.d/miniforge.sh <<'EOF'
export PATH="/opt/conda/bin:$PATH"
EOF

    # Configure Conda
    /opt/conda/bin/conda config --system \
      --set channel_priority strict

    /opt/conda/bin/conda config --system \
      --set auto_activate_base false

    /opt/conda/bin/conda config --system \
      --set show_channel_urls true

    # Let vagrant user manage conda environments
    chown -R vagrant:vagrant /opt/conda

    # Enable conda for normal interactive Bash shells
    grep -qxF \
      'source /opt/conda/etc/profile.d/conda.sh' \
      /home/vagrant/.bashrc || \
      echo 'source /opt/conda/etc/profile.d/conda.sh' \
      >> /home/vagrant/.bashrc

    # --------------------------------------------------
    # Podman and podman-compose
    # --------------------------------------------------

    # Enable lingering for rootless Podman services
    loginctl enable-linger vagrant

    # Install podman-compose with pipx as vagrant user
    runuser -u vagrant -- \
      env HOME=/home/vagrant \
      pipx install podman-compose || true

    # Ensure pipx applications are on PATH
    grep -qxF \
      'export PATH="$HOME/.local/bin:$PATH"' \
      /home/vagrant/.bashrc || \
      echo 'export PATH="$HOME/.local/bin:$PATH"' \
      >> /home/vagrant/.bashrc

    # --------------------------------------------------
    # Shell utilities
    # --------------------------------------------------

    # Ensure fish is registered as a login shell
    grep -qxF /usr/bin/fish /etc/shells || \
      echo /usr/bin/fish >> /etc/shells

    # Byobu is installed but not auto-started.

    # --------------------------------------------------
    # Verification
    # --------------------------------------------------
    /opt/conda/bin/conda --version
    podman --version
    git --version
    python3 --version
    fish --version

  SHELL
end
