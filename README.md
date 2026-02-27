# Certbot failed to authenticate some domains (authenticator: nginx)
## Error Fetching acme-challenge: Error getting validation data

When renovating a SSL/TSL certificate for a reverse proxy with Nginx, we can encounter with an error that avoids this. Like in the next image:
![alt text](<Certbot error.png>)

An easy way to fix this is to add a record in the DNS of our domain (like cloudflare), this way, the certbot will fetch direclty de record instead of getting into the hosting itself, allowing the renewal.

## Preparation
Requisites
- Reverse proxy terminal admin access
- Second independent terminal sessionn
- Access to DNS records


## How to get the token for the record
In the terminal of your reverse proxy, you must run:
```
sudo certbot certonly ---manual --preferred-challenges dns -d your.domain.com -d optional.domain.com
```
==WARNING== It will ask you to press "Enter", don't do it until you register the token on the DNS

![alt text](CerbotRenewToken.png)

#### Note: If you do this with an pre-existing ssl/tls or adding a domain, it will ak you to ==expand and replace the certificate==, just press "E"

## Add Record on DNS
Then, on your DNS, you will have to add the record like in the image
![alt text](DNSRecordExample.png)
This for every domain that you want to certificate, it's important to write the site starting with "_acme-challenge.wildcard.domain.com" for each wildcard to enable the certificate. Save it

## Testing the site
To test it, in other console run the command:
```
dig TXT _acme-challenge.somedomain.com +short
```
It must return the token of your record, if it does, everything is correct.

## Returning to certbot terminal
Then, you can return to your Reverse Proxy and press "Enter", it will succeed on renewing your certificate,
![alt text](SuccessfulRenewedCertificate.png)

## Auto renewal
This guide is to manage the manual renewal, as seen in the images, you can configure the auto-renewal with the flag :
```
--manual-auth-hook
```
To excecute a custom script to renew your SSL/TLS but will not be covered on this guide.

## Finishing
On your Reverse proxy run a test for your nginx to ensure everything is still correct with the new certificates:
```
nginx -t
```

If it's successfull, you'll need to restart or reload your nginx with:
```
sudo systemctl restart nginx
```
```
sudo systemctl reload nginx
```

Each of both commands must reload the certificates, once you do this, your site will have a 90 day certificate.