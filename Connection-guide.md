Once you've installed the gallery, it needs to be connected to your PhotoPrism server. The gallery can be connected to both public and private servers and supports extra authentication methods such as HTTP basic auth and mutual TLS (mTLS).

<img src="https://github.com/Radiokot/photoprism-android-client/assets/5675681/bc997dc6-07be-4777-a7f9-c6ee8c748970" width=200 alt="The connection screen "/>

## Library root URL
The main parameter you need to enter is the library root URL. This is the main part of the library website address. On the following example, it is highlighted in yellow:

<img src="https://user-images.githubusercontent.com/5675681/230467450-2a82dfcd-e83b-409a-adfd-050723c2ccf1.png" width=500 alt="Example"/>

If your library is accessible from a browser, then the gallery app should connect just fine. Note that if your server is only accessible from a local network, e.g. within your home Wi-Fi, the phone must be connected to the same network. Also, if you use a self-signed SSL certificate for your library, it must be installed to the phone as well.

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