  # створює змінну install_deps з bash-скриптом, вимикає інтерактив (щоб скрипт не зупинявся і не чекав коли я тицну), оновлює пакети, встановлює JDK17.
install_deps = <<-SHELL
  export DEBIAN_FRONTEND=noninteractive
  apt-get update
  apt-get install -y openjdk-17-jdk
SHELL

  # починає конфігурацію VM:
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  # встановлює статичну IP в приватній мережі, щоб я через свій локальний комп міг постукатись в нього 
  config.vm.network "private_network", ip: "192.168.100.100"

  # прописує ресурси VM
  config.vm.provider "virtualbox" do |vb|
    vb.cpus = 2
    vb.memory = "4096"
  end

  # запускає о той скрипт install_deps
  config.vm.provision "shell", inline: install_deps

  # запускає Gradle app
  config.trigger.after :up do |trigger|
    trigger.name = "Start Spring Boot Application"
    trigger.run_remote = {
      inline: "cd /vagrant && ./gradlew bootRun"
    }
  end
end
