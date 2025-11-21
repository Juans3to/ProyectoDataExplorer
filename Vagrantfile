# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-22.04"
  config.vm.box_version = "202508.03.0"

  # --- VM: Controller (para instalar Ansible manualmente) ---
  config.vm.define "Controller" do |controller|
    controller.vm.hostname = "Controller"
    controller.vm.network "private_network", ip: "192.168.100.2"
    controller.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end

    controller.vm.provision "shell", inline: <<-SHELL
      echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
      echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null
    SHELL
  end

  # --- VM: Web (Nginx + Node Exporter) ---
  config.vm.define "web" do |web|
    web.vm.hostname = "web"
    web.vm.network "private_network", ip: "192.168.100.3"
    web.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end

    web.vm.provision "shell", inline: <<-SHELL
      echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
      echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null
    SHELL
  end

  # --- VM: VmMonitoreo (Prometheus + Grafana) ---
  config.vm.define "VmMonitoreo" do |monitor|
    monitor.vm.hostname = "VmMonitoreo"
    monitor.vm.network "private_network", ip: "192.168.100.4"
    monitor.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end

    monitor.vm.provision "shell", inline: <<-SHELL
      echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
      echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null
    SHELL
  end
end


