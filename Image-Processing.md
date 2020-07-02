Powered by Heroku x Cloudflare x images.weserv.nl

You can decide to use this image processing or not. The **system is complex**, however the **implementation is really simple**.
 It is used in the 2020 website to improve the user's experience with slow internet connection.

## 📖 Explanation

### The Image Processing Journey

`☁️ Our CloudFlare` ⇌ `⚙️ Heroku Reverse Proxy` ⇌ `☁️ Weserv's Cloudflare` ⇌ `📸 images.weserve.nl`

1. User requests an image at images.uwdesignshow.com
2. `☁️ Our CloudFlare` near user's location will serve cached image in the **local datacenter**. 
3. If CloudFlare can't find the cache it will request an image from `⚙️ Heroku Reverse Proxy`
4. `⚙️ Heroku Reverse Proxy` then relay the images request to nearby `☁️ Weserv's Cloudflare`, which if you **pre-cached** the image CloudFlare should be able to quickly serve it! ⚠️Pre-cache the images by simply loading images before hand ⚠️
5. If CloudFlare can't find the cache it will request an image from `📸 images.weserve.nl` (Counts towards Image Processing Limit)

### FAQs

* **Why are we performing image processing?** because it improve site speed and responsiveness. 
* **Why don't we just use image.weserv.nl?** because users might be blocked from loading more than 700 images in 3 minutes. We use Heroku Reverse Proxy and Cloudflare for multi-layer cache to reduce the number of calls to weserv.nl. 
* **Why are we using 2 Cloudflare layers?** because we want to maximize the use of cache as much as possible. Image processing are slow!

## 🛠 Usage
To prevent misuse, every request must have auth=uw token. Checked by CloudFlare firewall.

## ⚠️ Limitations
* 700 images per 3 minutes. (Overuse - blocked for an hour ⏱)
* 70 million pixels max. 

To overcome Blocking, preload your images before the site goes live or use [images.weserv.nl](images.weserv.nl) directly (the image limit still applies per IP).