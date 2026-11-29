require "fileutils"

IMAGE_NAME = "bento/debian-13"

# Automaticky vygeneruje SSH klíč do složky .ssh v projektu, pokud ještě neexistuje
ssh_dir  = File.join(__dir__, ".ssh")
key_path = File.join(ssh_dir, "id_rsa")

unless File.exist?("#{key_path}.pub")
  FileUtils.mkdir_p(ssh_dir)
  puts "SSH klíč nenalezen, generuji nový: #{key_path}"
  ok = system("ssh-keygen", "-t", "rsa", "-b", "4096", "-f", key_path, "-N", "")
  abort "Nepodařilo se vygenerovat SSH klíč (je nainstalovaný OpenSSH klient?)" unless ok
end

Vagrant.configure("2") do |config|
  config.ssh.insert_key = false

  config.vm.provider "virtualbox" do |v|
    v.memory = 2048
    v.cpus = 2
  end

  config.vm.define "debian" do |debian|
    debian.vm.box = IMAGE_NAME
    debian.vm.network "forwarded_port", guest: 22, host: 2206, host_ip: "127.0.0.1"
    debian.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"
    debian.vm.hostname = "debian13BacaDan"
  end

  # Nahraje veřejný klíč do VM a přidá ho do authorized_keys
  config.vm.provision "file", source: "#{key_path}.pub", destination: "~/.ssh/me.pub"
  config.vm.provision "shell", inline: <<-SHELL
    mkdir -p /home/vagrant/.ssh
    touch /home/vagrant/.ssh/authorized_keys
    grep -qxFf /home/vagrant/.ssh/me.pub /home/vagrant/.ssh/authorized_keys || cat /home/vagrant/.ssh/me.pub >> /home/vagrant/.ssh/authorized_keys
    chown -R vagrant:vagrant /home/vagrant/.ssh
    chmod 700 /home/vagrant/.ssh
    chmod 600 /home/vagrant/.ssh/authorized_keys
  SHELL

  config.vm.provision "shell", path: "install-zabbix-agent2.sh"
  config.vm.provision "shell", path: "configure-zabbix-agent2.sh"
end