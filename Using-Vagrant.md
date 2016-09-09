Synful API comes packaged with a [Vagrantfile](https://github.com/nathan-fiscaletti/synful/blob/master/Vagrantfile) for setting up a test environment. Using this Vagrantfile is very simple. 

#### Installing Vagrant
First, you need to make sure you have both Vagrant and Virtual Box installed on the system. The following two links will detail how to install these.

[Vagrant Downloads](https://www.vagrantup.com/downloads.html) | [Virtual Box Downloads](https://www.virtualbox.org/wiki/Downloads)

#### Importing Vagrant Box
After you've verified that Vagrant and VirtualBox are installed, you will need to import the `bento/ubuntu-16.04` vagrant box. To do this, simply run

```php
vagrant init bento/ubuntu-16.04
```

#### Creating the Synful Vagrant Box
Now that we have the base box imported, change directory into your Synful root directory. (This directory should contain the `synful.php` file and the `Vagrantfile` file). 

Run the following command to set up the Synful Vagrant Box

```php
vagrant up
```

This will create a `.vagrant` folder storing the actual virtual machines data. 

After the script runs, it should give you two URL's to access the website in browser. Generally, the second URL is the one you will want to use. 

SQL will also have been set up on the vagrant box, and any time you access Synful through browser it will use the SQL database on the vagrant box. When you run the API on the new database for the first time, you should see a private master key generated for the new database.

_Note: If you want Synful to utilize this database for CLI usage (Creating new API Keys, etc) from your host machine, simply change the host setting for the Synful database definition in `config.ini` to match the IP of the vagrant box._

#### Accessing MySql
With this Vagrant box, you can access MySql without using SSH. The credentials by default are

Username: `root` and Password: `password`. The host should be the same IP as your vagrant box.

```php
mysql -h x.x.x.x -u root -p
Password: password
```

Next: [Sending Requests](https://github.com/nathan-fiscaletti/synful/wiki/Sending-Requests)