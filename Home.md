Welcome to the Cloudflare-ddns-updater wiki!


# Dynamic DNS (DDNS) and Cloudflare

## What is Dynamic DNS (DDNS)?
Dynamic DNS (DDNS) is a service that automatically updates the DNS records of a domain when the public IP address of a device or network changes. This is particularly useful for home networks, small businesses, and remote servers that have dynamically assigned IP addresses from their Internet Service Provider (ISP).

## Why is DDNS Needed?
Many ISPs assign dynamic IP addresses to their customers instead of static IPs, which can change periodically. This presents a problem when hosting services like:
- Personal websites
- Remote access to home or office networks
- Game servers
- CCTV or security camera access

Without DDNS, users would need to manually check their public IP address and update their DNS records every time it changes, making remote access unreliable.

## How Cloudflare Helps with DDNS
Cloudflare provides DNS hosting and allows users to dynamically update their DNS records using their API. By integrating DDNS with Cloudflare, users can:
- Automatically update their domain’s A or AAAA records when their IP changes.
- Use Cloudflare’s security features like DDoS protection, caching, and SSL.
- Ensure reliable access to their home network or self-hosted services without needing a static IP.

## Setting Up DDNS with Cloudflare
### Prerequisites:
- A domain name managed by Cloudflare.
- A Cloudflare API Token with DNS edit permissions.
- A script or software to update the DNS records automatically.

### Steps to Configure DDNS:
1. **Generate an API Token**
   - Go to [[Cloudflare Dashboard](https://dash.cloudflare.com/)](https://dash.cloudflare.com/)
   - Navigate to **My Profile > API Tokens**
   - Click **Create Token** and select "Edit DNS Zone" permissions.
   - Copy the generated API token.

2. **Identify Your DNS Record**
   - In Cloudflare, go to **DNS** settings.
   - Add an A or AAAA record for the hostname (e.g., `home.example.com`) and set it to your current public IP.

3. **Create an Update Script**
   - Use a script to check your IP and update the DNS record via Cloudflare's API. A basic example in Python:
   
   ```python
   import requests
   
   CLOUDFLARE_API_TOKEN = "your_api_token"
   ZONE_ID = "your_zone_id"
   RECORD_ID = "your_record_id"
   HOSTNAME = "home.example.com"
   
   def get_public_ip():
       return requests.get("https://api64.ipify.org?format=json").json()["ip"]
   
   def update_dns(ip):
       url = f"https://api.cloudflare.com/client/v4/zones/{ZONE_ID}/dns_records/{RECORD_ID}"
       headers = {
           "Authorization": f"Bearer {CLOUDFLARE_API_TOKEN}",
           "Content-Type": "application/json"
       }
       data = {"type": "A", "name": HOSTNAME, "content": ip, "ttl": 1, "proxied": False}
       response = requests.put(url, json=data, headers=headers)
       return response.json()
   
   current_ip = get_public_ip()
   update_dns(current_ip)
   ```
   
4. **Automate the Script**
   - On Linux, use `cron` to run the script periodically:
     ```bash
     crontab -e
     ```
     Add a line to run the script every 5 minutes:
     ```bash
     */5 * * * * /usr/bin/python3 /path/to/ddns_script.py
     ```
   - On Windows, use Task Scheduler to run the script at regular intervals.

## Conclusion
DDNS allows you to access devices on a changing public IP easily, and using Cloudflare’s API makes the process seamless. This setup ensures that your domain always points to the correct IP, improving accessibility and reliability for self-hosted services.