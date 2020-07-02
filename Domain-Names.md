uwdesignshow.com is registered on [Siteground.com](https://Siteground.com), however the name servers (NS records) are pointed to [Cloudflare.com](https://dash.cloudflare.com/77116120c9fd315b2d038ba1d1b3a8e9/uwdesignshow.com/dns). 
_Cloudflare.com and Cloudflare app on siteground.com's cPanel are different. We are using Cloudflare.com_

![CloudFlare DNS Panel](https://offsprout.com/wp-content/uploads/2018/08/cloudflare.png)

## 🛎 Services 
* GitHub Pages - [gh.uwdesignshow.com](https://gh.uwdesignshow.com)
* Images - [images.uwdesignshow.com](https://images.uwdesignshow.com/?auth=uw)
* SiteGround - [sg.uwdesignshow.com](https://sg.uwdesignshow.com)

* Browse - [browse.uwdesignshow.com](https://browse.uwdesignshow.com)

## 🗓 Year
Since uwdesign----.com pattern has been dropped, we are using subdomain to serve previous year's website.
* _xxxx - add your subdomain by heading over to cloudflare_
* 2020 - [2020.uwdesignshow.com](https://2020.uwdesignshow.com)
* 2019 - [2019.uwdesignshow.com](https://2019.uwdesignshow.com)
* 2018 - [2018.uwdesignshow.com](https://2018.uwdesignshow.com)
* 2017 - [2017.uwdesignshow.com](https://2017.uwdesignshow.com)
* 2016 - [2016.uwdesignshow.com](https://2016.uwdesignshow.com)
* 2015 - [2015.uwdesignshow.com](https://2015.uwdesignshow.com)
* 2014 - [2014.uwdesignshow.com](https://2014.uwdesignshow.com)
* 2013 - [2013.uwdesignshow.com](https://2013.uwdesignshow.com)
* 2012 - [2012.uwdesignshow.com](https://2012.uwdesignshow.com)

## 📖 How to add a subdomain to SiteGround
1. Go to CloudFlare DNS
2. Add a CNAME record and point it to `sg.uwdesignshow.com`  for sites hosting on SiteGround.
3. Go to SiteGround and add a subdomain.
4. Point the subdomain to the correct folder.

## 📖 How to add a subdomain for other services
i.e. Webflow
1. Go to CloudFlare DNS
2. Add a CNAME record and point it to `proxy-ssl.webflow.com`  for sites hosting on SiteGround.
3. ⚠️ Turn off CloudFlare's proxy (orange cloud) to prevent conflicts.  
_You can try turning on to see if there is no conflict_