Powered by Heroku x Cloudflare x images.weserv.nl

## 🛠 Usage
To prevent misuse, every request must have auth=uw token. Checked by CloudFlare firewall.

## ⚠️ Limitations
* 700 images per 3 minutes. (Overuse - blocked for an hour ⏱)
* 70 million pixels max. 

To overcome Blocking, preload your images before the site goes live or use [images.weserv.nl](images.weserv.nl) directly (the image limit still applies per IP).