# Configuring SSO for Azure Active Directory

Microsoft's Azure Active Directory service provides cloud-based authentication and single-sign on. Gravwell can integrate with Azure AD for authentication; in fact, it is one of the easiest SSO services to set up!

Microsoft has renamed Azure Active Directory to Microsoft Entra ID. This page uses both names for the same service.

To set up Azure AD SSO for Gravwell, you'll need the following:

* An Azure Premium License or equivalent which allows the creation of Enterprise Applications & SSO (Contact Microsoft sales to determine your needs).
* A Gravwell webserver configured with [TLS certificates and HTTPS](/configuration/certificates).

Additional Gravwell SSO configuration information can be found [here](/configuration/sso) if needed.

```{note}
For the purposes of this document, we'll assume your Gravwell webserver's URL is `https://gravwell.example.com/`.
```

## Create Application in Azure

We manage authentication for Gravwell by creating an "Enterprise Application" in Azure. Within the Azure Active Directory console, select "Enterprise Applications", then select the "New Application" button:

![](applications.png)

A new screen will open showing options for creating a new application. Select "Create your own application" in the upper left, then fill in the form which comes up:

![](newapp.png)

After clicking "Create", you should be taken to a management page for the newly-created application:

![](newapp2.png)

First, select "Assign users and groups" and pick which users or groups should be allowed to log in to Gravwell; you may wish to make a "Gravwell Users" group to keep things simple:

![](groups.png)

Next, select "Single sign-on" in the left-hand menu and pick SAML in the resulting screen:

![](saml.png)

You'll be taken to the SAML configuration screen:

![](saml2.png)

 Click the pencil icon on the "Basic SAML Configuration" card. You'll need to fill in the "Identifier" and "Reply URL" fields. "Identifier" should be the URL of your Gravwell server's metadata file, e.g. `https://gravwell.example.com/saml/metadata`. "Reply URL" will be Gravwell's SSO reply URL, e.g. `https://gravwell.example.com/saml/acs`:

![](basic.png)

Save the basic configuration. Back on the main SAML configuration screen, find the field named "App Federation Metadata URL" and copy the URL contained there; it should look something like `https://login.microsoftonline.com/e802844f-e935-49c1-ba4e-b42442356fe1/federationmetadata/2007-06/federationmetadata.xml?appid=1d41efd8-5cf3-4ac3-9ad3-e3874f48cadc` but the UUIDs in the URL will be different.

## Configure Gravwell

Open `gravwell.conf` on your webserver and create an SSO section:

```
[SSO]
	Gravwell-Server-URL=https://gravwell.example.org
	Provider-Metadata-URL=https://login.microsoftonline.com/e802844f-e935-49c1-ba4e-b42442356fe1/federationmetadata/2007-06/federationmetadata.xml?appid=1d41efd8-5cf3-4ac3-9ad3-e3874f48cadc
	Common-Name-Attribute=http://schemas.microsoft.com/identity/claims/displayname
	Username-Attribute=http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name
```

Change `Gravwell-Server-URL` to point to your Gravwell webserver (this can be an IP address if necessary), then set `Provider-Metadata-URL` to the "App Federation Metadata URL" you copied in the previous section. The other two parameters can be left alone.

```{attention}
You MUST set the `Provider-Metadata-URL` option; the one given is invalid and serves only as an example.
```

Now restart the Gravwell webserver (`systemctl restart gravwell_webserver.service`). It should come back up; if not, check for typos in your configuration and look in `/dev/shm/gravwell_webserver.service` and `/opt/gravwell/log/web/` for errors.

## Test SSO

With Gravwell restarted, you should now see a "Login with SSO" button on the login page:

![](gravlogin.png)

Click it; you should be taken to a Microsoft login page:

![](login.png)

Log in as one of the users you set up to access the Gravwell application. Once login is complete, you should be redirected to the Gravwell webserver, logged in as a user with the same username as the Azure user.

## Notes on Groups

Gravwell can automatically create groups and add SSO users to these groups as [documented on the main SSO page](/configuration/sso). You can configure Azure AD to send a claim with groups by clicking 'Add a group claim' in the application's User Attributes & Claims configuration page:

