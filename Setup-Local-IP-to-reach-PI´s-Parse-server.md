## Check PI´s Local IP
 
We can use the Pi’s **local IP address for development** while checking whether CGNAT prevents direct internet access.

First, let’s collect the network details. **Do not configure port forwarding yet.**

### 1. Find the Pi’s local IP

On the Pi:

```bash
ip -4 route get 1.1.1.1
```

Example:

```text
1.1.1.1 via 192.168.1.1 dev eth0 src 192.168.1.50
```

Here:

- `192.168.1.1` is the router.
- `192.168.1.50` is the Pi’s local IP.

Your addresses may differ.

### 2. Find the public IPv4 used by your connection

On the Pi:

```bash
curl -4 --max-time 15 https://api.ipify.org
```

Write down the result privately. This external service sees your public IP.

### 3. Check your router’s WAN address

Open your router’s administration page. Look under **Internet**, **WAN**, or **Connection status** for its **WAN IPv4 address**.

Use the WAN address—not the router’s LAN address—and compare it with step 2.

| Router WAN address | What it suggests |
|---|---|
| Same as step 2 | Direct public IPv4; inbound access still depends on firewall and ISP restrictions |
| `100.64.x.x` through `100.127.x.x` | Shared address space, strongly suggesting CGNAT |
| Starts with `10.` or `192.168.` | Another NAT layer upstream |
| `172.16.x.x` through `172.31.x.x` | Another NAT layer upstream |
| Different public address | Needs further investigation |

A private WAN address can mean either ISP NAT or another router/modem in your home. It does not by itself prove CGNAT.

**Local development can proceed using `192.168.2.200`.**

The following setup assumes your phone and Pi are on the same trusted home network. It uses HTTP temporarily, so use development accounts and test data.

### 4. Reserve the Pi’s address

In your router’s DHCP settings, reserve `192.168.2.200` for the Pi. This keeps the app’s development endpoint stable.

### 5. Allow access through the Pi’s LAN address**

On the Pi, enter `notiz-backend` and back up the configuration:

```bash
cp -a compose.override.yaml compose.override.before-lan.yaml
cp -a parse/server.js parse/server.before-lan.js
```

Open:

```bash
nano compose.override.yaml
```

Replace the existing port mapping with these two entries:

```yaml
    ports:
      - "127.0.0.1:1337:1337"
      - "192.168.2.200:1337:1337"
```

This preserves access from the Pi itself and adds access through its LAN address.

### 6. Update the public file URL**

Open:

```bash
nano parse/server.js
```

Keep the internal URL as:

```javascript
serverURL: 'http://127.0.0.1:1337/parse',
```

Change the public URL to:

```javascript
publicServerURL: 'http://192.168.2.200:1337/parse',
```

This allows other devices to download uploaded files. A URL containing `127.0.0.1` would point to the phone itself when opened on the phone.

### 7. Apply the configuration

```bash
sudo docker compose config --quiet
```

If that succeeds:

```bash
sudo docker compose up -d --build --no-deps parse
```

Check:

```bash
sudo docker compose ps
```

Wait until Parse is healthy.

### 8. Test both addresses from the Pi**

```bash
curl --max-time 10 http://127.0.0.1:1337/parse/health
```

```bash
curl --max-time 10 http://192.168.2.200:1337/parse/health
```

Both should return:

```json
{"status":"ok"}
```

**6. Test from your Android phone**

Connect the phone to the same home Wi-Fi, rather than a guest network. Open this address in its browser:

```text
http://192.168.2.200:1337/parse/health
```

Expected:

```json
{"status":"ok"}
```

If it fails, report whether both Pi-side checks worked and whether the phone browser shows a timeout or connection refusal. Don’t disable the firewall or enable router port forwarding.
