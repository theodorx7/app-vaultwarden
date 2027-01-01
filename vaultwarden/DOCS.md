# Home Assistant Community App: Vaultwarden

Vaultwarden is a server implementation of the Bitwarden Client API,
written in Rust and compatible with official Bitwarden clients.

Bitwarden is an open-source password manager that can store sensitive
information such as website credentials in an encrypted vault.  
The Bitwarden platform offers a variety of client applications including
a web interface, desktop applications, browser extensions and mobile apps.

This app is based upon the lightweight and opensource
[Vaultwarden][vaultwarden] implementation, allowing you to self-host
this amazing password manager.

Password theft is a serious problem. The websites and apps that you use are
under attack every day. Security breaches occur and your passwords are stolen.
When you reuse the same passwords everywhere hackers can easily access your
email, bank, and other important accounts. USE A PASSWORD MANAGER!

## Installation

1. Add this repository to the Home Assistant app store:  

   **Click the Button**  

   [![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](
https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https://github.com/theodorx7/app-vaultwarden/)

   **Or Follow the Manual Steps**  
   - Navigate in your Home Assistant frontend to <kbd>Settings</kbd> → <kbd>Apps</kbd> → <kbd>Install app</kbd> (bottom right).
   - Click the 3-dots menu at upper right <kbd>⋮</kbd> → <kbd>Repositories</kbd> and add this repository's URL:  
       [https://github.com/theodorx7/app-vaultwarden/](https://github.com/theodorx7/app-vaultwarden/)
1. Find the "Vaultwarden" app in the "Vaultwarden Fork" repository section
   and click "Install".
1. Start the "Vaultwarden" app.
1. Check the logs of the "Vaultwarden" app to see if everything went well
   and to get the admin token/password.
1. Click the **Open Web UI** button to open Vaultwarden.
1. Append `/admin` to the URL to open the admin panel, e.g.
   `https://homeassistant.local:7277/admin`.
   Log in using the admin token you got from the logs.
   If HTTPS is not configured, use `http://` and your
   Home Assistant IP address. However, for security reasons,
   it is recommended to configure an SSL certificate and use HTTPS.
1. In the admin panel:
   - Open the `General settings` section  
   - Locate the `Admin token/Argon2 PHC` field
   - Keep the current token or enter an [Argon2 PHC hash](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page#secure-the-admin_token)
   - Click **Save**
1. Store your admin token/password in a safe place.  
   After the first configuration save, the token will no longer be printed in the logs!

## Configuration

**Note**: _Remember to restart the app when the configuration is changed._

Example app configuration:

```yaml
log_level: info
ssl: true
certfile: fullchain.pem
keyfile: privkey.pem
request_size_limit: 20971520
```

**Note**: _This is just an example, don't copy and paste it! Create your own!_

### Option: `log_level`

The `log_level` option controls the level of log output by the app and can
be changed to be more or less verbose, which might be useful when you are
dealing with an unknown issue. Possible values are:

- `trace`: Show every detail, like all called internal functions.
- `debug`: Shows detailed debug information.
- `info`: Normal (usually) interesting events.
- `notice`: Same as `info` (mapped to `info`).
- `warning`: Exceptional occurrences that are not errors.
- `error`: Runtime errors that do not require immediate action.
- `fatal`: Something went terribly wrong. App becomes unusable.

Please note that each level automatically includes log messages from a
more severe level, e.g., `debug` also shows `info` messages. By default,
the `log_level` is set to `info`, which is the recommended setting unless
you are troubleshooting.

### Option: `ssl`

Enables/Disables SSL (HTTPS) on the direct access port 7277. Set it `true`
to enable it, `false` otherwise. Enabled by default.

**Note**: _The SSL settings apply to direct access only; Ingress is not
supported by this app._

### Option: `certfile`

The certificate file to use for SSL.

**Note**: _The file name is relative to the `/ssl/` directory and the file
MUST be stored there._

A renewed certificate, like the ones from Let's Encrypt, is used within an hour.
There is no need to restart the app for that.

### Option: `keyfile`

The private key file to use for SSL.

**Note**: _The file name is relative to the `/ssl/` directory and the file
MUST be stored there._

### Option: `request_size_limit`

By default, JSON API requests are limited to 20 MB. This should be sufficient
for most cases, however if you want to support large imports, this might be
limiting you. On the other hand you might want to limit the request size to
something smaller than that to prevent API abuse and possible DoS attack,
especially if running with limited resources.

To set the limit, you can use this setting: 20 MB would be `20971520`.

## Known issues and limitations

- This app cannot support Ingress at this time due to technical limitations
  of the Bitwarden Vault web interface.
- Some web browsers, like Chrome, disallow the use of Web Crypto APIs in
  insecure contexts. In this case, you might get an error like
  `Cannot read property 'importKey'`. To solve this problem, you need to enable
  SSL and access the web interface using HTTPS.

## Support

Got questions?

You have several options to get them answered:

- The [Home Assistant Community Apps Discord chat server][discord] for app
  support and feature requests.
- The [Home Assistant Discord chat server][discord-ha] for general Home
  Assistant discussions and questions.
- The Home Assistant [Community Forum][forum].
- Join the [Reddit subreddit][reddit] in [/r/homeassistant][reddit]

You could also [open an issue here][issue] on GitHub.

## Authors & contributors

The original setup of this repository is by [Franck Nijhof][frenck].

For a full list of all authors and contributors,
check [the contributor's page][contributors].

## License

MIT License

Copyright (c) 2019-2026 Franck Nijhof

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

[contributors]: https://github.com/theodorx7/app-vaultwarden/graphs/contributors
[discord-ha]: https://discord.gg/c5DvZ4e
[discord]: https://discord.me/hassioaddons
[forum]: https://community.home-assistant.io/t/home-assistant-community-add-on-bitwarden-rs/115573?u=frenck
[frenck]: https://github.com/frenck
[issue]: https://github.com/theodorx7/app-vaultwarden/issues
[reddit]: https://reddit.com/r/homeassistant
[vaultwarden]: https://github.com/dani-garcia/vaultwarden
