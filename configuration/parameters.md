# Configuration Parameters

The `gravwell.conf` configuration file is used by indexers, webservers, and the datastore for configuration. The configuration contains *sections*, which are defined inside square brackets (e.g. `[Global]`); each section contains parameters. The following example includes a Global section, a Replication section, a Default-Well section, and a Storage-Well section:

```
[global]
### Authentication tokens
Ingest-Auth=IngestSecrets
Control-Auth=ControlSecrets
Search-Agent-Auth=SearchAgentSecrets

### Web server HTTP/HTTPS settings
Web-Port=80
Insecure-Disable-HTTPS=true

### Other web server settings
Remote-Indexers=net:127.0.0.1:9404
Persist-Web-Logins=True
Session-Timeout-Minutes=1440
Login-Fail-Lock-Count=4
Login-Fail-Lock-Duration=5

### Ingester settings
Ingest-Port=4023
Control-Port=9404
Search-Pipeline-Buffer-Size=4

### Other settings
Log-Level=WARN

### Paths
Pipe-Ingest-Path=/opt/gravwell/comms/pipe
Log-Location=/opt/gravwell/log
Web-Log-Location=/opt/gravwell/log/web
Render-Store=/opt/gravwell/render
Saved-Store=/opt/gravwell/saved
Search-Scratch=/opt/gravwell/scratch
Web-Files-Path=/opt/gravwell/www
License-Location=/opt/gravwell/etc/license
User-DB-Path=/opt/gravwell/etc/users.db
Web-Store-Path=/opt/gravwell/etc/webstore.db

[Replication]
	Peer=10.0.0.1
	Storage-Location=/opt/gravwell/replication_storage
	Insecure-Skip-TLS-Verify=true
	Disable-TLS=true
	Connect-Wait-Timeout=20

[Default-Well]
	Location=/opt/gravwell/storage/default/
	Accelerator-Name=fulltext #fulltext is the most resilient to varying data types
	Accelerator-Engine-Override=bloom #The bloom engine is effective and fast with minimal disk overhead
	Disable-Compression=true

[Storage-Well "syslog"]
	Location=/opt/gravwell/storage/syslog
	Tags=syslog
	Tags=kernel
	Tags=dmesg
	Accelerator-Name=fulltext #fulltext is the most resilient to varying data types
	Accelerator-Args="-ignoreTS" #tell the fulltext accelerator to not index timestamps, syslog entries are easy to ID
```

Each parameter has a default value which applies if the parameter is empty, or not specified in the configuration file.

## Global Parameters

The parameters in this section go under the `[Global]` heading of the config file, which is typically at the top of the file.

### **Indexer-UUID**
Applies to:			Indexer  
Default Value:		[randomly generated if not set]  
Example:			`Indexer-UUID="ecdeeff8-8382-48f1-a24f-79f83af00e97"`  
Description:		Sets a unique identifier for a particular indexer. No two indexers should have the same UUID. If this parameter is not set, the indexer will generate a UUID and write it into the config file; this is usually the best choice, unless an indexer has catastrophically failed and is to be rebuilt from replication (see [the replication docs](/configuration/replication)). Think twice before modifying this parameter.

### **Webserver-UUID**
Applies to:			Webserver  
Default Value:		[randomly generated if not set]  
Example:			`Webserver-UUID="ecdeeff8-8382-48f1-a24f-79f83af00e97"`  
Description:		Sets a unique identifier for a particular webserver. No two webservers should have the same UUID. If this parameter is not set, the webserver will generate a UUID and *write it back into the config file*; this is usually the best choice. Think twice before modifying this parameter.

### **License-Location**
Applies to:        Indexer and Webserver  
Default Value:        `/opt/gravwell/etc/license`  
Example:        `License-Location=/opt/gravwell/etc/my_license`  
Description:        Sets the path to the gravwell license file, the path must be readable by the gravwell user and group.

### **Config-Location**
Applies to:        Indexer and Webserver  
Default Value:        `/opt/gravwell/etc`  
Example:        `Config-Location=/tmp/path/to/etc`  
Description:        The config location specifies an alternate location for housing all other configuration parameters, rather than requiring that all other parameters be specified with the alternate path.

### **Web-Port**
Applies to:        Webserver  
Default Value:        `443`  
Example:        `Web-Port=80`  
Description:        Specifies the listening port for the webserver. Note that setting the Web-Port parameter to 80 will not switch the webserver to HTTP-only mode; that requires the Insecure-Disable-HTTPS setting.

### **Disable-HTTP-Redirector**
Applies to:        Webserver  
Default Value:        `False`  
Example:        `Disable-HTTP-Redirector=true`  
Description:        By default Gravwell starts an HTTP redirector which redirects clients requesting the cleartext HTTP portal to the encrypted HTTPS portal.

### **Insecure-Disable-HTTPS**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Insecure-Disable-HTTPS=true`  
Description:	By default Gravwell operates in HTTPS mode. Setting `Insecure-Disable-HTTPS=true` instructs Gravwell to instead use plaintext HTTP, listening on `Web-Port`.

### **Webserver-Domain**
Applies to:		Webserver  
Default Value:	0  
Example:		`Webserver-Domain=17`  
Description: The `Webserver-Domain` parameter controls the [resources](/resources/resources) domain on the webserver. If two webservers are configured with the same domain, have differing resource sets, are connected to the same indexer(s), and are *not* synchronized via the datastore, the indexer(s) will thrash between the two sets of resources. Putting the webservers in different domains allows them both to use the same indexer without resource conflicts.

### **Control-Listen-Address**
Applies to:        Indexer  
Default Value:
Example:        `Control-Listen-Address=”10.0.0.1”`  
Description:        The Control-Listen-Address parameter can bind the indexer's control listener to a specific address.  Gravwell installations on dual-home machines, or machines with high speed data networks and low speed control networks, may wish to bind indexers to specific addresses to ensure the traffic is routed appropriately.

### **Control-Port**
Applies to:        Indexer and Webserver  
Default Value:        `9404`  
Example:        `Control-Port=12345`  
Description:        The Control-Port parameter selects the port on which the indexer should listen for control commands from the webserver. This setting must be the same on indexers and webservers in order for them to communicate. The installer does not set the bind capability on the indexers by default, so ports must be set to a value greater than 1024.  Adjusting the control port may be necessary in environments where multiple indexers are run on a single machine, or where another application is binding to port 9404.

### **Datastore-Listen-Address**
Applies to:			Datastore  
Default Value:
Example:			`Datastore-Listen-Address=10.0.0.1`  
Description:		The Datastore-Listen-Address parameter instructs the datastore to listen only on a particular address. By default, the datastore listens on all addresses on the system.

### **Datastore-Port**
Applies to:			Datastore  
Default Value:		`9405`  
Example:			`Datastore-Port=7888`  
Description:		The Datastore-Port parameter selects the port on which the datastore will communicate. The port should be greater than 1024. The default value of 9405 is typically suitable for most installations.

### **Datastore**
Applies to:			Webserver  
Default Value:
Example:			`Datastore=10.0.0.1:9405`  
Description:		The Datastore parameter specifies that the webserver should connect to a datastore to synchronize its dashboards, resources, user preferences, and search history. This enables [distributed webservers](/distributed/frontend) but should only be set if needed. By default, webservers do not connect to a datastore.

### **Datastore-Update-Interval**
Applies to:			Webserver  
Default Value:		`5`  
Example:			`Datastore-Update-Interval=10`
Description:		The Datastore-Update-Interval parameter determines how long (in seconds) the webserver should wait before checking the datastore for updates. The default value of 5 seconds is typically suitable.

### **Datastore-Insecure-Disable-TLS**
Applies to:		Webserver and Datastore  
Default Value:	`false`  
Example:		`Datastore-Insecure-Disable-TLS=true`  
Description:	The Datastore-Insecure-Disable-TLS parameter is used by both the webserver and the datastore. By default, the datastore listens for incoming HTTPS connections from webservers; setting this parameter to true makes the datastore expect plaintext HTTP and instructs the webservers to use HTTP.

### **Datastore-Insecure-Skip-TLS-Verify**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Datastore-Insecure-Skip-TLS-Verify=true`  
Description:	The Datastore-Insecure-Skip-TLS-Verify parameter instructs the webserver to ignore invalid TLS certificates when connecting to the datastore. This is necessary when using self-signed certificates but should be avoided when possible.

### **External-Addr**
Applies to:		Webserver  
Default Value:
Example:		`External-Addr=10.0.0.1:443`  
Description:	The External-Addr parameter specifies the IP address or hostname that other webservers should use to contact this webserver. This parameter is **required** when using a datastore, as it allows a user on one webserver to load the results of a search performed on another webserver. If your webservers are using TLS, this address should match one of the names in the certificate.

### **Search-Forwarding-Insecure-Skip-TLS-Verify**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Search-Forwarding-Insecure-Skip-TLS-Verify=true`  
Description:	This parameter is only useful when operating multiple webservers in distributed mode using a datastore. If the webservers have self-signed certificates, users will be unable to access searches from remote webservers *unless* this parameter is set to true.

### **Ingest-Port**
Applies to:        Indexer  
Default Value:        `4023`  
Example:        `Ingest-Port=14023`  
Description:        The Ingest-Port parameter controls the port the indexers listen on for ingester connections.  Altering the Ingest-Port parameter can be useful when running multiple indexers on a single machine or another application is already bound to the default port of 4023.

### **TLS-Ingest-Port**
Applies to:        Indexer  
Default Value:        `4024`  
Example:        `TLS-Ingest-Port=14024`  
Description:        The TLS-Ingest-Port parameter controls the port the indexers listen on for TLS-encrypted ingester connections.  Altering the TLS-Ingest-Port parameter can be useful when running multiple indexers on a single machine or another application is already bound to the default port of 4024.  By default, all ingesters using the TLS transport will validate remote certificates.  If a deployment is using the auto generated certificates, ingesters either need to have the certificates installed as trusted, or they must disable certificate validation (this effectively destroys the protections provided by a TLS transport).

