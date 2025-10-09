Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "ubunti"

  # Forward SSH (optional, still can use vagrant ssh)
  config.vm.network "forwarded_port", guest: 22, host: 2222, auto_correct: true

  # VM resources
  config.vm.provider "virtualbox" do |vb|
    vb.name = "ubunti"
    vb.memory = "8192"
    vb.cpus = 2

    # TODO: Resize disk to 100 GB (dynamic)
    # vb.customize ["modifyhd", :id, "--resize", 100000]
  end

  # Provisioning script
  config.vm.provision "shell", inline: <<-SHELL
    set -eux

    # Update packages
    sudo apt-get update -y
    sudo apt-get install -y git curl bzip2 vim byobu fish software-properties-common python3-pip datalad git-annex

    # Install Miniforge (Conda base env)
    if [ ! -d "/opt/conda" ]; then
      curl -L -o Miniforge3.sh \
        https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
      sudo bash Miniforge3.sh -b -p /opt/conda
      rm Miniforge3.sh

      # Make Conda available system-wide
      sudo ln -s /opt/conda/etc/profile.d/conda.sh /etc/profile.d/conda.sh
      echo ". /opt/conda/etc/profile.d/conda.sh" >> /home/vagrant/.bashrc
      echo "conda activate base" >> /home/vagrant/.bashrc
      sudo chown -R vagrant:vagrant /opt/conda
    fi

    # Auto-start byobu for vagrant ssh sessions
    grep -qxF '[[ $- == *i* ]] && byobu' /home/vagrant/.bashrc || \
      echo '[[ $- == *i* ]] && byobu' >> /home/vagrant/.bashrc

    # Add fish to /etc/shells
    if ! grep -qxF '/usr/bin/fish' /etc/shells; then
      echo '/usr/bin/fish' | sudo tee -a /etc/shells
    fi

    # Configure Conda
    /opt/conda/bin/conda config --system --add channels conda-forge
    /opt/conda/bin/conda config --system --set channel_priority strict
    /opt/conda/bin/conda config --system --set auto_activate_base true
    /opt/conda/bin/conda config --system --set show_channel_urls true
    /opt/conda/bin/conda config --system --set auto_update_conda true

    # Install Podman
    sudo apt-get install -y podman

    # Enable Podman socket for rootless usage
    systemctl --user enable podman.socket || true

    # Install podman-compose
    sudo pip3 install podman-compose

    # Verify installations
    podman --version
    podman-compose --version
  SHELL
end
