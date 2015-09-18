* [Install virtual box](http://www.howopensource.com/2013/04/install-virtualbox-ubuntu-ppa/)
* [Download ubuntu server](http://www.ubuntu.com/download/server)
* Create new virtual machine on virtual box and install downloaded ubuntu server
    * Select LAMPP and OpenSSH packages in installation
* After installation, turn off server and set up virtual machines port forwarding
    * Open settings for virtual machine
    * Open Network -> Advanced -> Port forwarding
    * Add two port forwards
        * Protocol = "TCP" | Host IP = "" | Host Port = 2222 | Guest IP = "" | Guest Port = 22
        * Protocol = "TCP" | Host IP = "" | Host Port = 2222 | Guest IP = "" | Guest Port = 22
    * Start virtual machine
* Open on Host machines browser http://localhost:8888/ and check if it renders "Apache2 Ubuntu Default Page"
* In Host machines console execute `ssh -l <username> -p 2222 localhost` and login to virtual machines console
* Set write permissions for your user for default Apache2 directory
    * Execute `sudo chown <username> /var/www`