### **Pipe-Ingest-Path**
Applies to:			Indexer  
Default Value:		`/opt/gravwell/comms/pipe`  
Example:			`Pipe-Ingest-Path=/tmp/path/to/pipe`  
Description:		The Pipe-Ingest-Path specifies the full path to a Unix named pipe.  The indexer will create the named pipe and co-resident ingesters can attach to the pipe and use it as a very high speed and low latency transport.  Named pipes are excellent for ingesters that require extremely high performance, such as a network packet ingester operating above 1 gigabit.  Named pipes can also be used to facilitate transport over unusual network transports or very high speed non-IP based interconnects.

### **Log-Location**
Applies to:        Indexer  
Default Value:        `/opt/gravwell/log`  
Example:        `Log-Location=/tmp/path/to/logs`  
Description:        The Log-Location parameter controls the location that Gravwell infrastructure places its own logs.  Gravwell does not feed its own logs directly into indexers, and instead writes them to files (use the file follower ingester if you want to ingest Gravwell logs too).  This parameter specifies where those logs go.

### **Web-Log-Location**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/log/web`  
Example:        `Web-Log-Location=/tmp/path/to/logs/web`  
Description:        The Web-Log-Location parameter controls where webserver logs are stored.  Gravwell does not feed its own logs directly into indexers, and instead writes them to files (use the file follower ingester if you want to ingest Gravwell logs too).  This parameter specifies where those logs go.

### **Datastore-Log-Location**
Applies to:		Datastore  
Default Value:	`/opt/gravwell/log/datastore`  
Example:		`Datastore-Log-Location=/tmp/path/to/logs/datastore`  
Description:	The Datastore-Log-Location parameter controls where datastore logs are stored.

### **Log-Level**
Applies to:        Indexer, Datastore, and Webserver  
Default Value:        `WARN`  
Example:        `Log-Level=ERROR`  
Description:        The Log-Level parameter controls the verbosity of logs from gravwell infrastructure.  There are three available arguments to the Log-Level: INFO, WARN, and ERROR.  INFO is the most verbose, and ERROR is the least.  The logging system will generate a file for each level of logging and rotate them in a similar manner to the syslog daemon.

### **Disable-Access-Log**
Applies to:        Webserver  
Default Value:        `false`  
Example:        `Disable-Access-Log=true`  
Description:        The Disable-Access-Log parameter is used to disable the access log generated by the webserver.  The access logging infrastructure logs individual page accesses; while it is typically valuable to have these access logs to audit Gravwell access and to debug potential problems, the access logs can become large in environments with a lot of users, so it may be desirable to disable them.

### **Disable-Self-Ingest**
Applies to:			Webserver, Indexer  
Default Value:		false  
Example:			`Disable-Self-Ingest=true`  
Description:		The Disable-Self-Ingest parameter will prevent the webserver and indexer from ingesting their logs into the `gravwell` tag.

### **Persist-Web-Logins**
Applies to:        Webserver  
Default Value:        `true`  
Example:        `Persist-Web-Logins=false`  
Description:        The Persist-Web-Logins parameter is used to inform the webserver that it should save user sessions on shutdown to non-volatile storage.  By default, if the webserver is shutdown or restarted, it will persist client sessions.  Setting the Persist-Web-Logins to false means sessions will be invalidated whenever the webserver is restarted.

### **Session-Timeout-Minutes**
Applies to:        Webserver  
Default Value:        `60`  
Example:        `Session-Timeout-Minutes=1440`  
Description:        The Session-Timeout-Minutes parameter controls how long a client can be idle before the webserver destroys the session.  For example, if a client closes a browser without logging out, the system will wait for the specified time period before invalidating the session.  The default value is 60 minutes, but most installers set this configuration value to 1 day by default.

### **Key-File**
Applies to:        Indexer, Datastore, and Webserver  
Default Value:        `/opt/gravwell/etc/key.pem`  
Example:        `Key-File=/opt/gravwell/etc/privkey.pem`  
Description:        The Key-File parameter controls which file is used as a private key for the webserver, datastore, and indexer.  The private/public keys must be encoded in the PEM format.  The private key must be protected, and should be destroyed and reissued upon compromise.  For more information see http://www.tldp.org/HOWTO/SSL-Certificates-HOWTO/x64.html.

### **Certificate-File**
Applies to:        Indexer, Datastore, and Webserver  
Default Value:        `/opt/gravwell/etc/cert.pem`  
Example:        `Certificate-File=/opt/gravwell/etc/cert.pem`  
Description:        The Certificate-File parameter specifies the public key component of the public/private key pair used for TLS transport.  The public key will be delivered to every ingester and web client and is not considered sensitive.  Gravwell expects the public key to be encoded in the PEM format, and to only contain the public key portion.

### **Ingest-Auth**
Applies to:        Indexer  
Default Value:        `IngestSecrets`  
Example:        `Ingest-Auth=abcdefghijklmnopqrstuvwxyzABCD`  
Description:        The Ingest-Auth parameter specifies the shared secret token that is used to authenticate ingesters to indexers.  This token can be of arbitrary length; Gravwell recommends a high entropy token of at least 24 characters.  By default the installers will generate a random token.

### **Control-Auth**
Applies to:        Indexer, Datastore, and Webserver  
Default Value:        `ControlSecrets`  
Example:        `Control-Auth=abcdefghijklmnopqrstuvwxyzABCD`  
Description:        The Control-Auth parameter specifies the shared secret token that is used to authenticate webservers to indexers and vice versa.  This token can be of arbitrary length; Gravwell recommends a high entropy token of at least 24 characters.  By default the installers will generate a random token.

### **Search-Agent-Auth**
Applies to:		Webserver  
Default Value:	
Example:		`Search-Agent-Auth=abcdefghijklmnopqrstuvwxyzABCD`  
Description:	The Search-Agent-Auth parameter specifies the shared secret token that is used to authenticate the search agent to the webserver. The installers default to generating a random search agent token.

### **Web-Files-Path**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/www`  
Example:        `Web-Files-Path=/tmp/path/to/www`  
Description:        The Web-Files-Path specifies the path containing the frontend GUI files to be served by the webserver.  The web files contain all Gravwell code responsible for displaying the webpage and interacting with the Gravwell system via a web browser.

### **Tag-DB-Path**
Applies to:		Indexer  
Default Value:	`/opt/gravwell/etc/tags.dat`  
Example:		`Tag-DB-Path=/tmp/path/to/tags.dat`  
Description:	The Tag-DB-Path parameter specifies the location of the tag database. This file maps the indexer's numeric tag IDs to tag name strings.

### **User-DB-Path**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/etc/users.db`  
Example:        `User-DB-Path=/tmp/path/to/users.db`  
Description:        The User-DB-Path parameter specifies the location of the user database file.  The user database file contains user and group configurations.  The user database uses the bcrypt hash algorithm to store and validate passwords, which is considered very robust, but the users.db file should still be protected.  By default the installers set the filesystem permissions on the user database file to only be readable by the Gravwell user and group.

### **Datastore-User-DB-Path**
Applies to:		Datastore  
Default Value:	`/opt/gravwell/etc/datastore-users.db`  
Example:		`Datastore-User-DB-Path=/tmp/path/to/datastore-users.db`  
Description:	The Datastore-User-DB-Path parameter specifies the location of the user database file as managed by the datastore component. This **must not** be the same path as specified by the User-DB-Path parameter!

### **Web-Store-Path**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/etc/webstore.db`  
Example:        `Web-Store-Path=/tmp/path/to/webstore.db`  
Description:        The Web-Store-Path points to the database file used to store search history, dashboards, user settings, user sessions, and any other miscellaneous user data.  The webstore database file does not contain any user credentials, but *does* contain user session cookies and CSRF tokens.  Gravwell ties cookies and CSRF tokens to origins, so while the risk of an attacker reusing a stolen cookie or token is low, the webstore should be protected.  Installers set the filesystem permissions to only allow read/write by the Gravwell user.

### **Datastore-Web-Store-Path**
Applies to:		Datastore  
Default Value:	`/opt/gravwell/etc/datastore-webstore.db`  
Example:		`Datastore-Web-Store-Path=/tmp/path/to/datastore-webstore.db`  
Description:	The Datastore-Web-Store-Path parameter points to the database file used by the datastore to store search history, dashboards, and user preferences. This **must not** be the same path as specified by the Web-Store-Path parameter!

### **Web-Listen-Address**
Applies to:        Webserver  
Default Value:
Example:        `Web-Listen-Address=10.0.0.1`  
Description:        The Web-Listen-Address parameter specifies the address the webserver should bind to and serve from.  By default the parameter is empty, meaning the webserver binds to all interfaces and addresses.

### **Login-Fail-Lock-Count**
Applies to:        Webserver  
Default Value:        `0` (disabled, but the `gravwell.conf` shipped with the installers and Docker images sets `4`)  
Example:        `Login-Fail-Lock-Count=10`  
Description:        The Login-Fail-Lock-Count parameter sets the number of failed logins that lock a user account. A wrong password or a wrong MFA code counts as a failed login. The webserver counts the failed logins for each account inside the window that Login-Fail-Lock-Duration sets. When the count reaches this value, the webserver locks the account. An administrator unlocks the account in the user control panel. The webserver never locks the admin account with UID 1. If this parameter or Login-Fail-Lock-Duration is `0`, the webserver does not lock accounts. This parameter does not change the login throttling delay. Throttling is always on. See [Account Brute Force Protections](hardening_brute_force) for details.

### **Login-Fail-Lock-Duration**
Applies to:        Webserver  
Default Value:        `0` (disabled, but the `gravwell.conf` shipped with the installers and Docker images sets `5`)  
Example:        `Login-Fail-Lock-Duration=10`  
Description:        The Login-Fail-Lock-Duration parameter sets the window, in minutes, in which the webserver counts failed logins (wrong passwords and wrong MFA codes) against Login-Fail-Lock-Count. If this parameter or Login-Fail-Lock-Count is `0`, the webserver does not lock accounts.

(remote-indexers-config)=
### **Remote-Indexers**
Applies to:        Webserver  
Default Value:        `net:localhost:9404`  
Example:        `Remote-Indexers=net:10.0.0.1:9404`  
Description:        The Remote-Indexers parameter specifies the address and port of remote indexers that the webserver should connect to and control.  Remote-Indexers is a list parameter, meaning that it can be specified many times to provide multiple remote indexers. Gravwell Cluster editions will need to specify each indexer in the cluster.  The “net:” prefix indicates that the remote indexer is accessible via a network transport; special editions of Gravwell can use alternate transports, but most commercial customers should expect to use “net:”.

