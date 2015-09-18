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
