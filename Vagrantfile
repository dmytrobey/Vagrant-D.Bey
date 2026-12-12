install_deps = <<-SHELL
  export DEBIAN_FRONTEND=noninteractive
  apt-get update
  apt-get install -y openjdk-17-jdk
SHELL

Vagrant.configure("2") do |config|
  # Base OS Box
  config.vm.box = "ubuntu/jammy64"

  # Private Networking
  config.vm.network "private_network", ip: "192.168.100.100"

  # VirtualBox Hardware Resources
  config.vm.provider "virtualbox" do |vb|
    vb.cpus = 2
    vb.memory = "4096"
  end

  # Provisioning via inline shell script variable
  config.vm.provision "shell", inline: install_deps

  # Trigger to start the Gradle application inside the guest after 'vagrant up'
  config.trigger.after :up do |trigger|
    trigger.name = "Start Spring Boot Application"
    trigger.run_remote = {
      inline: "cd /vagrant && ./gradlew bootRun"
    }
  end
end
