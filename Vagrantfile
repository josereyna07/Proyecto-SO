Vagrant.configure("2") do |config|
  config.vbguest.auto_update = false if Vagrant.has_plugin?("vagrant-vbguest")
  config.vm.synced_folder ".", "/vagrant", type: "virtualbox"
  
  config.vm.boot_timeout = 900
  config.ssh.insert_key = false
  config.vm.box_check_update = false
  
  config.vm.define "webserver" do |web|
    web.vm.box = "ubuntu/focal64"
    web.vm.hostname = "webserver"
    
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port", guest: 80, host: 8080
    web.vm.network "forwarded_port", guest: 9100, host: 9100
    
    web.vm.provider "virtualbox" do |vb|
      vb.name = "DataExplorer-WebServer"
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
      vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
      vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
    end
    
    web.vm.provision "shell", inline: <<-SHELL
      apt-get update -qq
      apt-get install -y ansible
    SHELL
    
    web.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "/vagrant/ansible/playbook.yml"
      ansible.limit = "webserver"
      ansible.inventory_path = "/vagrant/ansible/inventory"
      ansible.install = false
      ansible.verbose = true
    end
  end

  config.vm.define "monitoring" do |mon|
    mon.vm.box = "ubuntu/focal64"
    mon.vm.hostname = "monitoring"
    
    mon.vm.network "private_network", ip: "192.168.56.11"
    mon.vm.network "forwarded_port", guest: 9090, host: 9090
    mon.vm.network "forwarded_port", guest: 3000, host: 3000
    
    mon.vm.provider "virtualbox" do |vb|
      vb.name = "DataExplorer-Monitoring"
      vb.memory = "2048"
      vb.cpus = 2
      vb.gui = false
      vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
      vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
    end
    
    mon.vm.provision "shell", inline: <<-SHELL
      apt-get update -qq
      apt-get install -y ansible
    SHELL
    
    mon.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "/vagrant/ansible/playbook.yml"
      ansible.limit = "monitoring"
      ansible.inventory_path = "/vagrant/ansible/inventory"
      ansible.install = false
      ansible.verbose = true
    end
  end
end