# 🔑 How to Fix Google OAuth Redirects for n8n in a Proxmox LXC
README.md
# n8n OAuth Fix for Proxmox LXC (Google OAuth / Gmail Trigger)

## 🚨 Problem
Google requires `localhost` in redirect URIs. But n8n runs in a Proxmox LXC, so your browser’s `localhost` ≠ the container. Without a bridge you’ll see:
- `Error 400: redirect_uri_mismatch`, or
- `ERR_CONNECTION_REFUSED`.

## ✅ The Idea
1) Make n8n **advertise** a localhost URL (we’ll use `http://localhost:8089/…`).  
2) Make Google **allow** that exact URL.  
3) Create a **local SSH tunnel** on your PC so `localhost:8089` forwards to the LXC’s n8n (`:5678`).  
4) Click “Sign in with Google” and win.

---

## 1) Edit the n8n systemd service (inside the LXC)
File: `/etc/systemd/system/n8n.service`

Add (or update) these lines under `[Service]`:

```ini
Environment="N8N_HOST=0.0.0.0"
Environment="N8N_PORT=5678"
Environment="N8N_PROTOCOL=http"

# 👇 CRITICAL: hard-code what n8n advertises to Google
Environment="WEBHOOK_URL=http://localhost:8089/"
Environment="WEBHOOK_TUNNEL_URL=http://localhost:8089/"
Environment="N8N_EDITOR_BASE_URL=http://localhost:8089/"


Reload + restart:

systemctl daemon-reload
systemctl restart n8n


Verify n8n shows the right redirect (open your Google credential in n8n):

OAuth Redirect URL: http://localhost:8089/rest/oauth2-credential/callback

2) Update Google Cloud Console

APIs & Services → Credentials → your OAuth client → Authorized redirect URIs

Add exactly:

http://localhost:8089/rest/oauth2-credential/callback


(Must match character-for-character. Don’t mix localhost and 127.0.0.1. No trailing slash.)

3) Start the SSH tunnel on your PC (not in the LXC)

PowerShell:

ssh -vvv -N -L 127.0.0.1:8089:127.0.0.1:5678 -L [::1]:8089:127.0.0.1:5678 root@<LXC_IP>


Keep this window open while authenticating.

Verify the listener:

Test-NetConnection -ComputerName localhost -Port 8089


Expect: TcpTestSucceeded : True

(If 8089 is taken, pick 8090 and change it in all three places: service envs, Google redirect, and tunnel.)

4) Connect in n8n

In n8n → Credentials → Google → Sign in with Google.

The browser hits http://localhost:8089/rest/oauth2-credential/callback → tunnel → LXC :5678 → success.

Credential should show Connected. You can close the tunnel after initial auth; refresh tokens work without it.

🧰 Troubleshooting (90-second checklist)

Redirect mismatch? The URL in n8n’s credential must match the one in Google Console exactly.

ERR_CONNECTION_REFUSED? Tunnel isn’t running on your PC. Start it and verify Test-NetConnection localhost 8089.

Using the wrong place for the tunnel? It belongs on your PC (where the browser runs), not in the LXC.

IPv6 weirdness? The command above binds both 127.0.0.1 and ::1.

Still stuck? Try a different local port (8090) and update service envs + Google + tunnel to match.

🧩 Why this works

Google allows http://localhost for OAuth on dev apps, but not private LAN IPs.

n8n builds its callback from WEBHOOK_URL. We force it to localhost:8089 so it prints the right link.

The SSH tunnel makes your PC’s localhost:8089 reach the container’s :5678.

Reusable AI Prompt
I run n8n in a Proxmox LXC. Help me set up Google OAuth by:
- Editing /etc/systemd/system/n8n.service to set WEBHOOK_URL/N8N_EDITOR_BASE_URL to http://localhost:8089/
- Restarting n8n
- Adding http://localhost:8089/rest/oauth2-credential/callback to Google OAuth Authorized redirect URIs
- Starting an SSH tunnel on my PC:
  ssh -vvv -N -L 127.0.0.1:8089:127.0.0.1:5678 -L [::1]:8089:127.0.0.1:5678 root@<LXC_IP>
- Verifying and connecting the credential
Include common pitfalls (wrong host, closed tunnel, port mismatch).


Powershell

---

## Push these files

```powershell
git add .gitignore README.md
git commit -m "Docs: add hard-coded localhost:8089 OAuth fix for n8n LXC"
git push
