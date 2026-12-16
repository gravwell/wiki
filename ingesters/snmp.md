---
myst:
  substitutions:
    package: "gravwell-snmp"
    standalone: "gravwell_snmp_ingest"
    dockername: ""
---
# SNMP Trap Ingester

The SNMP ingester can receive SNMP traps for SNMP versions 2c and 3. The trap messages are ingested in a JSON structure for ease of use.

## Installation

```{include} installation_instructions_template 
```

## Basic Configuration

The SNMP ingester uses the unified global configuration block described in the [ingester section](ingesters_global_configuration_parameters).  Like most other Gravwell ingesters SNMP supports multiple upstream indexers, TLS, cleartext, and named pipe connections, a local cache, and local logging.

The configuration file is at `/opt/gravwell/etc/snmp.conf`. The ingester will also read configuration snippets from its [configuration overlay directory](configuration_overlays) (`/opt/gravwell/etc/snmp.conf.d`).

To receive SNMP traps, you must define at least one `Listener` block in the configuration as well, which tells the ingester which port to listen on, which SNMP version it should expect, etc. Below is an example configuration with two Listeners:

```
[Global]
Ingest-Secret = IngestSecrets
Connection-Timeout = 0
Insecure-Skip-TLS-Verify=false
Pipe-Backend-Target=/opt/gravwell/comms/pipe #a named pipe connection, this should be used when ingester is on the same machine as a backend
Log-Level=INFO
Log-File=/opt/gravwell/log/snmp.log

[Listener "default"]
	Tag-Name=snmp
	Bind-String="0.0.0.0:162"
	Version=2c
	Community="public"

[Listener "v3"]
	Tag-Name=snmp3
	Bind-String="0.0.0.0:163"
	Version=3
	Username=myuser
	Auth-Passphrase=myauthpw
	Auth-Protocol=SHA256
	Privacy-Passphrase=myprivpw
	Privacy-Protocol=AES
```

The Listener named "default" listens for SNMP version 2c traps on UDP port 162, ingesting them into the tag `snmp`. The Listener named "v3" listens on UDP port 163 for SNMP version 3 traps. It requires incoming messages to be authenticated with the passphrase "myauthpw" and the SHA-256 auth protocol, and encrypted using the shared key "myprivpw" and AES-128.

## Listener Configs

Listeners support the following configuration parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| Bind-String | string | (Required) An IP:port pair on which to listen for SNMP traps, e.g. 0.0.0.0:162. UDP is assumed. |
| Version | string | (Required) SNMP version, either "2c" or "3". |
| Username | string | Username for v3 authentication. |
| Auth-Passphrase | string | Passphrase for v3 authentication. |
| Auth-Protocol | string | Protocol for v3 authentication: "MD5", "SHA", "SHA224", "SHA256", "SHA384" or "SHA512". See [Protocols](snmp-protocols). |
| Privacy-Passphrase | string | Passphrase for v3 encryption. |
| Privacy-Protocol | string | Protocol for v3 encryption: "DES", "AES", "AES192", "AES256", "AES192C" or "AES256C". Needs an Auth-Protocol. See [Protocols](snmp-protocols). |
| Tag-Name  | string | The tag into which traps will be ingested. |
| Community | string | The SNMP community for the listener. If not set, any incoming community value is acceptable. |
| Source-Override | ip | Optional override for the SRC field, otherwise trap sender is used. |
| Preprocessor | string | Name of a preprocessor to apply to ingested data. Many Preprocessor parameters can be applied. |

### Bind-String

The Bind-String parameter controls which interface and port the listener will bind to.  All listeners are currently UDP only.  IPv4 and IPv6 are supported.

```
#bind to all interfaces on UDP port 7777
Bind-String=0.0.0.0:7777

#bind to IPv6 globally routable address on UDP port 901
Bind-String=[2600:1f18:63ef:e802:355f:aede:dbba:2c03]:901
```

### Version

The Version parameter specifies which SNMP protocol version this Listener should speak.

* If set to "2c", consider setting the `Community` parameter as well.
* If set to "3", evaluate if you need to also set the auth & encryption parameters as well (see later sections)

### Community

SNMP v2c provides a very basic security method: agents (clients) wishing to send a trap message must know the correct "community" string that the manager (server/ingester) is expecting. Incoming trap messages whose community string does not match the value in the Community parameter will be dropped (and logged).

Note that if you do not set Community on a version 2c Listener, it will accept traps with *any* Community string.

### Authentication and Privacy

SNMP v3 provides more advanced options for authentication and privacy compared to version 2. Messages may be authenticated with a password, and the contents of the messages may be encrypted for privacy. These two functions can be enabled separately; you can set up an SNMP v3 listener with no auth or privacy at all, with only authentication, or with both authentication and privacy.

To enable authentication, set `Username`, `Auth-Passphrase`, and `Auth-Protocol` (see [Protocols](snmp-protocols)):

```
[Listener "v3-auth"]
	Tag-Name=snmp3
	Bind-String="0.0.0.0:9163"
	Version=3
	Username=myuser
	Auth-Passphrase=authpw
	Auth-Protocol=SHA256
```

To enable encryption of the trap itself, add the `Privacy-Passphrase` and `Privacy-Protocol` parameters. SNMP v3 has no privacy without authentication, so keep the authentication parameters too:

```
[Listener "v3-authpriv"]
	Tag-Name=snmp3
	Bind-String="0.0.0.0:9163"
	Version=3
	Username="myuser"
	Auth-Passphrase="authpw"
	Auth-Protocol=SHA256
	Privacy-Passphrase="privpw"
	Privacy-Protocol=AES
```

Incoming messages whose authentication and privacy settings do not match those of the listener will be dropped. The ingester will log when it drops a message for this reason.

The ingester won't start if a protocol name is unknown, or if `Auth-Protocol` or `Privacy-Protocol` is set without its passphrase on a version 3 listener. If a listener sets `Privacy-Protocol` without `Auth-Protocol`, the ingester logs a warning at startup, and the listener accepts traps with no authentication or encryption.

(snmp-protocols)=
#### Protocols

| Auth-Protocol | Notes |
|---------------|-------|
| MD5 | |
| SHA | SHA-1. `SHA1` also works. |
| SHA224, SHA256, SHA384, SHA512 | SHA-2. |

| Privacy-Protocol | Notes |
|------------------|-------|
| DES | 56-bit DES. Use AES if the sending agent supports it. |
| AES | AES-128, as in RFC 3826. `AES128` also works. |
| AES192, AES256 | The Blumenthal draft. These are net-snmp's AES-192 and AES-256, which only builds configured with `--enable-blumenthal-aes` have. |
| AES192C, AES256C | The Reeder draft. These are net-snmp's AES-192-C and AES-256-C, and Cisco's AES-192 and AES-256. |

Protocol names aren't case-sensitive, and dashes and underscores are ignored, so `aes-256-c` and `AES256C` are the same.

AES-192 and AES-256 were never standardized, and their two flavors don't work with each other. Use the flavor that the sending agent uses. A wrong flavor isn't a configuration error: the traps fail to decrypt, and the listener ingests nothing. Set `Log-Level=DEBUG` to see the decryption errors in the ingester's log.
