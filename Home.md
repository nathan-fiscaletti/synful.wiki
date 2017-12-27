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


After cloning the repository, `cd` into the new directory containing `composer.json`. Run one of the the following commands to complete the set up of your new API.

```php
    composer install --no-scripts
```

or 

```php
    ./synful install
```

_Note: If you're running on ubuntu with apache, you will need to run the following commands from the root of the Synful directory_

```php
    chmod -R +x .
    chmod -R 700 .
    chown -R www-data .
```

---

Next: [Configuring your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API)