### **Search-Scratch**
Applies to:        Indexer and Webserver  
Default Value:        `/opt/gravwell/scratch`  
Example:        `Search-Scratch=/tmp/path/to/scratch`  
Description:        The Search-Scratch parameter specifies a storage location that search modules can use for temporary storage during an active search.  Some search modules may need to use temporary storage due to memory constraints.  For example, the sort module may need to sort 5GB of data but the physical machine may only have 4GB of physical RAM.  The module can intelligently use the scratch space to sort the large dataset without invoking the host's swap (which would penalize all modules, not just sort).  At the end of each search, scratch space is destroyed.

### **Render-Store**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/render`  
Example:        `Render-Store=/tmp/path/to/render`  
Description:        The Render-Store parameter specifies where renderer modules store the results of a search.  Render-Store locations are temporary storage locations and typically represent reasonably small data sets.  When a search is actively running or dormant and interacting with a client, the Render-Store is where the renderer will store and retrieve its data set.  Render-Store should be on high speed storage such as flash-based or XPoint SSDs.  When a search is abandoned the Render-Store is deleted (unless the search is saved).

### **Saved-Store**
Applies to:        Webserver  
Default Value:        `/opt/gravwell/saved`  
Example:        `Saved-Store=/path/to/saved/searches`  
Description:        The Saved-Store parameter specifies where saved searches will be stored.  Saved searches represent the output state of a search and can be useful for auditing and situations where users want to be able to consult search results again later without relaunching the search.  Saved searches must be explicitly deleted and the data is not subject to shard ageout policies.  Saved searches are entirely atomic, which means that the underlying data for a saved search can be completely aged out and even deleted and users can still re-open and examine the saved search.  Saved searches can also be shared, meaning users can pack up and share saved searches with other instances of Gravwell.

### **Search-Pipeline-Buffer-Size**
Applies to:        Indexer and Webserver  
Default Value:        `2`  
Example:        `Search-Pipeline-Buffer-Size=8`  
Description:        The Search-Pipeline-Buffer-Size specifies how many blocks can be in transit between each module during a search.  Larger sizes enable better buffering and potentially higher throughput searches at the expense of resident memory usage.  Indexers are more sensitive to the pipeline size, but also use a shared memory technique whereby the system can evict and re-instantiate memory at will; the webserver typically keeps all entries resident when moving through the pipeline and relies on condensing modules to reduce the memory load.  If your system uses higher latency storage systems like spinning disks, it can be advantageous to increase this buffer size.
Increasing this parameter may make searches perform better, but it will directly impact the number of running searches the system can handle at once!  If you know you are storing extremely large entries like video frames, PE executables, or audio files you may need to reduce the buffer size to limit resident memory usage. If you see your host kernel invoking the Out Of Memory (OOM) firing and killing the Gravwell process, this is the first knob to turn.

### **Search-Relay-Buffer-Size**
Applies to:		Webserver  
Default Value:	`4`  
Example:		`Search-Relay-Buffer-Size=8`  
Description:	The Search-Relay-Buffer-Size parameter controls how many entry blocks the webserver will accept from each indexer while still waiting for outstanding blocks from another indexer. As search entries flow in temporally, it is possible that one indexer may still be processing older entries while another has moved ahead to more recent entries. Because the webserver must process entries in temporal order, it will buffer entries from the indexer which is "ahead" while waiting for the slower indexer to catch up. In general, the default value will help prevent memory problems while still providing acceptable performance. On systems with large amounts of memory, it may be useful to increase this value.

### **Search-Default-Expiry-Seconds**
Applies to:		Webserver  
Default Value:	`14400`  
Example:		`Search-Default-Expiry-Seconds=7200`  
Description:	The Search-Default-Expiry-Seconds parameter specifies how long, in seconds, a foreground search exists before it expires.  When the search expires, the webserver deletes the search and its results.  The default value is 14400 seconds (4 hours).  If the value is zero, the webserver uses the default value.  A user or a client can set a different expiration in the request that launches or saves a search.  This parameter does not apply to background searches, which expire 7 days after the launch.  This parameter also does not apply to searches with the no-history option, or to searches that flows, scripts, scheduled searches, direct searches, or MCP tools start.  The webserver deletes these searches as soon as the last client disconnects from them.

### **Max-Log-Files**
Applies to:		Webserver and Indexer  
Default Value:	10  
Example:		`Max-Log-Files=3`  
Description:	The maximum number of access, info, warn, or error logs that the webserver and indexer will keep when rotating log files in `/opt/gravwell/log`.  Old log files are compressed and typically consume around 450kb each. Data in the log files are also ingested into the `gravwell` tag.  

### **Max-Email-Size-MB**
Applies to:		Webserver  
Default Value:	0 (unlimited)  
Example:		`Max-Email-Size-MB=8`  
Description:	Some email providers have a maximum email size limit and will behave unexpectedly when large emails are sent or received.  This setting controls the size of an email at the generation step and enables early errors within the Gravwell stack.

### **Max-Payload-Size-MB**
Applies to:		Webserver  
Default Value:	0 (Disabled)  
Example:		`Max-Payload-Size-MB=16`  
Description:	Some HTTP proxies and/or load-balancers may fail when very large JSON payloads are relayed through them.  This setting defines an upper bound on the size of a single JSON payload when responding to an HTTP REST request.  You probably do not want this and should not set it.

### **Webserver-Access-Control-Allow-Origin**
Applies to:		Webserver  
Default Value:	(empty)  
Example:		`Webserver-Access-Control-Allow-Origin=google.com`  
Description:	This setting can be used to manually specify `Allow-Origin` HTTP headers on web requests.  This can be useful if you are storing the Gravwell web application on a CDN and want to allow some files to be served by a different domain.

(trusted-proxy-config)=
### **Trusted-Proxy**
Applies to:		Webserver  
Default Value:	(empty)  
Example:		`Trusted-Proxy=10.0.0.5`  
Description:	The Trusted-Proxy parameter lists the reverse proxies and load balancers in front of the webserver. Each value is an IP address or a CIDR range, for example `10.0.0.5` or `10.0.0.0/24`. Trusted-Proxy is a list parameter. Specify it once for each address or range.

The `GRAVWELL_TRUSTED_PROXY` environment variable takes a comma-separated list. The webserver adds these entries to the entries in `gravwell.conf` and in any configuration overlays. Most other environment variables apply only when the parameter is not set. The `GRAVWELL_TRUSTED_PROXY_FILE` variable holds the path to a file with the list. See [Loading Values From Files](env_vars_from_files). The webserver reads only the first line of the file. Write the list on that line, separated by commas. The webserver does not start if the file is missing, cannot be read, has a blank first line, or has an entry on a later line. A value of only commas or blanks gives an empty list, so the webserver trusts no proxies.

When the connecting address is in this list, the webserver uses the `X-Forwarded-For` header. It reads the header from right to left and skips each trusted address. The first address that is not trusted is the client address. If every address in the header is trusted, the webserver uses the leftmost address. If it reaches an entry that is not a valid address, it stops reading the header. The client address is then the trusted proxy address just to the right of that entry. Requests with a malformed header from the same proxy therefore share that proxy's address, for example for login throttling. When the list is empty, the webserver ignores `X-Forwarded-For` and uses the connecting address.

The client address goes into the `host` field of webserver logs. The webserver also uses it as the session origin, as the key for per-address login throttling, and for the address allow-list of the debug API. When a request carries `X-Forwarded-For`, webserver logs add two fields: `peer` holds the connecting address and `xff` holds the header value.

If the list is not valid, the webserver does not start. For example, the webserver rejects `0.0.0.0/0`, `::/0`, and ranges that together cover every IPv4 or IPv6 address. List only the addresses of your proxies. If you use the [Gravwell load balancer](/distributed/loadbalancer), list the load balancer address on every webserver. See [Reverse Proxies and Client Addresses](hardening_reverse_proxies) for more information.

The webserver reads Trusted-Proxy only when it starts. Restart the webserver after you change the list.

### **Enable-CBAC**
Applies to:		Webserver  
Default Value:	false  
Example:		`Enable-CBAC=true`  
Description:	This setting enables the Gravwell CBAC fine grained access control system. See the [CBAC](/cbac/cbac) documentation for more information.

### **Ingester-State-Tracking-File**
Applies to:		Indexer  
Default Value:	`/opt/gravwell/etc/ingester_states.json`
Example:		`Ingester-State-Tracking-File=/mnt/storage/ingester_states.json`  
Description:	The Gravwell indexers track each ingester that has successfully connected to them so that the system can identify and display when previously seen ingesters are missing.  This file maintains that state.

### **Disable-Access-Log-Self-Ingest**
Applies to:		Webserver  
Default Value:	false  
Example:		`Disable-Access-Log-Self-Ingest=true`  
Description:	If enabled, the Gravwell webserver will maintain the access log (if enabled) but will not ingest the logs into the `gravwell` tag. This parameter is useful when you want to keep an access log but do not want to clutter the `gravwell` tag.

### **Tag-Accelerator-Definitions**
Applies to:		Webserver  
Default Value:	(empty)  
Example:		`Tag-Accelerator-Definitions=/opt/gravwell/etc/default.defs`  
Description:	This parameter specifies a file containing per-tag accelerator definitions, so that you can fine-tune your acceleration behavior when ingesting extremely large data sets. This configuration parameter can be specified multiple times so that you can load accelerator definitions from multiple files. See the [Accelerators](/configuration/accelerators) section for more information.

### **Max-Search-History**
Applies to:        Webserver  
Default Value:        `100`  
Example:        `Max-Search-History=256`  
Description:        The Max-Search-History parameter controls how many searches are kept for a user.  Search history is useful to be able to go back and examine old searches, or see what other users in your group are searching.  A larger history allows for a greater tail of old search strings, but if too many searches are kept in the history it can cause some slowdowns when interacting with the GUI.

