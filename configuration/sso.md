# Gravwell Single Sign-On

Gravwell's GUI supports single sign-on using SAML. In theory, any SAML-compliant Identity Provider can be used to log in. This page describes Gravwell's SSO configuration options, then shows an example of how Gravwell can be configured to authenticate with a Windows AD FS server and other SSO providers.

```{note}
Although regular users log in via SSO, the default 'admin' user does not. Be sure you change the admin user's password when you set up a new system, even if you configure SSO immediately. Be aware also that the Gravwell admin user can still create new non-SSO user accounts from within the GUI if needed.
```

## Gravwell SSO Configuration Parameters

To enable SSO on a Gravwell instance, we must insert an SSO section into the webserver's `gravwell.conf` file. Here is a minimal configuration which will work with a Windows AD FS server:

```
[SSO]
	Gravwell-Server-URL=https://gravwell.example.org
	Provider-Metadata-URL=https://sso.example.org/FederationMetadata/2007-06/FederationMetadata.xml
```

These are the basic SSO configuration parameters:

* `Gravwell-Server-URL` (required): specifies the URL to which users will be redirected once the SSO server has authenticated them. This should be the user-facing hostname or IP address of your Gravwell server.
* `Provider-Metadata-URL` (required): specifies the URL of the SSO server's XML metadata. The path shown above (`/FederationMetadata/2007-06/FederationMetadata.xml`) should work for AD FS servers, but may need to be adjusted for other SSO providers.
* `Insecure-Skip-TLS-Verify` [default: false]: if set to true, this parameter instructs Gravwell to ignore invalid TLS certificates when communicating with the SSO server. Set this option with care!
* `Enable-Verbose-Logging` [default: false]: if set to true, Gravwell will emit additional information about SSO authentication every time a user logs in. This may be helpful if you are having trouble with your SSO configuration; see [the section on querying SSO logs](sso_logs) for more tips.
* `Enable-Very-Large-Sessions` [default: true]: if set to false, Gravwell will store SSO session information directly in a session cookie, so that no persistent session information is retained. This can be useful if your IdP sends very small sessions, or if memory is extremely constrained on a datastore host or webserver. Note that cookie-based sessions are limited in size; if your IdP sends large sessions (for example, if a user is a member of dozens of groups) logins may enter a redirect loop before finally giving up. Generally this should not be disabled in any production environment.

The following are more advanced parameters which may need to be adjusted based on your SSO provider. The defaults are suitable for Microsoft AD FS servers.

