Vagrant.configure("2") do |config|
	config.vm.box = "ubuntu/jammy64"
	config.vm.hostname = "lamp-server"
	config.vm.network "private_network", ip: "192.168.56.10"

	config.vm.provider "virtualbox" do |vb|
		vb.name = "lamp-server"
		vb.memory = "2048"
		vb.cpus = 2
	end

	config.vm.provision "ansible_local" do |ansible|
	  ansible.provisioning_path    = "/vagrant/ansible"
	  ansible.playbook             = "playbook.yml"
	  ansible.vault_password_file  = "/home/vagrant/vault_pass.txt"
	  ansible.install              = true
	  ansible.verbose              = "v"
	end
end