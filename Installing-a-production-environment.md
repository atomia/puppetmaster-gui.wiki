# Installing a production environment #

This guide is your starting point for performing a complete production installation of Atomia. 

## Deploy the installation GUI ##

The deployment of the installation GUI should be done on a server running Ubuntu 14.04, please note that this server will host both the GUI and the Puppet master for the environment, hence you should give it a decent amount of processing power and disk space.

Recommended server specification:
* 2+ vcpus
* 1024 MB RAM
* 50 GB disk space

The deployment is currently done manually with the following steps

    git clone https://github.com/atomia/puppetmaster-gui.git
    sudo apt-get install nodejs nodejs-legacy npm mysql-server python-pip
    sudo pip install pywinrm
    cd puppetmaster-gui/app
    sudo npm install
    sudo npm install -g nodemon

    # Add mysql user
    sudo mysql --defaults-file=/etc/mysql/debian.cnf
    CREATE USER 'puppetgui'@'localhost' IDENTIFIED BY 'changeme';
    GRANT ALL PRIVILEGES ON `hiera`.* TO 'puppetgui'@'localhost';
    FLUSH PRIVILEGES;
    exit

    # Import database schema
    sudo mysql --defaults-file=/etc/mysql/debian.cnf < schema.sql

    # Modify the config
    vim config.json

    # Start debug server
    nodemon

    # Application is now available at 127.0.0.1:3000

Now proceed to the access the GUI at the servers ip address on port 3000.

## Overview of the installation GUI ##