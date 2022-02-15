Installation is relatively simple. For now I will only write instructions for installing on Ubuntu OS, but it should be easy enough to extrapolate to your preferred system. =]


## Prerequisites

1. Install PHP, SQL and necessary packages.

`$ sudo apt install php php-mbstring php-cli php-mysql`


2. Install security transport layer

`$ sudo apt install openssl libssl-dev`


3. Install screen

`$ sudo apt install screen`


4. Install Git

`$ sudo apt install git`


Or, if you want to achieve all of the above in one swift command, you can do:

`$ sudo apt install php php-mbstring php-mysql php-cli openssl libssl-dev screen git`

## Downloading

We download from GitHub directly, so:

`$ cd ~ && git clone https://github.com/DalekIRC/Dalek-Services`


Once we've done that, move into the `Dalek-Services` directory (`cd Dalek-Services`) and copy the example configuration to `dalek.conf` (`cp example.dalek.conf dalek.conf`)