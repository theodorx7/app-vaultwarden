**Unfortunately, upstream is not updated regularly, so I created this fork to get updates as quickly as possible, since the app is critically important and delays in updating it are highly undesirable.**  
**This fork differs from upstream only in its infrastructure.**

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](
https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https://github.com/theodorx7/app-vaultwarden/
)

# Home Assistant Community App: Vaultwarden

Vaultwarden is a lightweight, open-source server implementation of the
Bitwarden Client API, written in Rust and compatible with official
Bitwarden clients.

Bitwarden is an open-source password manager that can store sensitive
information such as website credentials in an encrypted vault. The
Bitwarden platform offers a variety of client applications including a
web interface, desktop applications, browser extensions and mobile apps.

This app is based on the open-source [Vaultwarden][vaultwarden]
implementation, allowing you to self-host this password manager.

Password theft is a serious problem. The websites and apps that you use are
under attack every day. Security breaches occur and your passwords are stolen.
When you reuse the same passwords everywhere hackers can easily access your
email, bank, and other important accounts. USE A PASSWORD MANAGER!

[:books: Read the full app documentation][docs]

![Bitwarden Preview](images/screenshot.png)

## Support

Got questions?

You have several options to get them answered:

- The [Home Assistant Community Apps Discord chat server][discord] for app
  support and feature requests.
- The [Home Assistant Discord chat server][discord-ha] for general Home
  Assistant discussions and questions.
- The Home Assistant [Community Forum][forum].
- Join the [Reddit subreddit][reddit] in [/r/homeassistant][reddit]

You could also [open an issue here][issue] GitHub.

## Authors & contributors

The original setup of this repository is by [Franck Nijhof][frenck].

For a full list of all authors and contributors,
check [the contributor's page][contributors].

## Source code

The source code of this app is available in [this GitHub repository][repository].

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
[docs]: https://github.com/theodorx7/app-vaultwarden/blob/main/vaultwarden/DOCS.md
[forum]: https://community.home-assistant.io/t/home-assistant-community-add-on-bitwarden-rs/115573?u=frenck
[frenck]: https://github.com/frenck
[issue]: https://github.com/theodorx7/app-vaultwarden/issues
[reddit]: https://reddit.com/r/homeassistant
[repository]: https://github.com/theodorx7/app-vaultwarden
[vaultwarden]: https://github.com/dani-garcia/vaultwarden
