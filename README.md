# screen-link

Watch your computer's screen from another device, using only a link. This is a
quick test, not a finished site.

1. Open the page on a computer and click **Share this screen**.
2. Scan the square with a phone, or open the link on another device.

The screen capture is the browser's own feature. A free public service, PeerJS,
introduces the two devices. The video is encrypted and normally goes straight
between them; if it can't, it passes through a PeerJS relay, still encrypted.
Nothing is recorded.

Anyone with your link can watch while you are sharing. **Make a new link**
switches the old one off. Phones and tablets can watch but can't share.

Everything is in `index.html`. It includes [PeerJS](https://github.com/peers/peerjs)
1.5.5 and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator),
both MIT licensed.
