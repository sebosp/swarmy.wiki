# Browser version

`swarmy --serve` runs the backend of swarmy alone, on port 7878 by default, and serves the same
views to a browser, set up as in [Installation](Installation#browser-version). The address of the window follows the view (`#/player?name=Serral`), so a
view can be shared by its link.

- **Administrator key**: Scan, Optimize and the settings ask for the key of the server, typed in
  Config. The server keeps only its sha512, in a file read on each request.
- **Remote backend**: the app uses a server's snapshot with Config, Remote Backend, the key is its
  token.
- **Zoom**: the browser's own. The buttons that start Rerun or swarmy-bevy are of the app only.

![Config in the browser](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/config_web.png)

![Scan in the browser](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/scan_web.png)

## Battle.net

With the Client ID and Secret of an application of
[community.developer.battle.net](https://community.developer.battle.net), set in Config by the
administrator, the Player view shows the public profiles of the accounts. The secret stays on the
server, Config tells whether they work and can Test them again.