![](groups.png)

By default, Azure sends group object IDs (UUIDs), not group names. Azure can send cloud-only group display names only for the groups that are assigned to the Gravwell application. For groups that Microsoft Entra Connect syncs from on-premises Active Directory, Azure can send the sAMAccountName with the "Security groups" or "All groups" option, and you do not need to assign the groups to the application. Use group names if you can, because then you can use `Auto-Group-Mapping`.

(azure_group_names)=
### Send Group Names

In the group claim, select "Groups assigned to the application". Then set the source attribute:

* If your groups are made in Azure (cloud-only groups), select "Cloud-only group display names".
* If Microsoft Entra Connect syncs your groups from on-premises Active Directory, select "sAMAccountName". To also send the names of cloud-only groups, select "Emit group name for cloud-only groups".

Assign each group that Gravwell must receive to the application, with "Assign users and groups". Then add this to the SSO section of your `gravwell.conf`:

```
	Groups-Attribute=http://schemas.microsoft.com/ws/2008/06/identity/claims/groups
	Auto-Group-Mapping=true
```

You can also use `Allowed-Group-Pattern` and `Group-Mapping` lines with group names. See [SSO Groups](sso_groups) for the rules.

This configuration has these limits:

* Azure sends only the groups that the user is a direct member of. It does not send nested groups.
* To assign groups to an application, your tenant must have [Microsoft Entra ID P1 or higher](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal).
* Azure group display names are not unique. If two assigned groups have the same display name, Gravwell puts the members of both into one Gravwell group.
* The sAMAccountName options need Microsoft Entra Connect version 1.2.70 or later.

See the Microsoft documentation, [Configure group claims for applications](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims), for all group claim options.

### Send Group IDs

If Azure cannot send group names for your groups, it sends group IDs. Map each Azure group ID to a Gravwell group name with a `Group-Mapping` line. If you have a group with Azure Object ID = dc4b4166-21d7-11ea-a65f-cfd3443399ee that you want to be named "gravwell-users", add this to your `gravwell.conf`'s SSO section:

```
	Groups-Attribute=http://schemas.microsoft.com/ws/2008/06/identity/claims/groups
	Group-Mapping=dc4b4166-21d7-11ea-a65f-cfd3443399ee:gravwell-users
```

```{attention}
Do not use `Auto-Group-Mapping` with group IDs. It creates one Gravwell group for each UUID, with the UUID as the name.
```

### Change from Group IDs to Group Names

During the change, a login token can contain group IDs or group names. Use two `Group-Mapping` lines for each group, one for the group ID and one for the group name. Both lines point to the same Gravwell group, so users stay in their groups during the change.

1. For each `Group-Mapping` line with a group ID, add a line with the group name that the new claim will send: the display name for a cloud-only group, or the sAMAccountName for a group that is synced from on-premises Active Directory. Use the same Gravwell group name:

   ```
   	Group-Mapping=dc4b4166-21d7-11ea-a65f-cfd3443399ee:gravwell-users
   	Group-Mapping=Gravwell Users:gravwell-users
   ```

2. Restart the webserver.
3. In Azure, assign each of these groups to the application.
4. In Azure, change the group claim to send group names, as given in [Send Group Names](azure_group_names).
5. Log in as a user in one of the groups. Make sure that the user is still in the Gravwell group, and that Gravwell did not log "Removing user from group due to SSO auth".
6. Delete the `Group-Mapping` lines with group IDs.
7. Restart the webserver.

To then change to `Auto-Group-Mapping`, see [Change from Group-Mapping to Auto-Group-Mapping](sso_group_mapping_change). You can delete a `Group-Mapping` line only if the Azure display name and the Gravwell group name are the same. In the example above, "Gravwell Users" and "gravwell-users" are different, so keep the line.

(azure_group_limit)=
### Group Limit

Azure sends a maximum of 150 groups in a SAML token. Nested groups count toward this limit. For a user with more groups, Azure does not send the group list. As a result, Gravwell removes the user from all groups that SSO login manages.

"Groups assigned to the application" sends only the assigned groups, so it prevents this problem for most users.
