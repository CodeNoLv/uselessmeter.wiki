# Setup
* Install Vagrant
* Download putty.exe and puttygen.exe
* Install Virtual box 4.3.10
* Create and open directory /VM/<your_machine_name>
* Open CMD in directory
* Execute > vagrant init ubuntu/trusty64
* Open generated Vagrantfile file and append before last "end" code. This will open VirtualBox GUI when VM is booting up:
`config.vm.provider "virtualbox" do |vb|
	vb.gui = true
end`
* Execute > vagrant up
* If VirtualBox GUI shows VM can’t be started (even through VirtualBox GUI) due to "VT-x is not available" - [go here for instructions](http://piotr.banaszkiewicz.org/blog/2012/06/10/vagrant-lack-of-hvirt/)

[Reference](http://www.sitepoint.com/getting-started-vagrant-windows/)