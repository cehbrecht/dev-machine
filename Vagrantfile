
Vagrant.configure("2") do |config|
  config.vm.box = "alvistack/ubuntu-26.04"
  config.vm.box_architecture = "amd64"
  config.vm.hostname = "ubuntu-dev"

  # Vagrant handles SSH forwarding
  config.vm.usable_port_range = (2200..2999)

  # Dynamically allocated 100 GB virtual disk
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
      byobu fish \
      python3 python3-pip python3-venv \
      pipx podman uidmap slirp4netns fuse-overlayfs

    # Miniforge
    if [ ! -x /opt/conda/bin/conda ]; then
      curl -fsSL \
        https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh \
        -o /tmp/miniforge.sh

      bash /tmp/miniforge.sh -b -p /opt/conda
      rm -f /tmp/miniforge.sh
    fi

    # Conda for interactive Bash sessions
    cat > /etc/profile.d/miniforge.sh <<'EOF'
export PATH="/opt/conda/bin:$PATH"
EOF

    /opt/conda/bin/conda config --system \
      --set channel_priority strict
    /opt/conda/bin/conda config --system \
      --set auto_activate_base false

    # Allow vagrant user to create conda environments
    chown -R vagrant:vagrant /opt/conda

    # Install podman-compose for vagrant user
    runuser -u vagrant -- \
      env HOME=/home/vagrant \
      pipx install --force podman-compose

    # Rootless Podman socket
    loginctl enable-linger vagrant

    # Verify
    /opt/conda/bin/conda --version
    podman --version
    git --version
  SHELL
end