(max-direct-query-searches)=
### **Max-Direct-Query-Searches**
Applies to:        Webserver  
Default Value:        `0` (unlimited)  
Example:        `Max-Direct-Query-Searches=8`  
Description:        The Max-Direct-Query-Searches parameter limits how many searches started through the [Direct Query API](/search/directquery/directquery) can run on the webserver at the same time. Searches that Logbot AI runs on a user's behalf, and the `execute_query` and `sample_tag_entries` tools of the [MCP server](mcp-tools), count against the same limit. When the limit is reached, `/api/search/direct` returns `429 Too Many Requests` with a `Retry-After: 30` header. A value of `0` means no limit.

### **Prebuff-Block-Hint**
Applies to:        Indexer  
Default Value:        `32`  
Example:        `Prebuff-Block-Hint=8`  
Description:        The Prebuff-Block-Hint specifies in megabytes a soft target that the indexer should shoot for when storing blocks of data.  Very high-throughput systems may want to push this value a little higher, where memory constrained systems may want to push this value lower.  This value is a soft target, and indexers will typically only engage it when ingest is occurring at high rates.

### **Prebuff-Max-Size**
Applies to:        Indexer  
Default Value:        `32`  
Example:        `Prebuff-Max-Size=128`  
Description:        The Prebuff-Max-Size parameter controls the maximum data size in megabytes the prebuffer will hold before forcing entries to disk.  The prebuffer is used to help optimize storage of entries when source clocks may not be very well synchronized.  A larger prebuffer means that the indexer can better optimize ingesters that are providing wildly out of order values.  Each well has its own prebuffer, so if your installation has 4 wells defined and a Prebuff-Max-Size of 256, the indexer can consume up to 1GB of memory holding data.  The prebuffer max size will typically only engage in high-throughput systems, as the prebuffer is periodically evicting entries and pushing them to the storage media all the time.  This is the second knob to turn (after Search-Pipeline-Buffer-Size) if your host system's OOM killer is terminating the Gravwell processes.

### **Prebuff-Max-Set**
Applies to:        Indexer  
Default Value:        `256`  
Example:        `Prebuff-Max-Set=256`  
Description:        The Prebuff-Max-Set specifies how many one-second blocks are allowed to be held in the prebuffer for optimization.  The more out of sync the timestamps are on entries provided by ingesters the larger this set should be.  For example, if you are consuming from sources that might have as much as a 2 hour swing in timestamps you might want to set this value to 7200, but if your data typically arrives with very tight timestamp tolerances you can shrink this value down as low as 10.  The Prebuff-Max-Size controls will still engage and force prebuffer evictions, so setting this value too high hurts less than setting it too low.

### **Prebuff-Tick-Interval**
Applies to:        Indexer  
Default Value:        `3`  
Example:        `Prebuff-Tick-Interval=4`  
Description:        The Prebuff-Tick-Interval parameter specifies in seconds how often the prebuffer should engage an artificial eviction of entries located in the prebuffer.  The prebuffer is always evicting values to persistent storage when there is active ingestion, but in very low-throughput systems this value can be used to ensure that entries are forcibly pushed to persistent storage.  Gravwell will never allow data to be lost when it can help it; when gracefully shutting down indexers the prebuffer ensures all entries make it to the persistent storage.  However, if you don’t have a lot of faith in the stability of your hosts you may want to set this interval closer to 2 to ensure that system failures, or angry admins, can’t pull the rug out from under the indexers.

### **Prebuff-Sort-On-Consume**
Applies to:        Indexer  
Default Value:        `false`  
Example:        `Prebuff-Sort-On-Consume=true`  
Description:        The Prebuff-Sort-On-Consume parameter tells the prebuffer to sort blocks of data prior to pushing them to disk.  The sorting process is only applied to the individual block, and does NOT guarantee that data is sorted when entering the pipeline.  Sorting blocks prior to storage also incurs a significant performance penalty in ingestion.  Almost all installations should leave this value as false.

### **Max-Block-Size**
Applies to:        Indexer  
Default Value:        `1`  
Example:        `Max-Block-Size=8`  
Description:        The Max-Block-Size specifies a value in megabytes and is used as a hint to tell indexers the maximum block size they can generate when pushing entries into the pipeline.  Larger blocks reduce pressure on the pipeline, but increase memory pressure.  Large memory and high throughput systems can increase this value to increase throughput, smaller memory systems can decrease this size to reduce memory pressure.  The Prebuff-Block-Hint and Max-Block-Size parameters intersect to provide two knobs that tune ingest and search throughput.  At Gravwell, on 128GB nodes, a Max-Block-Size of 16 and a Prebuff-Block-Hint of 8 achieve a clean 1GB/s of search throughput and 1.25 million entries per second of ingest.

(config_params_render_store_limit)=
### **Render-Store-Limit**
Applies to:		Webserver  
Default Value:	1024  
Example:		`Render-Store-Limit=512`  
Description:	The Render-Store-Limit parameter specifies how many megabytes a search renderer can store.

### **Search-Control-Script**
Applies to:		Webserver  
Default Value:
Example:		`Search-Control-Script=/opt/gravwell/etc/authscripts/limits.grv`  
Description:	The Search-Control-Script parameter is a list parameter which can specify scripts to be applied at search time. Being a list parameter, it can be specified multiple times to specify multiple scripts. These scripts can apply additional restrictions to searches executed by users. All scripts are executed for every search. Contact Gravwell for more information about search control scripts.

### **Webserver-Resource-Store**
Applies to:		Webserver  
Default Value:	`/opt/gravwell/resources/webserver`  
Example:		`Webserver-Resource-Store=/tmp/path/to/resources/webserver`  
Description:	The Webserver-Resource-Store parameter specifies where the webserver should store its resources. This directory **must** be unused by any other process and cannot be specified as the resource location for the indexer or datastore.

### **Indexer-Resource-Store**
Applies to:		Indexer  
Default Value:	`/opt/gravwell/resources/indexer`  
Example:		`Indexer-Resource-Store=/tmp/path/to/resources/indexer`  
Description:	The Indexer-Resource-Store parameter specifies where the indexer should store its resources. This directory **must** be unused by any other process and cannot be specified as the resource location for the webserver or datastore.

### **Datastore-Resource-Store**
Applies to:		Datastore  
Default Value:	`/opt/gravwell/resources/datastore`  
Example:		`Datastore-Resource-Store=/tmp/path/to/resources/datastore`  
Description:	The Datastore-Resource-Store parameter specifies where the datastore should store its resources. This directory **must** be unused by any other process and cannot be specified as the resource location for the indexer or webserver.

(config_params_resource-max-size)=
### **Resource-Max-Size**
Applies to:		Webserver, Datastore, and Indexer  
Default Value:	`536870912`  
Example:		`Resource-Max-Size=1000000000`  
Description:	The Resource-Max-Size parameter specifies the maximum size of resources in bytes.

