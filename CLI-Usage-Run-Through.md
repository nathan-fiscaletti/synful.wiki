**Main CLI Usage**

```bash
php synful.php [arg1, arg2, ...]
```

`[]` denotes an optional part of usage

`<>` denotes a required part of usage

---

|Parameter|Usage|Description|
|---------|-----|-----------|
|standalone|`standalone[=true/false]`|Tells the system to open a local socket instead of relying on a web server.|
|logfile|`logfile=<filename>`|Defines a different log file to store system logs in.|
|ip|`ip=<x.x.x.x>`|Defines a different IP to run the standalone server on.|
|port|`port=<0 - 65535>`|Defines a different port to run the standalone server on.|
|multithread|`multithread[=true/false]`|Tells the system to use a multithread server. (Requires multithread support in PHP).|
|createhandler|`createhandler=<name>`|Creates a new Request Handler with the specified name in `src/Synful/RequestHandlers`.|
|createkey|createkey=\<email\>,\<First_Last\>,\<is_whitelist_only_as_int\>|Creates a new API key with the specified information.|