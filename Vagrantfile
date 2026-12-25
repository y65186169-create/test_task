Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "202510.26.0"
  config.vm.box_architecture = "amd64"
  config.vm.hostname = "git"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "git-service"
    vb.cpus = 2
    vb.memory = 4096
  end

  config.vm.provision "file", source: "ansible/.", destination: "/home/vagrant/ansible"
  config.vm.provision "shell", inline: <<-SHELL
    set -eu
    if ! command -v ansible-playbook >/dev/null; then
      apt-get update
      DEBIAN_FRONTEND=noninteractive apt-get install -y ansible
    fi
    cd /home/vagrant/ansible
    ansible-playbook -i localhost, -c local site.yml
  SHELL
end
