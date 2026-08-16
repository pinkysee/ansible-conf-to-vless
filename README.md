# Hardened Proxy Server

A robust Ansible playbook to deploy a secure, censorship-resistant reverse proxy and VPN server. 

This setup utilizes Nginx as a TLS terminator and camouflage, with a hidden Xray (VLESS + gRPC) backend managed via the 3X-UI panel. It includes automatic Let's Encrypt certificates, Fail2Ban, and an strict nftables firewall with automated IP/ASN blocklist updates.

## Features

- **Hardened Base OS**: SSH key-only access on a custom port, sysctl kernel hardening, and unattended security updates.
- **Camouflage Nginx**: Routes normal HTTPS traffic to a decoy site while silently proxying gRPC traffic to the VPN backend.
- **Xray VPN (3X-UI)**: Web panel running entirely on localhost, accessible securely via SSH port forwarding.
- **Strict Firewall (nftables)**: Blocks scanners, secures ports, and handles automatic IP/CIDR and ASN blocklists via a cron job.
- **Brute-force Protection**: Fail2Ban pre-configured for SSH and Nginx.

## Prerequisites

- A VPS running Ubuntu 22.04 or 24.04.
- A domain name with an A-record pointing to your server's IP address.
- Ansible installed on your local machine.

## Quick Start

1. **Configure Variables**
   Edit `vars.yml` with your specific details:
   - `ssh_public_key` (Your ED25519 or RSA public key)
   - `domain` (Your configured domain name)
   - `certbot_email` (For Let's Encrypt expiration notifications)

2. **Set up the Inventory**
   Open `inventory.yml`. For the **first run**, comment out the key-based authentication block and uncomment the root password block, filling in your server's IP and root password provided by your hosting company.

3. **Deploy**
   Run the full playbook:
   ```bash
   ansible-playbook playbook.yml
   ```

4. **Switch to Key Authentication**
   After the first successful run, update `inventory.yml`:
   - Comment out the root password block.
   - Uncomment the `deploy` user and key-based authentication block.
   
   Subsequent playbook runs will authenticate securely using your SSH key on the new port.

## Accessing the Panel

The 3X-UI management panel is strictly bound to `127.0.0.1` and protected by the firewall. To access it, establish an SSH tunnel:

```bash
ssh -L 2053:127.0.0.1:2053 deploy@<your_server_ip> -p 22222
```

Then open `http://localhost:2053` in your browser. Default credentials are `admin` / `admin` (change these immediately in the panel settings).

## Configuring the VPN

1. In the 3X-UI panel, go to **Inbounds** -> **Add Inbound**.
2. Select **vless**.
3. Set Listen IP to `127.0.0.1` and Port to the `xray_grpc_port` defined in your `vars.yml` (default `2054`).
4. Under Transmission, select **grpc**. Set the Service Name to `grpc`.
5. Ensure TLS is set to **None** (Nginx handles the TLS encryption, so double TLS is not needed).

## Adding Other Services

If you want to host other web applications on the same server, you can proxy them safely through Nginx without opening extra firewall ports to the public internet.

Add your backend service in `vars.yml`:
```yaml
nginx_backends:
  - { path: "myapp", port: 8080 }
```
Then run only the Nginx tasks:
```bash
ansible-playbook playbook.yml --tags nginx
```

For non-HTTP services that require direct external access, add them to `extra_open_ports` in `vars.yml` and run:
```bash
ansible-playbook playbook.yml --tags firewall
```
