---
myst:
  substitutions:
    package: "gravwell-kinesis"
    standalone: "gravwell_kinesis_ingest"
    dockername: ""
---
# Kinesis Ingester

Gravwell provides an ingester capable of fetching entries from Amazon's [Kinesis Data Streams](https://aws.amazon.com/kinesis/data-streams/) service. The ingester can process multiple Kinesis streams at a time, with each stream composed of many individual shards. The process of setting up a Kinesis stream is outside the scope of this document, but in order to configure the Kinesis ingester for an existing stream you will need:

* AWS credentials
  - An access key (ID & secret key)
	- An IAM role attached to the EC2 instance that runs the ingester (see [Credentials-Type Authentication Options](kinesis_credentials_type))
* The region in which your stream resides
* The name of the stream itself

Once the stream is configured, each record in the Kinesis stream will be stored as a single entry in Gravwell.

## Installation

```{include} installation_instructions_template 
```

## Basic Configuration

The Kinesis ingester uses the unified global configuration block described in the [ingester section](ingesters_global_configuration_parameters).  Like most other Gravwell ingesters, the Kinesis ingester supports multiple upstream indexers, TLS, cleartext, and named pipe connections, a local cache, and local logging.

The configuration file is at `/opt/gravwell/etc/kinesis_ingest.conf`. The ingester will also read configuration snippets from its [configuration overlay directory](configuration_overlays) (`/opt/gravwell/etc/kinesis_ingest.conf.d`).

## KinesisStream Examples

```
[KinesisStream "stream1"]
	Region="us-west-1"
	Tag-Name=kinesis
	Stream-Name=MyKinesisStreamName	# should be the stream name as created in AWS
	Iterator-Type=TRIM_HORIZON
	Parse-Time=false
	Assume-Local-Timezone=true

[KinesisStream "stream2"]
	Region="us-west-1"
	Tag-Name=kinesis
	Stream-Name=MyKinesisStreamName	# should be the stream name as created in AWS
	Iterator-Type=TRIM_HORIZON
	Metrics-Interval=60
	JSON-Metrics=true
```

## Installation and configuration

First, download the installer from the [Downloads page](/quickstart/downloads), then install the ingester:

```console
root@gravserver ~# bash gravwell_kinesis_ingest_installer.sh
```

If the Gravwell services are present on the same machine, the installation script should automatically extract and configure the `Ingest-Auth` parameter and set it appropriately. You will now need to open the `/opt/gravwell/etc/kinesis_ingest.conf` configuration file and set it up for your Kinesis stream. Once you have modified the configuration as described below, start the service with the command `systemctl start gravwell_kinesis_ingest.service`

The example below shows a sample configuration which connects to an indexer on the local machine (note the `Pipe-Backend-Target` setting) and feeds it from a single Kinesis stream named "MyKinesisStreamName" in the us-west-1 region.

```
[Global]
Ingest-Secret = IngestSecrets
Connection-Timeout = 0
Insecure-Skip-TLS-Verify = false
Pipe-Backend-Target=/opt/gravwell/comms/pipe #a named pipe connection, this should be used when ingester is on the same machine as a backend
Log-Level=ERROR #options are OFF INFO WARN ERROR
State-Store-Location=/opt/gravwell/etc/kinesis_ingest.state

# Credentials type: static (default), environment, or ec2role
#   On an EC2 instance with an IAM role, set ec2role and remove the keys below
Credentials-Type=static
# This is the access key *ID* to access the AWS account
AWS-Access-Key-ID=REPLACEMEWITHYOURKEYID
# This is the secret key which is only displayed once, when the key is created
AWS-Secret-Access-Key=REPLACEMEWITHYOURKEY

[KinesisStream "stream1"]
	Region="us-west-1"
	Tag-Name=kinesis
	Stream-Name=MyKinesisStreamName	# should be the stream name as AWS knows it
	Iterator-Type=TRIM_HORIZON
	Parse-Time=false
	Assume-Local-Timezone=true
```

Note the `State-Store-Location` option. This sets the location of a state file which will track the ingester's position in the streams, to prevent re-ingesting entries which have already been seen.

You will need to set at least the following fields before starting the ingester:

* `AWS-Access-Key-ID` - this is the ID of the AWS access key you wish to use (`static` credentials only)
* `AWS-Secret-Access-Key` - this is the secret access key itself (`static` credentials only)
* `Region` - the region in which the kinesis stream resides
* `Stream-Name` - the name of the kinesis stream

