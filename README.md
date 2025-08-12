# **SSH SOCKS5 Proxy Setup Guide**
This service creates a persistent SOCKS5 proxy tunnel over SSH, allowing secure traffic routing through a remote server.

## **Prerequisites**
- A remote SSH server (VPS or any Linux machine).
- SSH key authentication set up (`~/.ssh/id_rsa` or custom key).
- `systemd` (default on most Linux distributions).

---

## **1. Install the Service**
### **Step 1: Create the Unit File**
Save the following to `/etc/systemd/system/vpn.service`:  
*(Replace placeholders with your actual values!)*

```ini
[Unit]
Description=SSH SOCKS5 Proxy
After=network.target

[Service]
User=your_username                   # Linux user running the service
Group=your_username                  # Usually same as user
ExecStart=/usr/bin/ssh -D 1080 -C -N -i /home/your_username/.ssh/ssh_key user@your-vps-ip
Restart=always                       # Auto-reconnect if dropped
RestartSec=10                        # Wait 10 sec before restarting
KillMode=process

[Install]
WantedBy=multi-user.target           # Start at boot
```

### **Step 2: Replace Placeholders**
- **`your_username`**: Your local Linux username (run `whoami` to check).
- **`/home/your_username/.ssh/ssh_key`**: Path to your **private SSH key**.
- **`user@your-vps-ip`**: SSH login (e.g., `ubuntu@1.2.3.4`).

---

## **2. Set Permissions**
```bash
sudo chmod 644 /etc/systemd/system/vpn.service  # Restrict access
sudo chmod 600 ~/.ssh/ssh_key                  # Secure your SSH key
```

---

## **3. Enable & Start the Service**
```bash
sudo systemctl daemon-reload          # Reload systemd
sudo systemctl enable vpn.service     # Enable auto-start on boot
sudo systemctl start vpn.service      # Start now
```

---

## **4. Verify It Works**
```bash
sudo systemctl status vpn.service     # Check if active
ss -tulnp | grep 1080                # Verify port 1080 is listening
curl --socks5 127.0.0.1:1080 ifconfig.me  # Should return your VPS IP
```

---

## **5. Configure Applications**
### **Browser (Firefox/Chrome)**
1. Go to **Network Settings** > **Manual Proxy**.
2. Set:
    - **SOCKS Host**: `127.0.0.1`
    - **Port**: `1080`
    - Select **SOCKS v5**.

### **Terminal (Global Proxy)**
```bash
export ALL_PROXY=socks5://127.0.0.1:1080  # Temporarily proxy all CLI traffic
```

---

## **Troubleshooting**
### **Common Errors**
| Error | Solution |
|-------|----------|
| `Failed to determine user credentials` | Fix `User=` and `Group=` in the unit file. |
| `Permission denied (publickey)` | Ensure SSH key permissions are `600`. |
| `Could not resolve hostname` | Verify `user@host` in `ExecStart`. |

### **Check Logs**
```bash
journalctl -u vpn.service -xe --no-pager  # Detailed error logs
```

---

## **Uninstall**
```bash
sudo systemctl stop vpn.service
sudo systemctl disable vpn.service
sudo rm /etc/systemd/system/vpn.service
sudo systemctl daemon-reload
```

---

### **Notes**
- **Security**: Use a dedicated SSH key (without a passphrase for automation).
- **Stability**: If the connection drops, `Restart=always` will reconnect.

---

📌 **Done!** Your SOCKS5 proxy will now start automatically on boot. Adjust `ExecStart` flags (e.g., `-C` for compression) as needed.