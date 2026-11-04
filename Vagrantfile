
# Ubuntu 24.04 LTS development VM
# macOS Intel + VirtualBox 7.2 + Vagrant 2.4

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_architecture = "amd64"
  config.vm.hostname = "ubuntu-dev"

  # SSH forwarding managed automatically by Vagrant
  config.vm.usable_port_range = (2200..2999)

  # --------------------------------------------------
  # Shared folder: macOS project directory -> Ubuntu
  # --------------------------------------------------
  config.vm.synced_folder ".", "/vagrant",
    type: "virtualbox",
    create: true

  # Dynamically allocated disk, maximum 100 GB
  config.vm.disk :disk, size: "100GB", primary: true

  # --------------------------------------------------
  # VirtualBox configuration
  # --------------------------------------------------
  config.vm.provider "virtualbox" do |vb|
    vb.name = "ubuntu-dev"
    vb.memory = 8192
    vb.cpus = 2
    vb.gui = false
  end

  # --------------------------------------------------
  # System provisioning
  # --------------------------------------------------
  config.vm.provision "shell", inline: <<-'SHELL'
    set -eux
    export DEBIAN_FRONTEND=noninteractive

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

    # ------------------------------------------------
    # VirtualBox Guest Additions
    # ------------------------------------------------
    apt-get install -y \
      virtualbox-guest-utils \
      virtualbox-guest-dkms

    # Allow vagrant user to access shared folders
    usermod -aG vboxsf vagrant

    # ------------------------------------------------
    # Miniforge
    # ------------------------------------------------
    if [ ! -x /opt/conda/bin/conda ]; then
      curl -fsSL \
        https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh \
        -o /tmp/miniforge.sh

      bash /tmp/miniforge.sh -b -p /opt/conda
      rm -f /tmp/miniforge.sh
    fi

    # Make conda available in login shells
    cat > /etc/profile.d/miniforge.sh <<'EOF'
export PATH="/opt/conda/bin:$PATH"
EOF

    # Conda configuration
    /opt/conda/bin/conda config --system \
      --set channel_priority strict

    /opt/conda/bin/conda config --system \
      --set auto_activate_base false

    /opt/conda/bin/conda config --system \
      --set show_channel_urls true

    # Allow vagrant user to manage environments
    chown -R vagrant:vagrant /opt/conda

    # Enable conda in interactive Bash sessions
    grep -qxF \
      'source /opt/conda/etc/profile.d/conda.sh' \
      /home/vagrant/.bashrc || \
      echo 'source /opt/conda/etc/profile.d/conda.sh' \
      >> /home/vagrant/.bashrc

    # ------------------------------------------------
    # Podman and podman-compose
    # ------------------------------------------------
    loginctl enable-linger vagrant

    runuser -u vagrant -- \
      env HOME=/home/vagrant \
      pipx install podman-compose || true

    # Add pipx applications to PATH
    grep -qxF \
      'export PATH="$HOME/.local/bin:$PATH"' \
      /home/vagrant/.bashrc || \
      echo 'export PATH="$HOME/.local/bin:$PATH"' \
      >> /home/vagrant/.bashrc

    # ------------------------------------------------
    # Fish shell
    # ------------------------------------------------
    grep -qxF /usr/bin/fish /etc/shells || \
      echo /usr/bin/fish >> /etc/shells

    # Byobu installed, but not started automatically

    # ------------------------------------------------
    # Verification
    # ------------------------------------------------
    /opt/conda/bin/conda --version
    podman --version
    git --version
    python3 --version
    fish --version

  SHELL
end
