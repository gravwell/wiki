---
myst:
  substitutions:
    package: "gravwell-netflow-capture"
    standalone: "gravwell_netflow_capture"
    dockername: "netflow_capture"
---
# Netflow Ingester

The Netflow ingester acts as a Netflow collector (see [the Wikipedia article](https://en.wikipedia.org/wiki/NetFlow) for a full description of Netflow roles), gathering records created by Netflow exporters and capturing them as Gravwell entries for later analysis. These entries can then be analyzed using the [netflow](/search/netflow/netflow) search module.

## Installation

```{include} installation_instructions_template 
```

## Basic Configuration

The Netflow ingester uses the unified global configuration block described in the [ingester section](ingesters_global_configuration_parameters).  Like most other Gravwell ingesters, the Netflow ingester supports multiple upstream indexers, TLS, cleartext, and named pipe connections, a local cache, and local logging.

The configuration file is at `/opt/gravwell/etc/netflow_capture.conf`. The ingester will also read configuration snippets from its [configuration overlay directory](configuration_overlays) (`/opt/gravwell/etc/netflow_capture.conf.d`).

## Collector Examples

```
[Collector "netflow v5"]
	Bind-String="0.0.0.0:2055" #we are binding to all interfaces
	Tag-Name=netflow
	Assume-Local-Timezone=true
	Session-Dump-Enabled=true

[Collector "ipfix"]
	Tag-Name=ipfix
	Bind-String="0.0.0.0:4739"
	Flow-Type=ipfix
```

```{note}
By default the Netflow ingester will listen for both Netflowv5 on UDP port 2055 and NetflowV9/IPFix on UDP port 4739.  It is highly reccomended that one of the listeners is disabled.
```

```{note}
The default NetflowV9 and/or IPFix port of 4739 is somewhat disagreed upon by major networking manufacturers; some equipment expects to send NetflowV9 traffic to UDP port 6343.  Adjust the configuration file accordingly.
```

(netflow_timestamps)=
## Timestamps

Each entry is stamped with the export time in the flow packet header, which comes from the exporter's clock. Starting in Gravwell 5.10.4, the ingester only uses that time if it is no more than **8 hours old** and no more than **1 hour ahead** when the packet arrives. Anything else is replaced with the arrival time, so flows from an exporter with a wrong clock still land near the time they were collected. A Netflow v5 header whose nanoseconds field is one second or more is also replaced. This is one of the [default timestamp windows](default_timestamp_windows).

The entry keeps the original packet, so the exporter's header time can still be read with the `Sec` and `Timestamp` fields of the [netflow](/search/netflow/netflow) module, or the `Sec` field of the [ipfix](/search/ipfix/ipfix) module.

The following collector parameters control timestamps:

| Parameter                 | Type    | Default | Description |
|---------------------------|---------|---------|-------------|
| Ignore-Timestamps         | boolean | false   | Stamp every entry with the arrival time, whatever the header says. |
| Disable-Timestamp-Control | boolean | false   | Keep the header time however old or far ahead it is. `Ignore-Timestamps=true` takes precedence. |

### Changing or Turning Off the Window

To change the window for every collector, set `Timestamp-Max-Past-Delta` or `Timestamp-Max-Future-Delta` in the `[Global]` section. A delta you set replaces the default for that side, and a delta you leave out keeps its default. Setting a delta to `0` turns that limit off. For example, to accept header times up to 3 days old and up to 10 minutes ahead:

```
[Global]
	Timestamp-Max-Past-Delta=72h
	Timestamp-Max-Future-Delta=10m
```

To keep the header time for one collector, no matter how old or far ahead it is, set `Disable-Timestamp-Control=true` on that collector:

```
[Collector "ipfix"]
	Tag-Name=ipfix
	Bind-String="0.0.0.0:4739"
	Flow-Type=ipfix
	Disable-Timestamp-Control=true
```

Restart the ingester to apply either change.

## Installation

If you're using the Gravwell Debian repository, installation is just a single apt command:

```
apt-get install gravwell-netflow-capture
```

Otherwise, download the installer from the [Downloads page](/quickstart/downloads). To install the Netflow ingester, simply run the installer as root (the actual file name will typically include a version number):

```console
root@gravserver ~ # bash gravwell_netflow_capture_installer.sh
```

If there is no Gravwell indexer on the local machine, the installer will prompt for an Ingest-Secret value and an IP address for an indexer (or a Federator). Otherwise, it will pull the appropriate values from the existing Gravwell configuration. In any case, review the configuration file in `/opt/gravwell/etc/netflow_capture.conf` after installation. A straightforward example which listens on UDP port 2055 might look like this:

```
[Global]
Ingest-Secret = IngestSecrets
Connection-Timeout = 0
Insecure-Skip-TLS-Verify=false
Pipe-Backend-Target=/opt/gravwell/comms/pipe #a named pipe connection, this should be used when ingester is on the same machine as a backend
Log-Level=INFO

[Collector "netflow v5"]
	Bind-String="0.0.0.0:2055" #we are binding to all interfaces
	Tag-Name=netflow
```

Note that this configuration sends entries to a local indexer via `/opt/gravwell/comms/pipe`. Entries are tagged 'netflow'.

You can configure any number of `Collector` entries listening on different ports with different tags; this can help organize the data more clearly.
