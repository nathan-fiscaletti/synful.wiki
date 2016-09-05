### What is Synful?
Synful is a simple PHP framework that will allow you to create a customized API for any project you want. It allows for access to multiple databases at once, customized request handlers, and much more!

### How can I get Synful?
* Use Composer

#### Installing Composer
To set up Synful using composer, you must first have composer installed on the system.
To do so, follow the steps laid out at <https://getcomposer.org/download/>. 

---

#### Downloading Synful
Once you have Composer set up on your system, we're going to download and install the '[Synful Manager](http://github.com/nathan-fiscaletti/synful-manager)' package. This will be used to create new instances of Synful, and manage them.

Run the following command to download the Synful Manager tool.

```php
    composer global require nafisc/synful-manager
```

_Note: Make sure you keep the Synful Manager Tool up to date by running `composer global update nafisc/synful-manager`_

_Note: Make sure to place the `~/.composer/vendor/bin` directory (or the equivalent directory for your OS) in your `$PATH` so the `synful` executable can be located by your system._

To create a new instance of a Synful API Framework, simply run:

```php
    synful new MyFrameWorkName
```

After running that command, `cd` into the new directory containing `composer.json`. Run the following command to complete the set up of your new API.

```php
    composer install --no-scripts
```

_Note: If you're running on ubuntu with apache, you will need to run the following commands from the root of the Synful directory_

```php
    chmod -R +x .
    chmod -R 700 .
    chown -R www-data .
```

---

Next: [Configuring your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API)
