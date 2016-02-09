# Installing a production environment #

This guide is your starting point for performing a complete production installation of Atomia. 

## Deploy the installation GUI ##

The deployment of the installation GUI should be done on a server running Ubuntu 14.04, please note that this server will host both the GUI and the Puppet master for the environment, hence you should give it a decent amount of processing power and disk space.

Recommended server specification:
* 2+ vcpus
* 1024 MB RAM
* 50 GB disk space

The deployment is currently done by executing a script provided with this repository

    wget https://raw.githubusercontent.com/atomia/puppetmaster-gui/master/install.sh && chmod +x install.sh
    ./install.sh

Now proceed to the access the GUI at the servers ip address on port 3000.

## Overview of the installation GUI ##

The installation is done by following a predefined number of steps, each step will deploy a server or prompt you for setting configuration variables. 

In the top left of the application you have a link to the next step with the first step being a description of the pre requirements which you should read and follow. You can get a complete list of tasks by clicking "List all tasks" and you can carry out the steps without following the pre defined order, this is however not recommended. 

## Setting up the servers for your new environment ##

The pre requirements are listed in the pre requirement page of the GUI application that you just installed. In bullet form what you need is.

* Create the required servers, you can do this at the start or as you go whichever you prefer
* Decide what domain name you want for your Atomia applications and order a wildcard SSL certificate if you do not have one already

## How to install a server ##

Each server is installed in a similar way by following a few simple steps described in this section.

Each server is assigned a separate role which is configured by clicking on the current task in the "Installation tasks" box or by choosing the role in the "List all tasks" menu item.

![Add server](https://raw.githubusercontent.com/atomia/puppetmaster-gui/master/documentation/images/add_server.jpg?token=ABDONlDpKCc3UEQfKrApLnaPB5nOOValks5WwxOmwA%3D%3D)

1. Shows the current task to perform, the installation should be performed in a linear fashion.
2. Shows the recommended firewall configuration that should be carried out prior to installation.
3. Enter the server information, you may choose to use a password or an SSH key which is added in a previous step.
4. When all is filled in correctly press the validate button which will perform some basic checks to make sure your server is reachable from the Puppet master.




