This wiki article will walk you through setting up Synful on your own system.

#### Installing Composer
To set up Synful using composer, you must first have composer installed on the system.
To do so, follow the steps laid out at <https://getcomposer.org/download/>. 

---

#### Downloading Synful
Once you have Composer set up on your system, we're going to download and install the 'Synful Manager' package. This will be used to create new instances of Synful, and manage them.

Run the following command to download the Synful framework.

```php
    composer require global nafisc/synful-manager
```

Make sure to place the `~/.composer/vendor/bin` directory (or the equivalent directory for your OS) in your `$PATH` so the `synful` executable can be located by your system.

To create a new instance of a Synful API Framework, simply run:

```php
    synful new MyFrameWorkName
```

---

Next: [Configuring your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API)