With `Credentials-Type=environment` or `Credentials-Type=ec2role`, leave out the access keys. See [Credentials-Type Authentication Options](kinesis_credentials_type).

You can configure multiple `KinesisStream` sections to support multiple different Kinesis streams.

You can test the config by running `/opt/gravwell/bin/gravwell_kinesis_ingester -v` by hand; if it does not print out errors, the configuration is probably acceptable.

Most of the fields are self-explanatory, but the `Iterator-Type` setting deserves a note. This setting selects where the ingester starts reading data **if it does not have a state file entry** for the stream/shard. The default is "LATEST", which means the ingester will ignore all existing records and only read records created after the ingester starts. By setting it to TRIM_HORIZON, the ingester will start reading records from the oldest available. In most situations we recommend setting it to TRIM_HORIZON so you can fetch older data; on further runs of the ingester, the state file will maintain the sequence number and prevent duplicate ingestion. `LATEST` and `TRIM_HORIZON` are the only supported values; case does not matter.

The ingester checks each `KinesisStream` section when it starts, and when it runs with `-validate`. It refuses to start if a section has any of the following:

* An empty `Stream-Name`.
* An invalid `Tag-Name`. An empty `Tag-Name` uses the default tag.
* An `Iterator-Type` other than `LATEST` or `TRIM_HORIZON`.
* A `Timezone-Override` that is not a known timezone name, such as `America/New_York`.

The Kinesis ingester does not provide the `Ignore-Timestamps` option found in many other ingesters. Kinesis messages include an arrival timestamp; by default, the ingester will use that as the Gravwell timestamp. If `Parse-Time=true` is specified in the data consumer definition, the ingester will instead attempt to extract a timestamp from the message body.

### Custom Kinesis endpoints

By default, the Kinesis ingester will use the default AWS endpoint when establishing Kinesis streams. If you need to override this for any reason, such as configuring for internal DNS, you can set the `Endpoint` configuration option. For example, to connect to `example.com` instead of the default AWS endpoint:

```
[KinesisStream "custom"]
	Endpoint="example.com" 
	Region="us-west-1"
	Tag-Name=kinesis
	Stream-Name=MyKinesisStreamName	
	Iterator-Type=TRIM_HORIZON
```

(kinesis_credentials_type)=
## Credentials-Type Authentication Options

The Kinesis ingester supports multiple authentication methods, set with the `Credentials-Type` field in the `[Global]` section. One set of credentials serves every `KinesisStream`. By default, the `static` method is used, which requires that you set the `AWS-Access-Key-ID` and `AWS-Secret-Access-Key` fields.

| Credential Type | Description |
|-----------------|-------------|
| static          | Default credential type. Uses the `AWS-Access-Key-ID` and `AWS-Secret-Access-Key` fields set in `[Global]`. |
| environment     | Uses the default credential chain of the AWS SDK: environment variables, shared config files and profiles, and the EC2 instance profile. See Environment Credentials below. |
| ec2role         | Uses the IAM role of the EC2 instance profile. See EC2 Role Credentials below. |

The values are case-sensitive. The ingester checks the credential settings when it loads its configuration, so both `-validate` and startup report an unknown value (`invalid Credentials-Type "<value>"`) or, with `static`, a missing key (`missing ID` or `missing secret`). The error begins `Global credentials invalid (Credentials-Type, AWS-Access-Key-ID, AWS-Secret-Access-Key)`, followed by the reason. At startup, the ingester then exits.

```{note}
Before Gravwell 5.10.4, `-validate` did not check the credential settings. A bad `Credentials-Type` or a missing key was reported only at startup, when the ingester logged `obtaining credentials` and exited.
```

```{include} aws_credentials_template
```

### Required Permissions

Whichever credential type you use, the identity needs the following permissions:

| Resource             | Permissions |
|----------------------|-------------|
| `KinesisStream`      | `kinesis:DescribeStream`, `kinesis:GetShardIterator` and `kinesis:GetRecords` on the stream |
| Customer managed key | `kms:Decrypt` on the KMS key that encrypts the stream |

### Streams in Another Account

The ingester names a stream by `Stream-Name`, which AWS resolves in the account of the credentials. To read a stream in another account, assume a role in that account as described in Assuming a Role with a Profile above.
