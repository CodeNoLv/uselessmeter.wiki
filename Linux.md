
### Copy folder to other directory
$  sudo cp -r /home/codeno/Downloads/fromfoldername /opt/tofoldername

# Steroids commands 

## turn on nvm (Node version manager) for Steroids
$ source ~/.nvm/nvm.sh
$ cd directory_name
$ steroids connect

# Lampp commands

## start xampp server
sudo /opt/lampp/lampp start

## open xampp server config file
sudo gedit '/opt/lampp/etc/httpd.conf'

## Move to projects directory
cd '/opt/lampp/htdocs'

## fix apache
sudo /etc/init.d/apache2 stop //stop apache
sudo /opt/lampp/lampp restart // restart lampp

## Create virtualhost
gksudo gedit /opt/lampp/etc/extra/httpd-vhosts.conf
	//Ievieto
	<VirtualHost *:80>
    	DocumentRoot /opt/lampp/htdocs/[project_root_folder]
    	ServerName [project_virtual_domain]
    	ErrorLog "logs/dummy-host2.example.com-error.log"
    	CustomLog "logs/dummy-host2.example.com-access.log" common
	</VirtualHost>

gksudo gedit /etc/hosts
	// Ievieto
	127.0.0.1 [project_virtual_domain]

sudo /opt/lampp/lampp restart // Restart lampp

## Instal apache2
sudo apt-get install phpmyadmin apache2-utils

# Ubuntu commands

## ipconfig
$ nm-tool

## Opens package managment GUI
synaptic &

# Groovy commands

## Start Groovy consule
groovyConsole &

# Prolog

	// Resources
	http://www.swi-prolog.org/pldoc/doc_for?object=section%282,+%272.4%27,+swi%28%27/doc/Manual/cmdline.html%27%29%29

cd '/home/codeno/prolog' 
swipl -f prolog-test.pl

# Composer
sudo php composer.phar update

# Java

## Change java current version
sudo update-alternatives --config java

# Start virtual server
* `sudo /etc/init.d/apache2 start`
* `tail ~/.bashrc`
* `mdev`
* `sudo nano /etc/fstab`
* `blkid --help`
* `blkid`
* `df -h`
* `sudo service mysql start`