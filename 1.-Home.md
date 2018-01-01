### **Warning: This wiki needs to be updated. It does not reflect the current state of the project.**

***

### What is Synful?
Synful is a simple PHP framework that will allow you to create a customized API for any project you want. It allows for access to multiple databases at once, customized request handlers, and much more!

### How can I get Synful?
* Install via Git

First, make sure you have both git and composer installed on your system. (Composer will be needed for downloading dependencies) 

#### Installing Composer
To install composer, follow the steps laid out at <https://getcomposer.org/download/>.

#### Installing Git
```php
sudo apt-get install git
```



---

#### Downloading Synful
Once you have Git set up on your system, you simply need to clone the repository.

Run the following command to clone the Synful repository

```php
    git clone http://github.com/nathan-fiscaletti/synful.git
```

You should now have a working copy of Synful.


After cloning the repository, `cd` into the new directory containing `composer.json`.

Next you will need to configure your primary Synful database. Look at [Setting up Synful Databases](https://github.com/nathan-fiscaletti/synful/wiki/Setting-up-Synful-Databases) for information on how to do this.

Once you have configured your default Synful database, run the following command to complete the set up of your new API.

```php
    ./synful install
```

This will install all required dependencies and create the default tables in the primary Synful database.

> _Note: If you're running on ubuntu with apache, you will need to run the following commands from the root of the Synful directory_

```bash
    chmod -R +x .
    chmod -R 700 .
    chown -R www-data: .
```

---

Next: [Setting Up Synful Databases](https://github.com/nathan-fiscaletti/synful/wiki/Setting-up-Synful-Databases)