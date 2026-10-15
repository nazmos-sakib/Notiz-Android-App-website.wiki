
to install Cloudflare tunnel in pi so that **cloudflared** command is available in the terminal, follow this step:

### ensure **curl** and **lsb-release** is available
```bash
sudo apt install curl lsb-release
```
### Adding the Cloudflare Repository on the Raspberry Pi
- save this key to your device
```bash
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
```
- add the Cloudflared repository
```bash
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" | sudo tee  /etc/apt/sources.list.d/cloudflared.list
```

### Installing Cloudfared
```bash
sudo apt update
sudo apt install cloudflared
```

### prerequir steps:
- create a cloudflare account
- connect a domain. (buy a new or existing domain)
- go to this [address](https://dash.cloudflare.com/20a95597216048b097a73ef40b109b8e/tunnels) to create a new tunnel
- - create tunnel-> give it a name -> you will get a **Tunnel ID**
- in terminal
```bash
sudo cloudflared service install eyJhIjoiMjBhOTU...
```
- wait for the website to connect to the pi.
- finish.

### troubleshooting
```bash
sudo systemctl is-active cloudflared
sudo systemctl is-enabled cloudflared
```

***

## Quick tunnel

**Cloudflare Quick Tunnels work without buying a domain or creating a Cloudflare account.** My earlier answer described the permanent setup.

Once `cloudflared` is installed, run this **on your Pi**:

```bash
cloudflared tunnel --url http://localhost:1337
```

It prints a public HTTPS address similar to:

```text
https://random-words.trycloudflare.com
```

Keep the command running. On your phone with Wi-Fi disabled, open that address with `/parse/health` appended:

```text
https://random-words.trycloudflare.com/parse/health
```

For Notiz, the server address would then be:

```text
https://random-words.trycloudflare.com/parse/
```

**The limitation:** the hostname changes each time you create a Quick Tunnel, and access stops when the process stops. Cloudflare provides no uptime guarantee and designates this option for testing and development. [Cloudflare Quick Tunnels documentation](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)

This is suitable for our first public-access test. For a released app, a stable address is necessary; otherwise, installed apps would keep pointing to an expired URL.