**Library root URL** is the main part of your library website address. On the following example, the root URL is highlighted in yellow:

<img src="https://github.com/Radiokot/photoprism-android-client/assets/5675681/acfdea33-3b3b-4997-a60a-32456081a15c" width=400 alt="Example"/>

When you copy or manually type the root URL, make sure to include `http://` or `https://` part as well – this is important for the gallery app to know whether to use a secure connection.

If your library is accessible from a phone browser, then the gallery app should connect just fine. Note that if your server is only accessible from a local network, e.g. within your home Wi-Fi, the phone must be connected to the same network. Also, if you use a self-signed SSL certificate for your library, it must be installed to the phone as well.

The following examples show possible URLs for various use-cases:

### Examples of valid URLs:
- `http://10.0.0.125:2342` – if you have no hostname and/or use a custom port
- `http://photoprism.local` – if you have a hostname
- `https://myserver.io/photoprism` – if your library is accessible at a non-root path
- `https://prism.myserver.io` – if your library is accessible at a subdomain
- `https://username:password@myserver.io/photoprism` – if your library requires HTTP basic auth

### Examples of invalid URLs:
- `10.0.0.125:2342` – missing the scheme, must be `http://10.0.0.125:2342`
- `https://admin@prism.local/originals/` – WebDAV URL, must be `https://prism.local`
- `https://prism.myserver.io/library/browse` – Web app "Search" page, must be `https://prism.myserver.io`