# -*- mode: ruby -*-
# HEAVY lab: Katello needs >= 20 GB RAM and a first install takes 20-40 min. Only usable on a
# workstation that can spare it; the real deploy path is a Proxmox VM (provision_vm_enabled).
Vagrant.configure("2") do |config|
  config.vm.box = "almalinux/9"
  config.vm.hostname = "foreman-katello-test"
  config.vm.network :private_network, ip: "10.99.0.41"
  config.vm.provider :libvirt do |libvirt|
    libvirt.driver = "kvm"
    libvirt.uri    = "qemu:///system"
    libvirt.memory = 20480
    libvirt.cpus   = 6
    libvirt.machine_virtual_size = 100
  end
end