* `Username-Attribute` [default: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn"]: defines the SAML attribute which will contain the username. On a Shibboleth server this should be set to "uid" instead.
* `Common-Name-Attribute` [default: "http://schemas.xmlsoap.org/claims/CommonName"]: defines the SAML attribute which will contain the user's "common name". On a Shibboleth server this should be set to "cn" instead.
* `Given-Name-Attribute` [default: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname"]: defines the SAML attribute which will contain the user's given name. On a Shibboleth server this should be set to "givenName" instead.
* `Surname-Attribute` [default: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname"]: defines the SAML attribute which will contain the user's surname.
* `Email-Attribute` [default: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"]: defines the SAML attribute which will contain the user's email address. On a Shibboleth server this should be set to "mail" instead.

Gravwell can be configured to receive a list of group memberships with the user's login response, auto-generate any required groups, and add the user to those groups. To enable this, you must set `Groups-Attribute`, and define at least one `Group-Mapping` or set `Auto-Group-Mapping=true`. See [SSO Groups](sso_groups) for how these parameters operate together.

* `Groups-Attribute` [default: "http://schemas.microsoft.com/ws/2008/06/identity/claims/groups"]: defines the SAML attribute which contains the list of groups to which the user belongs. You will typically have to explicitly configure the SSO provider to send the group list.
* `Group-Mapping`: Defines one of the groups which may be automatically created if listed in the user's group memberships. This may be specified multiple times to allow multiple groups. The argument should consist of two names separated by a colon; the first is the SSO server-side name for the group (typically a name for AD FS, a UUID for Azure, etc.) and the second is the name Gravwell should use. Thus, if we define `Group-Mapping=Gravwell Users:gravwell-users`, if we receive a login token for a user who is a member of the group "Gravwell Users", we will create a local group named "gravwell-users" and add the user to it. Multiple `Group-Mapping` lines may point to the same Gravwell group.
* `Auto-Group-Mapping` [default: false]: if set to true, Gravwell will accept every group in the login token. The Gravwell group will have the same name as the SSO server-side group, unless a `Group-Mapping` line gives a different name.
* `Allowed-Group-Pattern`: specifies a glob pattern, for example `gravwell*`. If set, `Auto-Group-Mapping` will accept only the groups whose names match. This may be specified multiple times. If this parameter is set, `Auto-Group-Mapping=true` must also be set, or the webserver will not start.

Gravwell can also enable/disable the administrator flag on user accounts based on additional attributes in the SAML message:

* `Admin-Attribute`: Defines a SAML attribute that contains a true/false value to determine if a user should be an administrator or not. If this attribute exists on the SAML assertion, the user's admin flag will be set correspondingly. Thus, if we specify `Admin-Attribute=isAdmin` and receive a SAML message with an "isAdmin" attribute containing the string "true", the user will be made an admin. The following values are considered "true" for the purposes of this attribute: "true", "TRUE", "t", "T", "1". Anything else is false.

```{note}
If `Admin-Attribute` is not configured, Gravwell will not modify the user's admin flag during SSO login, meaning accounts may be manually set as admins. If `Admin-Attribute` is configured but the SSO IdP does not send the desired attribute, Gravwell will not modify the user's admin flag.
```

```{note}
SSO requires TLS certificates to be installed on webservers so that SAML requests can be signed and validated. In HA webserver configurations it is important that the same certificates are installed on all webservers in case SAML identity provider responses are sent to a webserver that did not originate the request. Certificates used for SSO may be self-signed. See [Configuring TLS Certificates](/configuration/certificates) for more information.
```

(sso_groups)=
## SSO Groups

At each SSO login, Gravwell reads the list of groups in the `Groups-Attribute` attribute. Gravwell accepts a group if a `Group-Mapping` line names it, or if `Auto-Group-Mapping` accepts it. Gravwell creates each accepted group that does not exist, and adds the user to it. Gravwell ignores all other groups in the list.

### Accept Groups Automatically

With `Group-Mapping`, each new group on the SSO server needs a new line in `gravwell.conf` and a webserver restart. With `Auto-Group-Mapping`, Gravwell accepts new groups with no configuration change.

To accept all groups in the token:

```
[SSO]
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Auto-Group-Mapping=true
```

A user in the SSO groups "gravwell-users" and "soc" gets the Gravwell groups "gravwell-users" and "soc".

To accept only some groups, add one or more `Allowed-Group-Pattern` lines:

```
[SSO]
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Auto-Group-Mapping=true
	Allowed-Group-Pattern=gravwell*
```

A user in the SSO groups "gravwell-users", "gravwell-admins", and "hr" gets the Gravwell groups "gravwell-users" and "gravwell-admins".

To accept some groups and give one group a different name, add a `Group-Mapping` line:

```
[SSO]
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Auto-Group-Mapping=true
	Allowed-Group-Pattern=gravwell*
	Group-Mapping=Gravwell Users:users
```

A user in the SSO groups "Gravwell Users" and "gravwell-admins" gets the Gravwell groups "users" and "gravwell-admins". "Gravwell Users" does not match `gravwell*`, but the `Group-Mapping` line accepts it.

These rules apply:

* A `Group-Mapping` line comes first. It always accepts its group, even if the group name does not match a pattern.
* Patterns match the name that the SSO server sends, not the Gravwell name. Matches are case-sensitive.
* In a pattern, `*` also matches `/`. Thus `/gravwell/*` matches the Keycloak group path "/gravwell/team/admins".
* Gravwell uses the group names exactly as the SSO server sends them, with spaces and other characters. If the SSO server sends a group with an empty name, Gravwell skips it and logs a message.
* `Auto-Group-Mapping` does not add users to a group that an admin made in Gravwell, unless a `Group-Mapping` line points to that group. Gravwell skips the group and logs a message.

### Groups That SSO Login Manages

At each login, Gravwell removes the user from each group that SSO login manages and that the token does not list. SSO login manages these groups:

* Each group that a `Group-Mapping` line points to.
* Each group that `Auto-Group-Mapping` created or started to manage, while `Auto-Group-Mapping` still accepts the group name.

Gravwell does not change the other groups of the user. For example, if an admin adds an SSO user to a group in Gravwell, and SSO login does not manage that group, the user stays in it.

```{attention}
If the token does not contain the `Groups-Attribute` attribute, Gravwell removes the user from all groups that SSO login manages. Azure sends no group list for users with too many groups. See [Group Limit](azure_group_limit) on the Azure page.
```

### Configuration Changes

All changes to the `[SSO]` section need a webserver restart.

* If you delete a `Group-Mapping` line, SSO login no longer manages that group, and its users stay in it. The exception is a group that `Auto-Group-Mapping` created or started to manage, and still accepts.
* If you turn off `Auto-Group-Mapping`, or change a pattern so that it does not match a group, SSO login no longer manages that group. Its users stay in it. If you turn on `Auto-Group-Mapping` again, SSO login manages the group again.
* If you delete a group that `Auto-Group-Mapping` created, the next login creates it again. The old shares do not come back. To stop a group, change the pattern, or remove the group from the token on the SSO server.

(sso_group_mapping_change)=
### Change from Group-Mapping to Auto-Group-Mapping

`Auto-Group-Mapping` starts to manage a group when a `Group-Mapping` line points to that group, and `Auto-Group-Mapping` also accepts the group name. This occurs at the first login that lists the group. After that, you can delete the `Group-Mapping` line.

This change is clean only for a line that keeps the SSO group name, for example `Group-Mapping=soc:soc`. Keep each line that gives a different name, for example `Group-Mapping=idp-ops:ops`. If you delete it, the next login creates a new group "idp-ops", and removes the user from "ops".

To change from `Group-Mapping` to `Auto-Group-Mapping`:

1. Make sure that each `Group-Mapping` line you want to delete keeps the SSO group name.
2. If you use `Allowed-Group-Pattern`, make sure that each of these names matches a pattern.
3. Set `Auto-Group-Mapping=true` and `Enable-Verbose-Logging=true`, and keep the `Group-Mapping` lines. You can turn off `Enable-Verbose-Logging` when the change is done.
4. Restart the webserver.
5. Wait until a user in each group logs in. For each group, Gravwell logs "SSO login now manages group". This query shows the groups:

   ```gravwell
   tag=gravwell syslog MsgID~sso.go Message=="SSO login now manages group" Structured.group | table group
   ```

6. Delete the `Group-Mapping` lines for these groups.
7. Restart the webserver.

If you delete a line before a login lists its group, `Auto-Group-Mapping` treats the group as a group that an admin made, and skips it. To correct this, add the line again and repeat the procedure.

## Setting up Keycloak

Documentation on setting up SSO with Keycloak is separated into its own page. [Click here](sso-keycloak/keycloak) to read it.

## Setting up Okta

Documentation on setting up SSO with Okta is separated into its own page. [Click here](sso-okta/okta) to read it.

## Setting up Azure Active Directory

Documentation on setting up SSO with Azure Active Directory is separated into its own page. [Click here](sso-azure/azure) to read it.

## Setting up Windows Server 2016

Gravwell SSO works well with Microsoft's AD FS (Active Directory Federation Services) as provided with Windows Server. We'll describe how to configure AD FS and Gravwell for SSO authentication.

You must have Active Directory and AD FS installed on your server before you begin. Basic installation and setup of these services is outside the scope of this document--we assume that if you're setting up SSO, you probably already have Active Directory configured!

```{attention}
It is *essential* that any user accounts you intend to use with Gravwell must have an email address set in Active Directory! This is used as the username internally to Gravwell. If you get errors in the event log with EventID 364, this is why!
```

### Set up Gravwell

In order to configure AD FS, you'll need an SSO metadata file from your Gravwell instance. We'll therefore set up Gravwell first; you'll see an SSO button on the Gravwell GUI, but it will be disabled until we configure AD FS. To enable SSO, you *must* have TLS certificates (self-signed or otherwise) configured on the Gravwell webserver; see [this documentation section](certificates) for instructions on setting up TLS.

Open your `gravwell.conf` and add an `[SSO]` section below the `[Global]` section. If your AD FS server is at "sso.example.org" and your Gravwell webserver is at "gravwell.example.org", your config might look like this:

```
[SSO]
	Gravwell-Server-URL=https://gravwell.example.org
	Provider-Metadata-URL=https://sso.example.org/FederationMetadata/2007-06/FederationMetadata.xml
```

If for some reason you are using self-signed certificates on your AD FS server, you will need to add `Insecure-Skip-TLS-Verify=true` to the section.

Now restart the Gravwell webserver (`systemctl restart gravwell_webserver.service`). It should come back up; if not, check for typos in your configuration and look in `/dev/shm/gravwell_webserver.service` and `/opt/gravwell/log/web/` for errors.

### Add Relying Party

We must now configure the AD FS server to accept authentication requests from Gravwell. Open the AD FS management tool and select "Add Relying Party Trust":

![](sso-trust1.png)

This will open the Add Relying Party Trust wizard. It will first ask if you want a Claims-Aware or Non-Claims-Aware application; select Claims-Aware and click Start.

You must now select one of two ways to get metadata information about your Gravwell server into AD FS. If your Gravwell server uses properly-signed TLS certificates, you can simply enter a URL in the "Federation metadata address" field of the first option and click next:

![](sso-trust2.png)

If, however, Gravwell is using self-signed certificates, you must manually download the metadata first. Open the web browser and go to `https://gravwell.example.org/saml/metadata`. Save the file when prompted, then go back to the wizard and set the appropriate path in the second option:

![](sso-trust3.png)

On the next page of the wizard, you will be prompted to set a display name. "Gravwell" or something similar would be fine. In the further pages of the wizard, you should be able to leave the defaults.

#### Change Hash Algorithm

At this time, Gravwell's SAML implementation requires SHA-1 signatures, but Windows AD FS defaults to SHA-256. Open the properties dialog for the newly-created relying party, select the Advanced tab, and change the hash algorithm to SHA-1:

![](sso-hash-algo.png)

If you forget to make this change, upon attempting to log in you will see a "Forbidden" page. The Gravwell webserver stderr file at `/dev/shm/gravwell_webserver.service` will contain an error message from the SAML library with the status `urn:oasis:names:tc:SAML:2.0:status:Responder` indicating that the responder (AD FS) experienced a problem. If you see these symptoms, double-check the hash algorithm in AD FS.

### Edit Claims Issuance Policy for Relying Party

You must now add a few claims issuance transform rules to the relying policy. Select "Edit Claim Issuance Policy" for the newly-created relying party:

![](sso-trusts.png)

You must create three rules. First, click Add Rule to open the wizard; select "Send LDAP Attributes as Claims", click Next, and populate it as shown below:

![](sso-ldap.png)

Next, create another rule, this time selecting "Transform an Incoming Claim" and populating it as shown below:

![](sso-transform.png)

Finally, create another rule, selecting "Send Claims Using a Custom Rule" and pasting in the following text into the field:

```
c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"]
=> issue(store = "Active Directory",
types = ("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress",
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname",
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname"),
query = ";mail,givenName,sn;{0}", param = c.Value);
```

![](sso-custom.png)

When finished, you should have three rules:

![](sso-policy.png)

### (Optional) Send Group Info

Gravwell can automatically create groups and add SSO users to these groups as mentioned earlier in this document. You can configure Active Directory to send a claim containing a list of group names by creating an LDAP claim rule that maps "Token-Groups - Unqualified Names" to "Group" as shown in the screenshot below:

![](sso-groups.png)

In gravwell.conf, you'll need to add a `Groups-Attribute` field (`http://schemas.xmlsoap.org/claims/Group` if you set the outgoing claim type to "Group" as shown above) to indicate which attribute contains the list of groups. You'll also need at least one `Group-Mapping` field to map Active Directory group names to desired group names within Gravwell. The example below maps an AD group named "Gravwell Users" to a Gravwell group named "gravwell-users":

```
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Group-Mapping=Gravwell Users:gravwell-users
```

To accept groups with no `Group-Mapping` lines, add `Auto-Group-Mapping` (see [SSO Groups](sso_groups)). For a new deployment, you can use it in place of `Group-Mapping`. For an existing deployment, keep the `Group-Mapping` lines and follow [Change from Group-Mapping to Auto-Group-Mapping](sso_group_mapping_change):

```
	Groups-Attribute=http://schemas.xmlsoap.org/claims/Group
	Auto-Group-Mapping=true
	Allowed-Group-Pattern=Gravwell*
```

With `Auto-Group-Mapping`, the names that AD FS sends become the Gravwell group names. These names can contain spaces, for example "Gravwell Users". If the claim rule sends qualified names (`DOMAIN\Gravwell Users`) or LDAP distinguished names, these full strings become the Gravwell group names. If you use `Allowed-Group-Pattern`, the pattern must match the full string. The pattern `Gravwell*` above does not match these names; use a pattern such as `*Gravwell*`.

```{note}
According to the Microsoft spec, the maximum number of groups allowed in a SAML token is 150.
```

### Test Configuration

With AD FS and Gravwell both configured, you should now see the SSO login button enabled on the Gravwell login page:

![](sso-login.png)

Clicking it will take you to the Windows server's AD FS authentication page. Authenticate as one of your Active Directory users, including the domain in the username (so type "jfloren@gravwell.io" rather than just "jfloren").

![](sso-page.png)

Once you click Sign In, you should be taken back to the Gravwell UI, this time logged in as the appropriate user. 

(sso_logs)=
## SSO Logs

Information about SSO logins is logged to the `gravwell` tag, with a `MsgID` field containing "sso.go":

```
tag=gravwell syslog MsgID~sso.go
```

Each incoming SAML request is assigned a random transaction ID, which can be useful if you want to filter down to just the logs relating to a specific login attempt:

```
tag=gravwell syslog MsgID~sso.go transaction==1234567
```

The quickest way to identify potential problems is often by looking for the presence of the `error` field:

```
tag=gravwell syslog -s MsgID~sso.go error
```

If you are having trouble with group mappings, look for the following strings in the `Message` field of your logs:

```
"Couldn't initialize SSO group"
"Couldn't add user to SSO group"
"Created group via SAML"
"added user to SSO group"
"Removing user from group due to SSO auth"
"found group mapping for SAML-provided group ID"
"no group mapping for SAML-provided group ID"
"skipped SSO group with an empty name"
"skipped SSO group: a group with this name exists and SSO login does not manage it"
"SSO login now manages group"
"Couldn't mark group as SSO managed"
"failed to remove user from SSO group"
```

```{note}
Some logs are commonplace and are suppressed unless the `Enable-Verbose-Logging` configuration parameter is set; it's very helpful to turn on that parameter if you are debugging SSO problems.
```
