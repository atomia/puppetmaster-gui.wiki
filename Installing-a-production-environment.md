# Installing a production environment #

This guide is your starting point for performing a complete production installation of Atomia. 

## Deploy the installation GUI ##

The deployment of the installation GUI should be done on a server running Ubuntu 14.04, please note that this server will host both the GUI and the Puppet master for the environment, hence you should give it a decent amount of processing power and disk space.

Recommended server specification:
* 2+ vcpus
* 1024 MB RAM
* 50 GB disk space

The deployment is currently done manually with the following steps:

    sudo apt-get update
    sudo apt-get updateinstall nodejs nodejs-legacy npm mysql-server python-pip git
    # You will be prompted for a root password for MySQL, you are free to pick whatever password you want
    sudo pip install pywinrm
    git clone https://github.com/atomia/puppetmaster-gui.git
    cd puppetmaster-gui/app
    sudo npm install
    sudo npm install -g nodemon

    # Add mysql user (remember to change the password)
    sudo mysql --defaults-file=/etc/mysql/debian.cnf
    CREATE USER 'puppetgui'@'localhost' IDENTIFIED BY 'changeme';
    GRANT ALL PRIVILEGES ON `hiera`.* TO 'puppetgui'@'localhost';
    FLUSH PRIVILEGES;
    exit

    # Import database schema
    sudo mysql --defaults-file=/etc/mysql/debian.cnf < schema.sql

    # Modify the config (add password from above)
    vim config.json

    # Start debug server
    nodemon

    # Application is now available at 127.0.0.1:3000

Now proceed to the access the GUI at the servers ip address on port 3000.

## Overview of the installation GUI ##

The installation is done by following a predefined number of steps, each step will deploy a server or prompt you for setting configuration variables. 

In the top left of the application you have a link to the next step with the first step being a description of the pre requirements which you should read and follow. You can get a complete list of tasks by clicking "List all tasks" and you can carry out the steps without following the pre defined order, this is however not recommended.

To kick off the installation process read the pre requirements and click next at the bottom of the page.

From this point each step should be described clearly in the GUI