### **Docker-Secrets**
Applies to:		Webserver, Datastore, and Indexer  
Default Value:	`false`  
Example:		`Docker-Secrets=true`  
Description:	The Docker-Secrets parameter tells Gravwell that it should attempt to read the ingest, control, and search agent secrets from [Docker secrets](https://docs.docker.com/engine/swarm/secrets/). It expects the secrets to be named `ingest_secret`, `control_secret`, and `search_agent_secret`, respectively, and they should be accessible from within the VM in the `/run/secrets/` directory.

### **HTTP-Proxy**
Applies to:		Webserver  
Default Value:
Example:		`HTTP-Proxy=wwwproxy.example.com:8080`  
Description:	The HTTP-Proxy parameter configures a proxy to be used for HTTP and HTTPS requests by the webserver. It is effectively equivalent to setting the environment variable $http_proxy and allows the same syntax.  The specified proxy value will be used for both `HTTP` and `HTTPS` requests.

### **Webserver-Ingest-Groups**
Applies to:		Webserver  
Default Value:
Example:		`Webserver-Ingest-Groups=ingestUsers`  
Description:	The Webserver-Ingest-Groups parameter is a list parameter which specifies groups whose users are allowed to ingest entries directly via the Gravwell web API. As a list parameter, it can be specified multiple times to enable multiple groups to ingest via web API. When [CBAC](/cbac/cbac) is enabled, this configuration parameter is ignored.

### **Disable-Update-Notification**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Disable-Update-Notification=false`  
Description:	If Disable-Update-Notification is set to true, the web UI will not present a notification when a new version of Gravwell is available.

### **Disable-Feature-Popups**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Disable-Feature-Popups=true`  
Description:	If Disable-Feature-Popups is set to true, the Gravwell UI will no longer display popup notifications when new features are added.

### **Disable-Stats-Report**
Applies to: Webserver  
Default Value: false  
Example: `Disable-Stats-Report=true`  
Description:	Setting this parameter to true will tell the webserver's [metrics reporting routine](/metrics) to send only minimal information about the license, omitting the broader system statistics.

### **Temp-Dir**
Applies to:		Webserver  
Default Value:	`/opt/gravwell/tmp`  
Example:		`Temp-Dir=/tmp/gravtmp`  
Description:	The Temp-Dir parameter specifies a directory which can be used for temporary Gravwell files without risk of interference from other processes. It is used to store uploaded kits before installation, among other uses.

### **Ingest-Throttle-Threshold**
Applies to:		Indexer  
Default Value:	`95`  
Example: `Ingest-Throttle-Threshold=75`  
Description:	The Ingest-Throttle-Threshold parameter specifies at what percentage used disk space the indexer should begin throttling data ingest. If data ageout parameters are set, the indexer forces a check to see if any data can be deleted according to the ageout rules. Regardless of ageout parameters, until free disk space drops below the threshold, data ingest is stopped.

### **Insecure-User-Unsigned-Kits-Allowed**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Insecure-User-Unsigned-Kits-Allowed=true`  
Description:	This parameter, if set, allows all users to install unsigned kits. We strongly recommend against enabling this option.

### **Disable-Search-Agent-Notifications**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Disable-Search-Agent-Notifications=true`  
Description:	If set to true, this parameter prevents the web UI from displaying a notification if the search agent fails to check in. This is useful if you have disabled the search agent and do not want to see the notification.

### **Indexer-Storage-Notification-Threshold**
Applies to:		Indexer  
Default Value:		`85`  
Example:		`Indexer-Storage-Notification-Threshold=98`  
Description:		A percentage value which determines when to warn about storage usage.  If the value is above 0, a notification will be thrown whenever a storage device that is used by the Indexer uses more than the specified storage percentage.  The value MUST be between 0 and 99.

### **Disable-Network-Script-Functions**
Applies to:		Webserver and Searchagent
Default Value:	`false`  
Example:		`Disable-Network-Script-Functions=true`  
Description:	Disable network functions in certain search modules and automations. When set in the webserver, this parameter will disable the DNS search module as well as network functions in the anko search module. When set in the search agent, this parameter will disable flow nodes that use the network, network functions in the Go flow node, and network functions in scheduled scripts.

### **Webserver-Enable-Frame-Embedding**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Webserver-Enable-Frame-Embedding=true`  
Description:	By default, the webserver disallows Gravwell pages from being rendered within frames by setting the header X-Frame-Options: deny. Setting this configuration parameter to 'true' will eliminate that header, allowing the pages to be embedded within frames.

### **Webserver-Content-Security-Policy**
Applies to:		Webserver  
Default Value:	``  
Example:		`Webserver-Content-Security-Policy="default-src https:"`  
Description:	This parameter allows the administrator to define a Content-Security-Policy header which will be sent with all Gravwell pages. This is an important security option and should be set for your organization based on your deployment requirements, such as requiring https-only.

### **Default-Language**
Applies to:		Webserver  
Default Value:		`en_US`  
Example:		`Default-Language=en_US`  
Description:		Setting the Default-Language parameter controls what is provided on the unauthenticated API at /api/language and is used by the GUI to determine which language should be default in deployments with multiple languages. This is the fallback if the user has not chosen a language and their browser is not providing a preferred language via `window.navigator.language`.

### **Disable-Map-Tile-Server-Proxy**
Applies to:		Webserver  
Default Value:	`false`  
Example:		`Disable-Map-Tile-Server-Proxy=true`  
Description:	This parameter controls Gravwell's built-in maps proxy. To avoid placing undue load on map servers, the Gravwell webserver caches map tiles. However, use of the proxy means that the requests sent to the actual map servers originate from the Gravwell webserver rather than the user's web browser; if the Gravwell installation is on a locked-down network, this may fail due to outgoing HTTP being disabled. Setting `Disable-Map-Tile-Server-Proxy` to true will disable the built-in proxy and cause the GUI to make map requests directly. If the proxy is disabled and the `Map-Tile-Server` parameter is also set, the GUI will make its requests to that server.

### **Map-Tile-Server**
Applies to:		Webserver  
Default Value:	``  
Example:		`Map-Tile-Server=https://maps.example.com/osm/`  
Description:	The Map-Tile-Server parameter allows the administrator to define a different source for map tiles. By default, Gravwell will fetch tiles from a Gravwell map server, falling back to OpenStreetMap servers if necessary. Setting this parameter forces Gravwell to use *only* the specified server. The URL specified should be a prefix to the standard OpenStreetMap tile server format as defined [here](https://wiki.openstreetmap.org/wiki/Tile_servers), leaving out the z/x/y coordinate parameters. For example, if tiles may be accessed at `https://maps.wikimedia.org/osm-intl/${z}/${x}/${y}.png`, e.g. https://maps.wikimedia.org/osm-intl/0/1/2.png, you could set `Map-Tile-Server=https://maps.wikimedia.org/osm-intl/`.

### **Gravwell-Tile-Server-Cooldown-Minutes**
Applies to:		Webserver  
Default Value:	5  
Example:		`Gravwell-Tile-Server-Cooldown-Minutes=1`  
Description:	When the Gravwell tile proxy is operating in normal mode (not disabled, `Map-Tile-Server` parameter not set), it will attempt to fetch map tiles from a Gravwell-operated server. If a request sent to that server fails, the proxy will instead fall back to openstreetmap.org servers for the duration of the cooldown. Setting this parameter to 0 disables the cooldown.

### **Gravwell-Tile-Server-Cache-MB**
Applies to:		Webserver  
Default Value:	4  
Example:		`Gravwell-Tile-Server-Cache-MB=32`  
Description:	The Gravwell tile proxy maintains a cache of recently-accessed tiles to speed up map rendering. This parameter controls how many megabytes of storage the cache may use.

### **Gravwell-Tile-Server-Cache-Timeout-Days**
Applies to:		Webserver  
Default Value:	7  
Example:		`Gravwell-Tile-Server-Cache-Timeout-Days=2`  
Description:	The Gravwell tile proxy maintains a cache of recently-accessed tiles to speed up map rendering. This parameter controls the maximum number of days a cached tile should be considered valid; after that time has elapsed, the tile will be purged and re-fetched from the upstream server.

### **Disable-Single-Indexer-Optimization**
Applies to:		Webserver  
Default Value:	false  
Example:		`Disable-Single-Indexer-Optimization=true`  
Description:	When Gravwell is used with a single indexer, it will by default run all modules (except for the render module) on the *indexer* to reduce the amount of data transferred from the indexer to the webserver. This option disables that optimization. We strongly recommend leaving this option set to `false` unless instructed by Gravwell support.

### **Library-Dir**
Applies to:		Webserver  
Default Value:	`/opt/gravwell/libs`  
Example:		`Library-Dir=/scratch/libs`  
Description:	Scheduled scripts may import additional libraries using the `include` function. These libraries are fetched from an external repository and cached locally; this configuration option sets the directory in which the cached libraries are stored.

### **Library-Repository**
Applies to:		Webserver  
Default Value:	`https://github.com/gravwell/libs`  
Example:		`Library-Repository=https://github.com/example/gravwell-libs`  
Description:	Scheduled scripts may import additional libraries using the `include` function. These libraries are loaded from files found in the repository specified by this parameter. By default, it points to a Gravwell-maintained repository of convenient libraries. If you wish to provide your own set of libraries, set this parameter to point at a git repository you control.

### **Library-Commit**
Applies to:		Webserver  
Default Value:  
Example:		`Library-Commit=19b13a3a8eb877259a06760e1ee35fae2669db73`  
Description:	Scheduled scripts may import additional libraries using the `include` function. These libraries are loaded from files found in the repository specified by the `Library-Repository` option. By default, Gravwell uses the latest version. If a git commit string is specified, Gravwell will attempt to use the specified version of the repository instead.

### **Disable-Library-Repository**
Applies to:		Webserver  
Default Value:	false  
Example:		`Disable-Library-Repository=true`  
Description:	Scheduled scripts may import additional libraries using the `include` function. Setting `Disable-Library-Repository` to true disables this functionality.

### **Gravwell-Kit-Server**
Applies to:	Webserver  
Default Value:	https://kits.gravwell.io/kits  
Example:	`Gravwell-Kit-Server=http://internal.mycompany.io/gravwell/kits`  
Description:	Overrides the Gravwell kitserver host. This can be useful in airgapped or segmented deployments where you host a mirror of the Gravwell kitserver.  Set this value to an empty string to completely disable access to the remote kitserver.
Example:
```
Gravwell-Kit-Server="" #disable remote access to gravwell kitserver
Gravwell-Kit-Server="http://gravwell.mycompany.com/kits" #override to use internal mirror
```

### **Kit-Verification-Key**
Applies to: Webserver  
Default Value:  
Example: `Kit-Verification-Key=/opt/gravwell/etc/kits-pub.pem`  
Description:	Specifies a file containing a public key to use when verifying kits from the kitserver. Set this value if you have specified an alternate Gravwell-Kit-Server; it is not necessary when using Gravwell's official kit server. Keys suitable for signing kits can be generated with the [gencert](https://github.com/gravwell/gencert) utility.

### **Disable-User-Ingester-Config-Reporting**
Applies to: Webserver  
Default Value: false  
Example: `Disable-User-Ingester-Config-Reporting=true`  
Description:	Tells the webserver that regular (non-admin) users should not receive the Configuration field of ingester state updates. Although the configurations do not include ingest secrets or other "sensitive" items, you may wish to keep the entire configuration secret from regular users; this option does that.

### **Disable-Ingester-Config-Reporting**
Applies to: Webserver  
Default Value: false  
Example: `Disable-Ingester-Config-Reporting=true`  
Description:	Tells the webserver that NO users should receive the Configuration field of ingester state updates. Although the configurations do not include ingest secrets or other "sensitive" items, you may wish to keep the entire configuration secret from ALL users; this option does that.

### **Disable-Indexer-Overload-Warning**
Applies to:	Indexer  
Default Value:	false  
Example:	`Disable-Indexer-Overload-Warning=true`  
Description: If this parameter is set, the indexer will not send notifications when it considers itself 'overloaded'.

### **MFA-Required**
Applies to: Webserver  
Default Value:  false  
Example:    `MFA-Required=true`  
Description:    If set to true, all local (non-SSO) users will be required to configure and use MFA for authentication.  

### **MFA-Issuer-Name**
Applies to: Webserver  
Default Value: Gravwell  
Example: `MFA-Issuer-Name="BigCo Gravwell Cluster"`  
Description: Sets the "issuer" field for TOTP MFA authentication. This controls the name which will appear in your authentication application. The default, "Gravwell", is suitable for most cases.

### **Ditto-Max-Workers**
Applies to: Indexer  
Default Value: 1  
Example: `Ditto-Max-Workers=8`  
Description: Sets the number of parallel worker processes for [Ditto](/configuration/ditto) transfers.

### **Ageout-Time**
Applies to:		Indexer  
Default Value:	`00:00` (midnight UTC)  
Example:		`Ageout-Time=03:00`  
Description:	Sets the default time of day (in 24-hour UTC format) at which time-based ageout is performed for all wells. By default, time-based ageout occurs at midnight UTC. Individual wells can override this default using the `Ageout-Time-Override` directive. See the [ageout documentation](/configuration/ageout) for more information.
 
## AI

The `[AI]` configuration section controls [Logbot AI](/search/ai/ai) and the embedding model used by the [semantic](/search/semantic/semantic) search module.

```
[AI]
Enable=true
Embedding-URL="https://ai.example.com/v1/embeddings"
Embedding-Model="qwen3-embedding:8b"
```

### **Enable**
Default Value: true  
Example: `Enable=false`  
Description: Enable or disable the Logbot AI system. When disabled, no AI features are available to any user.  

(ai-server-url)=
### **AI-Server-URL**
Default Value: https://api.gravwell.ai/  
Example: `AI-Server-URL="https://ai.example.com"`  
Description: The URL of the remote AI service used for chat completions. This is either the Gravwell-hosted service or an OpenAI-compatible API endpoint. Not used with `Provider=bedrock`; the webserver refuses to start if both are set. Use `AWS-Endpoint` to override the Bedrock endpoint.  

### **Third-Party-Provider**
Default Value: false  
Example: `Third-Party-Provider=true`  
Description: When set to true, Gravwell will treat the AI server as a third-party OpenAI-compatible API rather than a Gravwell AI appliance. This disables license-based authentication, and the AI health check asks the provider's `/v1/models` endpoint whether it offers `Model` in place of querying the appliance. Requires `Model` to be set. Cannot be combined with `Provider=bedrock`.  

(ai-provider)=
### **Provider**
Default Value: (none)  
Example: `Provider=bedrock`  
Description: Selects a native AI provider in place of `AI-Server-URL`. The only supported value is `bedrock`, which sends Logbot requests to the [Amazon Bedrock](bedrock-setup) Converse API. Leave it empty to use the Gravwell-hosted service or a `Third-Party-Provider`. With `Provider=bedrock`, `Model` and `AWS-Region` are required, and the webserver refuses to start if `Third-Party-Provider`, `AI-Server-URL` or `Include-Header` is also set. Any other value is refused at startup.  

### **Model**
Default Value: (none)  
Example: `Model="gpt-4o"`  
Description: The model name to use for chat completions. Required when `Third-Party-Provider` is true or `Provider=bedrock`. With Bedrock, this is a model ID or an inference profile ID or ARN, such as `us.amazon.ergo-1.0`. Ignored when using the Gravwell-hosted AI service.  

### **AWS-Region**
Default Value: (none)  
Example: `AWS-Region=us-east-2`  
Description: The AWS region of the Bedrock runtime that Logbot calls. Required with `Provider=bedrock`, and refused without it.  

### **AWS-API-Key**
Default Value: (none)  
Example: `AWS-API-Key="<Bedrock API key>"`  
Description: An optional Amazon Bedrock API key, sent as a bearer token. When it is not set, Gravwell uses `AWS_BEARER_TOKEN_BEDROCK` from the webserver's environment if that is set, or else signs requests (SigV4) with credentials from the default AWS credential chain, such as the EC2 instance profile. Only valid with `Provider=bedrock`.  

### **AWS-Endpoint**
Default Value: (none)  
Example: `AWS-Endpoint="https://vpce-0123456789abcdef0-abcdefgh.bedrock-runtime.us-east-2.vpce.amazonaws.com"`  
Description: An optional override of the `bedrock-runtime` endpoint, such as a VPC interface endpoint. It must be an `http://` or `https://` URL, and `https://` is required with an `AWS-API-Key`. When it is not set, the AWS SDK chooses the endpoint for `AWS-Region`. Only valid with `Provider=bedrock`.  

(max-ai-tokens)=
### **Max-AI-Tokens**
Default Value: 131072, or 8192 with `Provider=bedrock`  
Example: `Max-AI-Tokens=8192`  
Description: The Max-AI-Tokens defines the maximum number of completion tokens for a given model. This essentially controls the context window and ensures continued interactions do not exceed the context size of the configured model. This value must not exceed the maximum output tokens the configured model accepts, or the provider will reject requests; see [Setting Max-AI-Tokens](setting-max-ai-tokens).  

### **Max-AI-Context-Tokens**
Default Value: 1000000, or 200000 with `Provider=bedrock`  
Example: `Max-AI-Context-Tokens=128000`  
Description: The context window, in tokens, that Logbot budgets a conversation against when using a `Third-Party-Provider` or `Provider=bedrock`. Logbot warns the user once a conversation has used 90% of it. Set it to the context window of the configured model. Ignored when using the Gravwell-hosted AI service, which reports its own.  

### **Max-AI-Tool-Iterations**
Default Value: 128  
Example: `Max-AI-Tool-Iterations=16`  
Description: The maximum number of tool-call iterations the Logbot agent can perform per chat request. 

### **Include-Header**
Default Value: (none)  
Example: `Include-Header="Authorization: Bearer sk-abc123"`  
Description: Additional HTTP headers to include in requests to the AI server. This is primarily used for authentication with third-party providers. Multiple headers can be specified by repeating the directive. Not used with `Provider=bedrock`; the webserver refuses to start if both are set.  

### **System-Prompt-File**
Default Value: (none)  
Example: `System-Prompt-File="/opt/gravwell/etc/ai-system-prompt.txt"`  
Description: Path to a file containing a custom system prompt. When set, the contents of this file are used as the system prompt for all Logbot conversations.  

(embedding-url)=
### **Embedding-URL**
Default Value: (none)  
Example: `Embedding-URL="https://ai.example.com/v1/embeddings"`  
Description: The URL of an OpenAI-compatible `/v1/embeddings` endpoint used to generate vector embeddings for search phrases. Setting this directive is what enables the [semantic](/search/semantic/semantic) search module; when it is empty, any query using `semantic` will fail to parse. `Embedding-Model` must also be set. This directive is independent of `Enable`, which controls only Logbot chat features.  

### **Embedding-Model**
Default Value: (none)  
Example: `Embedding-Model="qwen3-embedding:8b"`  
Description: The name of the embedding model to request from the endpoint given by `Embedding-URL`. Required whenever `Embedding-URL` is set; the webserver will refuse to start otherwise. This must be the same model used to generate the embeddings attached to entries at ingest time by the [vector preprocessor](/ingesters/preprocessors/vector), as embeddings produced by different models are not comparable.  

### **Embedding-Token**
Default Value: (none)  
Example: `Embedding-Token="sk-abc123"`  
Description: A bearer token sent in the `Authorization` header of requests to the embedding endpoint. Omit this directive for endpoints which do not require authentication.  

## MCP Client

The `[MCP-Client]` configuration section defines external MCP servers that Gravwell's Logbot agent can connect to for additional tools. Multiple MCP clients can be configured by providing multiple named sections.

```
[MCP-Client "my-tools"]
	URL="https://my-mcp-server.example.com/mcp"
	Header="Authorization: Bearer my-token"
    Tool-Call-Timeout="90s"
```

### **URL**
Default Value: (none)  
Example: `URL="https://my-mcp-server.example.com/mcp"`  
Description: The Streamable HTTP endpoint URL of the external MCP server. Required.  

### **Header**
Default Value: (none)  
Example: `Header="Authorization: Bearer my-token"`  
Description: Additional HTTP headers to include in requests to the MCP server, in "Key: Value" form. Multiple headers can be specified by repeating the directive.  

### **Insecure-Skip-TLS-Verify**
Default Value: false  
Example: `Insecure-Skip-TLS-Verify=true`  
Description: Do not validate the TLS certificate presented by the MCP server. This allows connecting to an MCP server using a self-signed certificate. 

### **Enable-Standalone-SSE**
Default Value: false  
Example: `Enable-Standalone-SSE=true`  
Description: Open the standalone SSE stream that an MCP server uses to send server-initiated messages. Logbot does not need this stream for most servers, so it is off by default. Enable it only for a server that delivers tool results on the standalone stream instead of in the response to the call; without it, calls to such a server never complete. When enabled, a server that is slow to open the stream can delay the start of each Logbot request.  

### **Tool-Call-Timeout**
Default Value: 2m  
Example: `Tool-Call-Timeout="5m"`  
Description: The maximum time a single tool call to this MCP server may take. A call that runs longer is abandoned and reported to Logbot as an error, so an unresponsive server cannot stall a conversation. Increase the value for servers whose tools legitimately run longer. The value must be a positive duration such as `45s` or `10m`; the webserver will refuse to start otherwise. Tools built into Gravwell are not affected by this setting.  

## Password Control

The `[Password-Control]` configuration section can be used to enforce password complexity rules when users are created or passwords are changed. Options set in this block apply only to webservers. These complexity configuration rules do not apply when using Single Sign On.

```{note}
The `Password-Control` section should not be declared more than once.
```

```
[Password-Control]
	Min-Length=8
	Require-Uppercase=true
	Require-Lowercase=true
	Require-Number=true
	Require-Special=true
```

### **Min-Length**
Default Value:	0  
Example:		`Min-Length=8`  
Description:	`Min-Length` specifies the minimum character length of passwords.

### **Require-Uppercase**
Default Value:	false  
Example:		`Require-Uppercase=true`  
Description:	If `Require-Uppercase` is set, passwords must contain at least one upper-case character.

### **Require-Lowercase**
Default Value:	false  
Example:		`Require-Lowercase=true`  
Description:	If `Require-Lowercase` is set, passwords must contain at least one lower-case character.

### **Require-Number**
Default Value:	false  
Example:		`Require-Number=true`  
Description:	If `Require-Number` is set, passwords must contain at least one numeric digit.

### **Require-Special**
Default Value:	false  
Example:		`Require-Special=true`  
Description:	If `Require-Special` is set, passwords must contain at least one "special" character. The set of special characters includes all Unicode characters which are not numbers or letters.

## Well Configuration

The parameters in this section apply to well specifications, including the `Default-Well` specification. Well configurations only apply to *indexers*; they are ignored by webservers. Below is a sample of two well configurations, `Default-Well` and another well named "pcap".

```
[Default-Well]
	Location=/opt/gravwell/storage/default/
	Cold-Location=/opt/gravwell/cold-storage/default
	Accelerator-Name=fulltext
	Accelerator-Engine-Override=bloom
	Max-Hot-Storage-GB=20

[Storage-Well "pcap"]
	Location=/opt/gravwell/storage/pcap
	Cold-Location=/opt/gravwell/cold-storage/pcap
	Hot-Duration=1D
	Cold-Duration=12W
	Delete-Frozen-Data=true
	Max-Hot-Storage-GB=20
	Disable-Compression=true
	Tags=pcap
```

The configuration file should contain exactly one `Default-Well` section. It may also include one or more `Storage-Well` sections.

Refer to the [ageout documentation](ageout) for more information on how wells move entries between hot, cold, and archive storage.

### **Location**
Default Value:	`/opt/gravwell/storage/default` for `Default-Well`, none for `Storage-Well`  
Example:		`Location=/opt/gravwell/storage/foo`  
Description:	This parameter controls where the well stores "hot" data. No two wells should be allowed to point at the same directory!

### **Tags**
Every well but the `default` well must contain one or more `Tag` assignments that specify specific tags the well should contain or globbing patterns that may match tags that either exist now or may be created in the future. For example, if a well contains `Tags=foo`, then that well will contain all entries with the `foo` tag.  Well definitions can contain multiple `Tags` blocks, `Tags` definitions that specify complete tag names will create the tags on startup.

Well tag definitions treat "concrete" tags with higher precedence than globbing patterns. For example, if well A contains `Tags=foobar` and well B contains `Tags=foo*`, then the `foobar` tag will be created on startup and assigned to well A with no error even though the definitions overlap.  This allows for building well definitions for data sources that may engage many low volume tags with a few high volume tags on specific wells.  Corelight is a good example where the conn flow tags will dominate the data volumes but many other corelight tags will be generated.


```{note}
Overlapping or colliding glob patterns can only be resolved by applying them to tags that have been created, Gravwell cannot detect collisions of globbing patterns if a tag does not exist that would express the collision.
```

#### Example Well Definition with Tags

This example well definition assigns two high volume tags to specific wells with a third well containing a globbing pattern to catch all other tags.

```
[Storage-Well "corelight-conn"]
	Location=/opt/gravwell/storage/corelight_conn
	Hot-Duration=365d
	Delete-Cold-Data=true
	Tags=corelight_conn

[Storage-Well "corelight-dns"]
	Location=/opt/gravwell/storage/corelight_dns
	Hot-Duration=365d
	Delete-Cold-Data=true
	Tags=corelight_dns

# catch all well definition for all other corelight tags
[Storage-Well "corelight"]
	Location=/opt/gravwell/storage/corelight
	Hot-Duration=365d
	Delete-Cold-Data=true
	Tags=corelight*
```

### Ageout Options

#### **Hot-Duration**
Default Value:  
Example:		`Hot-Duration=1w`  
Description:	This parameter determines how long data remains in the "hot" storage location. The value should consist of a number followed by a suffix, either "d" for "day" or "w" for "week"; thus `Hot-Duration=30d` indicates that data should be kept for 30 days. Note that data will not actually be moved out of hot storage unless the `Cold-Location` parameter is specified or `Delete-Cold-Data` is set to true.

#### **Cold-Location**
Default Value:  
Example:		`Cold-Location=/opt/gravwell/cold_storage/foo`  
Description:	This parameter sets the storage location for cold data, data which has been moved out of the hot store specified by `Location`.

#### **Cold-Duration**
Default Value:  
Example:		`Cold-Duration=365d`  
Description:	This parameter determines how long data remains in the "cold" storage location. Data will not actually be moved out of cold storage unless `Delete-Frozen-Data` is set to true.

#### **Max-Hot-Storage-GB**
Default Value:  
Example:		`Max-Hot-Storage-GB=100`  
Description:	This parameter sets a maximum disk consumption for a given well's hot storage, in gigabytes. If this number is exceeded, the oldest data will be migrated to cold storage (if possible), sent to cloud storage (if configured), or deleted (if allowed).

#### **Max-Cold-Storage-GB**
Default Value:  
Example:		`Max-Cold-Storage-GB=100`  
Description:	This parameter sets a maximum disk consumption for a given well's cold storage, in gigabytes. If this number is exceeded, the oldest data will be sent to cloud storage (if configured) and deleted (if allowed).

#### **Hot-Storage-Reserve**
Default Value:  
Example:		`Hot-Storage-Reserve=10`  
Description:	This parameter tells the well that it must leave at least a particular percentage free on the disk. Thus, if `Hot-Storage-Reserve=10` is set, the well will attempt to age-out data from hot storage when the disk reaches 90% utilization.

#### **Cold-Storage-Reserve**
Default Value:  
Example:		`Cold-Storage-Reserve=10`  
Description:	This parameter tells the well that it must leave at least a particular percentage free on the disk. Thus, if `Cold-Storage-Reserve=10` is set, the well will attempt to age-out data from cold storage when the disk reaches 90% utilization.

#### **Delete-Cold-Data**
Default Value:	false  
Example:		`Delete-Cold-Data=true`  
Description:	Setting this parameter true means that data can be deleted from the hot storage location when one of the ageout criteria has been met.

#### **Delete-Frozen-Data**
Default Value:	false  
Example:		`Delete-Frozen-Data=true`  
Description:	Setting this parameter true means that data can be deleted from the cold storage location when one of the ageout criteria has been met.

#### **Archive-Deleted-Shards**
Default Value:	false  
Example:		`Archive-Deleted-Shards=true`  
Description:	If this option is set, the well will attempt to upload shards to an external archive server before deleting them. Note that this will only work if the `[Cloud-Archive]` section is configured!

#### **Required-Retention**
Default Value: disabled  
Example:	`Required-Retention=90d`  
Description:   This parameter specifies a hard requirement on data retention in a well regardless of other ageout parameters.  Required-Retention can be viewed as a safety mechanism which prevents data deletion if a specific retention period is not maintained.  If the system runs out of storage due to the hard retention requirement, Gravwell will stop ingesting data.

#### **Disable-Compression, Disable-Hot-Compression, Disable-Cold-Compression**
Default Value:	false  
Example:		`Disable-Compression=true`  
Description:	These parameters control user-mode compression of data in the wells. By default, Gravwell will compress data in the well. Setting `Disable-Hot-Compression` or `Disable-Cold-Compression` will disable it for the hot or cold storage, respectively; setting `Disable-Compression` disables it for both.

#### **Enable-Transparent-Compression, Enable-Hot-Transparent-Compression, Enable-Cold-Transparent-Compression**
Default Value:	false  
Example:		`Enable-Transparent-Compression=true`  
Description:	These parameters control kernel-level, transparent compression of data in the wells. If enabled, Gravwell can instruct the `btrfs` filesystem to transparently compress data. This is more efficient than user-mode compression. Setting `Enable-Transparent-Compression` true automatically turns off user-mode compression. Note that setting `Disable-Compression=true` will **disable** transparent compression.

#### **Ageout-Time-Override**
Default Value:	(inherits from `Ageout-Time` global parameter, or midnight UTC if not set)  
Example:		`Ageout-Time-Override=19:00`  
Description:	This parameter allows you to specify a particular time (in 24-hour UTC format) at which the ageout routine should run for this well, overriding the global `Ageout-Time` setting. See the [ageout documentation](/configuration/ageout) for more information.

### Acceleration Options

#### **Accelerator-Name**
Default Value:	  
Example:		`Accelerator-Name=json`  
Description:	Setting the `Accelerator-Name` parameter (and the `Accelerator-Args` parameter) enables acceleration on the well. See [the acceleration documentation](/configuration/accelerators) for more information.

#### **Accelerator-Args**
Default Value:	  
Example:		`Accelerator-Args="username hostname \"strange-field.with.specials\".subfield"`  
Description:	Setting the `Accelerator-Args` parameter (and the `Accelerator-Name` parameter) enables acceleration on the well. See [the acceleration documentation](/configuration/accelerators) for more information.

#### **Accelerator-Engine-Override**
Default Value:	"index"  
Example:		`Accelerator-Engine-Override=bloom`  
Description:	Selects the acceleration engine to be used. By default, the indexing accelerator will be used. Setting this parameter to "bloom" will instead select the bloom filter.

#### **Collision-Rate**
Default Value:	0.001  
Example:		`Collision-Rate=0.01`  
Description:	Sets the accuracy of the bloom filter acceleration engine. Must be a value between 0.1 and 0.000001.

### General Options

#### **Disable-Replication**
Default Value:	false  
Example:		`Disable-Replication=true`  
Description:	If set, the contents of this well will not be replicated.

#### **Enable-Quarantine-Corrupted-Shards**
Default Value:	false  
Example:		`Enable-Quarantine-Corrupted-Shards=true`  
Description:	If set, corrupted shards which cannot be recovered will be copied to a quarantine location for later analysis. By default, badly corrupted shards may be deleted.

#### **Ditto-Target**
Default Value:    
Example: `Ditto-Target=new-cluster`  
Description: Specifies that this well should be duplicated to the given [Ditto](/configuration/ditto) target. Can be specified multiple times to duplicate to multiple targets.

## Ditto Target Configuration

The `[Ditto-Target]` section configures [Ditto](/configuration/ditto) target clusters, Gravwell clusters which will receive data duplicated from the local indexers' wells. This section is only applicable to indexers.

Here's an example of a simple target definition:

```
[Ditto-Target "new-cluster"]
	Encrypted-Backend-Target=newidx1.example.org
	Encrypted-Backend-Target=newidx2.example.org
	Ingest-Secret=xyzzy
	Start-Time="2024-01-01T00:00:00"
```

A Ditto target uses the same basic configuration block as an [ingester](ingesters_global_configuration_parameters), specifying indexer targets and ingest secrets. 

The following parameters are specific to Ditto.

### **Start-Time**
Default Value:    
Example: `Start-Time=2025-01-01T00:00:00`  
Example: `Start-Time=1738100446`  
Description: If set to a timestamp (we recommend Unix epoch timestamps or RFC3339 format), this Ditto target will only be sent data from after that timestamp. Specifically, we will find the shard containing that timestamp and duplicate that shard and all following shards.

### **Unresolvable-Tag-Destination**
Default Value:    
Example: `Unresolvable-Tag-Destination=unresolvable_ditto_tag`  
Description: In some rare cases, the Ditto system may find entries in a shard whose tags do not correspond to any known tag (this can happen if you manually edited `tags.dat`, which is highly discouraged!). By default, these entries are dropped, but if `Unresolvable-Tag-Destination` is set, they will instead be re-tagged with the specified tag.


## Replication Configuration

The `[Replication]` section configures [Gravwell's replication capability](/configuration/replication). An example configuration might look like this:

```
[Replication]
	Disable-Server=true
	Peer=10.0.0.1
	Storage-Location=/opt/gravwell/replication_storage
```

The replication configuration block only applies to indexers.

### **Peer**
Default Value:  
Example:		`Peer=10.0.0.1:9406`  
Description:	The `Peer` parameter specifies a replication peer. It takes an IP or hostname, with an optional port at the end. If no port is specified, the default port (9406) is used. `Peer` may be specified multiple times.

### **Listen-Address**
Default Value:	":9406"  
Example:		`Listen-Address=192.168.1.1:9406`  
Description:	This parameter defines the IP and port on which Gravwell should listen for *incoming* replication connections. By default, it listens on all interfaces on port 9406.

### **Storage-Location**
Default Value:	
Example:		`Storage-Location=/opt/gravwell/replication`  
Description:	Sets the storage location for data replicated from other Gravwell indexers.

### **Database-Path**
Default Value:	`<replication storage location base>/replication.db`
Example:		`Database-Path=/opt/gravwell/etc/replication.db`  
Description:	Optional value to store the replication database in an alternate location. By default the replication database will be stored at the base of the location specified in `Storage-Location` as a file named `replication.db`.

### **Max-Replicated-Data-GB**
Default Value:  
Example:		`Max-Replicated-Data-GB=100`  
Description:	Sets, in gigabytes, the maximum amount of replicated data to store. When this is exceeded, the indexer will begin walking the replicated data to clean up; it will first remove any shards which have been deleted on the original indexer, then cold shards, then by oldest date. Once the storage size is below the limit, deletion will stop.

### **Replication-Secret-Override**
Default Value:  
Example:		`Replication-Secret-Override=MyReplicationSecret`  
Description:	By default, Gravwell uses the `Control-Auth` token to authenticate for replication. Setting this parameter will instead define a custom replication authentication token.

### **Disable-TLS**
Default Value:	false  
Example:		`Disable-TLS=true`  
Description:	Setting this parameter to true will disable TLS for replication. The indexer will listen for unencrypted incoming connections, and will use unencrypted connections to communicate with peers.

### **Key-File**
Default Value: (value of `Key-File` in `[Global]` section)  
Example:		`Key-File=/opt/gravwell/etc/replication-key.pem`  
Description:	This parameter allows you to use a separate key for TLS connections, rather than the globally-defined one.

### **Certificate-File**
Default Value: (value of `Certificate-File` in `[Global]` section)  
Example:		`Certificate-File=/opt/gravwell/etc/replication-cert.pem`  
Description:	This parameter allows you to use a separate certificate for TLS connections, rather than the globally-defined one.

### **Insecure-Skip-TLS-Verify**
Default Value:	false  
Example:		`Insecure-Skip-TLS-Verify=false`  
Description:	Setting this parameter to true will disable validation of TLS certificates when connecting to replication peers.

### **Connect-Wait-Timeout**
Default Value:	30  
Example:		`Connect-Wait-Timeout=60`  
Description:	Configures the timeout, in seconds, to be used when connecting to replication peers.

### **Disable-Server**
Default Value:	false  
Example:		`Disable-Server=true`  
Description:	Disables the replication *server* functionality. If set, the indexer will push its own data out to replication peers, but will not allow any other indexers to push to it.

### **Disable-Compression**
Default Value:	false  
Example:		`Disable-Compression=true`  
Description:	Controls compression of replicated data. By default, replicated data is compressed on disk.

### **Enable-Transparent-Compression**
Default Value:	false  
Example:		`Enable-Transparent-Compression=true`  
Description:	If this parameter is set to true, Gravwell will attempt to use btrfs transparent compression on the replicated data. Setting `Disable-Compression=true` will disable this!

(delete-delay)=
### **Delete-Delay**
Default Value:  disabled
Example:        `Delete-Delay=7d`
Description:    Set the time between a replication peer deleting a hot/cold shard and replication deleting the copy. Default is to keep shards until storage constraints force a delete.
 
(storage-reserve)=
### **Storage-Reserve**
Default Value:  0
Example:        `Storage-Reserve=10`
Description:    Set the target free space, in percent, on the disk where replication storage is held. Shards will be deleted to reach this reserve percentage. Delayed deleted shards will be deleted first, followed by oldest to newest.

## Single Sign-On Configuration

The `[SSO]` configuration section controls single sign-on options for the Gravwell webserver. A sample section could be as simple as this:

```
[SSO]
	Gravwell-Server-URL=https://10.10.254.1:8080
	Provider-Metadata-URL=https://sso.gravwell.io/FederationMetadata/2007-06/FederationMetadata.xml
```

But it will more frequently require additional configuration:

```
[SSO]
	Gravwell-Server-URL=https://10.10.254.1:8080
	Provider-Metadata-URL=https://sso.gravwell.io/FederationMetadata/2007-06/FederationMetadata.xml
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Group-Mapping=Gravwell:gravwell-users
	Group-Mapping=TestGroup:testgroup
	Username-Attribute = "uid"
	Common-Name-Attribute = "cn"
	Given-Name-Attribute  = "givenName"
	Surname-Attribute = "sn"
	Email-Attribute = "mail"
```

Refer to the [SSO configuration documentation](sso) for more information.

### **Gravwell-Server-URL**
Default Value:  
Example:		`Gravwell-Server-URL=https://gravwell.example.org/`  
Description:	Specifies the URL to which users will be redirected once the SSO server has authenticated them. This should be the user-facing hostname or IP address of your Gravwell server. This parameter is required.

### **Provider-Metadata-URL**
Default Value:  
Example:		 `Provider-Metadata-URL=https://sso.example.org/FederationMetadata/2007-06/FederationMetadata.xml`  
Description:	Specifies the URL of the SSO server's XML metadata. The path shown above (`/FederationMetadata/2007-06/FederationMetadata.xml`) should work for AD FS servers, but may need to be adjusted for other SSO providers. This parameter is required.

### **Insecure-Skip-TLS-Verify**
Default Value:	false  
Example:		`Insecure-Skip-TLS-Verify=true`  
Description:	If set to true, this parameter instructs Gravwell to ignore invalid TLS certificates when communicating with the SSO server. Set this option with care!

### **Username-Attribute**
Default Value:	"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn"  
Example: 		`Username-Attribute = "uid"`  
Description:	Defines the SAML attribute which will contain the username. On a Shibboleth server this should be set to "uid" instead.

### **Common-Name-Attribute**
Default Value: "http://schemas.xmlsoap.org/claims/CommonName"  
Example:		`Common-Name-Attribute="cn"`  
Description:	Defines the SAML attribute which will contain the user's "common name". On a Shibboleth server this should be set to "cn" instead.

### **Given-Name-Attribute**
Default Value:	"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname"  
Example:		`Given-Name-Attribute="givenName"`  
Description:	Defines the SAML attribute which will contain the user's given name. On a Shibboleth server this should be set to "givenName" instead.

### **Surname-Attribute**
Default Value:	"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname"  
Example:		`Surname-Attribute=sn`  
Description:	Defines the SAML attribute which will contain the user's surname. On a Shibboleth server this should be set to "sn" instead.

### **Email-Attribute**
Default Value:	"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"  
Example:		`Email-Attribute="mail"`  
Description:	Defines the SAML attribute which will contain the user's email address. On a Shibboleth server this should be set to "mail" instead.

### **Groups-Attribute**
Default Value:	"http://schemas.microsoft.com/ws/2008/06/identity/claims/groups"  
Example:		`Groups-Attribute="groups"`  
Description:	Defines the SAML attribute which contains the list of groups to which the user belongs. You will typically have to explicitly configure the SSO provider to send the group list.

### **Group-Mapping**
Default Value:	
Example:		`Group-Mapping=Gravwell:gravwell-users`  
Description:	Defines one of the groups which may be automatically created if listed in the user's group memberships. This may be specified multiple times to allow multiple groups. The argument should consist of two names separated by a colon; the first is the SSO server-side name for the group (typically a name for AD FS, a UUID for Azure, etc.) and the second is the name Gravwell should use. Thus, if we define `Group-Mapping=Gravwell Users:gravwell-users`, if we receive a login token for a user who is a member of the group "Gravwell Users", we will create a local group named "gravwell-users" and add the user to it.

### **Auto-Group-Mapping**
Default Value:	false  
Example:		`Auto-Group-Mapping=true`  
Description:	If set to true, Gravwell will accept every group in the login token. The Gravwell group will have the same name as the SSO server-side group, unless a `Group-Mapping` line gives a different name. See [SSO Groups](sso_groups) for the rules.

### **Allowed-Group-Pattern**
Default Value:	  
Example:		`Allowed-Group-Pattern=gravwell*`  
Description:	Specifies a glob pattern. If set, `Auto-Group-Mapping` will accept only the groups whose names match. This may be specified multiple times. If this parameter is set, `Auto-Group-Mapping=true` must also be set, or the webserver will not start.

## Cloud Archive Configuration

Gravwell can be configured to archive data shards to a remote Cloud Archive server before deleting them, via the `Archive-Deleted-Shards` parameter on individual wells. The `[Cloud-Archive]` configuration section defines information about the Cloud Archive server to enable this.

```
[Cloud-Archive]
	Archive-Server=10.0.0.2:443
	Archive-Shared-Secret=MyArchiveSecret
```

Cloud archive configurations only apply to indexers.

### **Archive-Server**
Default Value:  
Example:		`Archive-Server=cloudarchive.example.org:443`  
Description:	This parameter specifies an IP/hostname and optionally a port for the Cloud Archive server. If no port is specified, default (443) is used.

### **Archive-Shared-Secret**
Default Value:  
Example:		`Archive-Shared-Secret=MyArchiveSecret`  
Description:	Sets the shared secret to use when authenticating to the Cloud Archive server. The indexer will use the license's customer ID number as the other half of the authentication process.

### **Insecure-Skip-TLS-Verify**
Default Value:	false  
Example:		`Insecure-Skip-TLS-Verify=true`  
Description:	If set to true, the indexer will not verify the Cloud Archive server's TLS certificate when connecting.
