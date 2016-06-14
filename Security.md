### Overview

This is a working document that contains an overview of the data collected by the GovReady WordPress plugin and Drupal module, and the security protocols in place to keep this data secure.

### What information is being collected

After initializing your site, The GovReady WordPress plugin or Drupal module will contact the GovReady API a begin sending it information.  This information includes:

* Accounts on the website
* Plugins and plugin versions installed on the website
* Information about the server software and versions

After the plugin is installed, the GovReady API will occasionally ping your website to request updated information.  After it is pinged, the GovReady WordPress plugin or Drupal module will send the information directly to the GovReady API.  Information is not available from your website via an API, it can only be posted directly to the GovReady API server. (@todo: see attached server diagram overview).

Personally identifiable information collected includes:
* Account usernames
* Account email addresses
Account passwords are never sent to the GovReady API server.

Other sensitive information collected includes:
* Plugins and plugin versions installed on the website
* Information about the server software and versions

### How is this information kept secure

* All data is sent to the GovReady API via HTTPS
* All data stored on the GovReady server is encrypted (salted and hashed)
