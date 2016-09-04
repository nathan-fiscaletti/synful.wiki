**Main CLI Usage**

```bash
php synful.php [arg1, arg2, ...]
```

`[]` denotes an optional part of usage

`<>` denotes a required part of usage

---

### Server Parameters
|Parameter|Usage|Description|
|---------|-----|-----------|
|standalone|`standalone[=true/false]`|Tells the system to open a local socket instead of relying on a web server.|
|logfile|`logfile=<filename>`|Defines a different log file to store system logs in.|
|ip|`ip=<x.x.x.x>`|Defines a different IP to run the standalone server on.|
|port|`port=<0 - 65535>`|Defines a different port to run the standalone server on.|
|multithread|`multithread[=true/false]`|Tells the system to use a multithread server. (Requires multithread support in PHP).|

### Handler Parameters
|Parameter|Usage|Description|
|---|---|---|
|createhandler|`createhandler=<name>`|Creates a new Request Handler with the specified name in `src/Synful/RequestHandlers`.|

### Key Management Parameters
|Parameter|Usage|Description|
|---|---|---|
|createkey|`createkey=<email>,<First_Last>,<is_whitelist_only_as_int>`|Creates a new API key with the specified information.|
|removekey|`removekey=<email/id>`|Removes a key from the System based on email or ID.|
|disablekey|`disablekey=<email/id>`|Disables a key (making it unable to be used) based on email or ID.|
|enablekey|`enablekey=<email/id>`|Enables a key that has been disabled based on email or ID.|
|listkeys|`listkeys`|Outputs a list of all API Keys.|

### Firewall Management Parameters
|Parameter|Usage|Description|
|---|---|---|
|firewallip|`firewallip=<email/id>,<ip>,<block>`|Firewalls an IP Address on the specified key with the specified block value|
|unfirewallip|`unfirewallip=<email/id>,<ip>`|Removes the firewall entry for the specified ip on the specified key|
|showfirewall|`showfirewall=<email/id>`|Lists firewall entries for a specific key.|
|whitelistonly|`whitelistonly=<email/id>,<true/false>`|Enables or disables the 'White-List Only' Option for the specified key.|