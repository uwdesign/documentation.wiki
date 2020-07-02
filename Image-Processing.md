Powered by Heroku x Cloudflare x images.weserv.nl

## 📖 Explanation
`☁️ Our CloudFlare` ⇌ `⚙️ Heroku Reverse Proxy` ⇌ `☁️ Weserv's Cloudflare` ⇌ `📸 images.weserve.nl`
* **Why are we performing image processing?** because it improve site speed and responsiveness. 
* **Why don't we just use image.weserv.nl?** because users might load more than 700 images in 3 minutes. We use Heroku Reverse Proxy and Cloudflare for multi-layer cache. However make sure to pre-cache the images by simply loading images before hand ⚠️

## 🛠 Usage
To prevent misuse, every request must have auth=uw token. Checked by CloudFlare firewall.

## ⚠️ Limitations
* 700 images per 3 minutes. (Overuse - blocked for an hour ⏱)
* 70 million pixels max. 

To overcome Blocking, preload your images before the site goes live or use [images.weserv.nl](images.weserv.nl) directly (the image limit still applies per IP).