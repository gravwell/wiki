---
myst:
  substitutions:
    package: "gravwell-sqs"
    standalone: "gravwell_sqs_ingest"
    dockername: ""
---
# Amazon SQS Ingester

The Amazon SQS Ingester (sqsIngester) is a simple ingester that can subscribe to both standard and FIFO SQS queues for ingest. Amazon SQS is a high volume message queue service that supports message delivery guarantees, "soft" ordering of messages, and "at-least-once" delivery of messages. 

For Gravwell, "at-least-once" delivery is an important caveat - The SQS ingester may receive duplicate messages with identical timestamps (depending on your configuration). It's also possible that the SQS ingester doesn't see some messages, depending on how your SQS workflow is deployed with other connected services. See [Amazon SQS](https://aws.amazon.com/sqs/) for more information.

## Installation

```{include} installation_instructions_template 
```

## Basic Configuration

The SQS ingester uses the unified global configuration block described in the [ingester section](ingesters_global_configuration_parameters).  Like most other Gravwell ingesters, SQS supports multiple upstream indexers, TLS, cleartext, and named pipe connections, a local cache, and local logging.

The configuration file is at `/opt/gravwell/etc/sqs.conf`. The ingester will also read configuration snippets from its [configuration overlay directory](configuration_overlays) (`/opt/gravwell/etc/sqs.conf.d`).

## Queue Examples

```
[Queue "default"]
	Region="us-east-2"
	Queue-URL="https://us-east-2.amazon..."
	Tag-Name="sqs"
	AKID="AKID..."
	Secret="..."
	Assume-Local-Timezone=false #Default for assume localtime is false
	Source-Override="DEAD::BEEF" #override the source for just this Queue 
	Credentials-Type="static"

[Queue "default"]
	Region="us-west-1"
	Queue-URL="https://us-west-1.amazon..."
	Tag-Name="sqs"
	AKID="AKID..."
	Secret="..."
```

## Installation
If you're using the Gravwell Debian repository, installation is just a single apt command:

```
apt-get install gravwell-sqs
```

Otherwise, download the installer from the [Downloads page](/quickstart/downloads). To install the Netflow ingester, simply run the installer as root (the actual file name will typically include a version number):

```console
root@gravserver ~ # bash gravwell_sqs.sh
```

If there is no Gravwell indexer on the local machine, the installer will prompt for an Ingest-Secret value and an IP address for an indexer (or a Federator). Otherwise, it will pull the appropriate values from the existing Gravwell configuration. In any case, review the configuration file in `/opt/gravwell/etc/sqs.conf` after installation. A typical configuration will look like: 

```
[Global]
Ingest-Secret = IngestSecrets
Connection-Timeout = 0
Insecure-Skip-TLS-Verify=false
Pipe-Backend-Target=/opt/gravwell/comms/pipe 
Log-Level=INFO
Log-File=/opt/gravwell/log/sqs.log

# A Queue pulls from a specific SQS queue with a given AKID and Secret. See
# https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys
# for information about obtaining an AKID/Secret for your user.
[Queue "default"]
	Region="us-east-2"
	Queue-URL="https://us-east-2.amazon..."
	Tag-Name="sqs"
	AKID="AKID..."
	Secret="..."
```

Note that this configuration sends entries to a local indexer via `/opt/gravwell/comms/pipe`. Entries are tagged 'sqs'.

You can configure any number of `Queue` entries, one for each SQS queue, and provide unique authentication, tag names, etc., for each one.

(sqs_credentials_type)=
## Credentials-Type Authentication Options

Each `Queue` supports multiple authentication methods, set with the `Credentials-Type` field. By default, the `static` method is used, which requires that you set the `AKID` and `Secret` fields for the queue.

| Credential Type | Description |
|-----------------|-------------|
| static          | Default credential type. Uses the `AKID` and `Secret` fields set in the queue. |
| environment     | Uses the default credential chain of the AWS SDK: environment variables, shared config files and profiles, and the EC2 instance profile. See [Environment Credentials](#environment-credentials) below. |
| ec2role         | Uses the IAM role of the EC2 instance profile. See [EC2 Role Credentials](#ec2-role-credentials) below. |

The values are case-sensitive. An unknown value fails config validation with `invalid Credentials-Type "<value>"`.

```{include} aws_credentials_template
```

### Required Permissions

Whichever credential type you use, the identity needs the following permissions:

| Resource             | Permissions |
|----------------------|-------------|
| `Queue`              | `sqs:ReceiveMessage` and `sqs:DeleteMessage` on the queue |
| Customer managed key | `kms:Decrypt` on the KMS key that encrypts the queue |

### Queues in Another Account

If the queue is in another account of the same owner, both halves of the grant are required: the ingester's identity needs the permissions above, and the queue policy and the key policy of a customer managed key must grant them to the identity as well. A queue encrypted with an AWS managed key cannot be granted to another account. For that case, and for an account owned by a third party, assume a role in the queue's account as described in [Assuming a Role with a Profile](#assuming-a-role-with-a-profile).
