Synful can be run in one of two ways.

* `Standalone Mode` - When running in Standalone Mode, no web server is required. The application acts as it's own socket listener.
* `Web Mode` - Web mode is handled using a web server such as apache.

---

#### Web Mode
To run the application in Web Mode, simply make `public/` your root web directory. Make sure all files have permissions set to `0700` and run `chmod +x` on the entire directory. 

#### Standalone Mode
To run the application in Standalone Mode, first configure the settings under the `[system]` header in `config.ini` with your public IP Address and select a port to run it on. You can then either set `standalone` to `true` in the `[system]` header of the `config.ini` file, or when you run synful run it with `php synful.php standalone`. 

If you have set `standalone` to true in `config.ini`, you can simply run Synful with `php synful.php`. 

_Note: If you have issues with the color codes, you can disable them by setting `color` to `false` in `config.ini` under the `[system]` section._

----

#### Wrapper Scripts for Standlone Mode
In some cases the application may crash due to errors. While this is rare, something in your custom Request Handler or elsewhere may cause a crash. To avoid downtime, it's best to write a wrapper around the PHP script that will restart it if it crashes.

**Windows Wrapper Script**

```batch
@echo off
:start
php synful.php standalone
goto start
```

**Linux / Mac Wrapper Script**

```bash
#!/bin/bash
while true;do 
    php synful.php standalone;
done;
```

---

Next: [Using Vagrant](https://github.com/nathan-fiscaletti/synful/wiki/Using-the-Synful-API-Vagrant-Development-Environment)