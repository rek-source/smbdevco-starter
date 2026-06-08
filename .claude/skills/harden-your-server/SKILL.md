---
name: harden-your-server
description: Use immediately after first SSH access to a new VPS — before building anything. Creates a sudo user, locks down SSH, moves it off port 22, enables fail2ban and ufw, and confirms the database is not publicly exposed.
---

## When to use this skill

The moment you can reach the new server via SSH, run this skill. Do not install Node, Postgres, or any application code on an unhardened box. A fresh VPS is set up to be convenient — which means it is set up to be attacked. This skill closes the obvious doors before we build anything worth protecting.

This will take about 20 minutes. The owner needs to stay present — we'll need their confirmation at one point before we disable root login.

---

## The rule you must state up front

Tell the owner:

> "Before we build anything on this server, we're going to lock it down. Right now the server accepts logins from anyone on the internet who knows the root password. We're going to fix that — create you a personal login, move the door to a different address, and put a lock on it. One important thing: keep this window open the whole time. I'll tell you when it's safe to close it."

**Critical:** Keep the current SSH session open until you have verified the new sudo user can log in. Closing it before that test is done can lock you out permanently.

---

## Step 1 — Log in as root and create your sudo user

You should already be logged in as root. Run:

```bash
adduser deploy
```

The server will ask for a password. Choose a strong one (at least 16 characters, random is best). Write it down somewhere safe — a password manager like Bitwarden is ideal. It will also ask for some optional info (Full Name, Room Number, etc.) — just press Enter through all of those.

Now give that user admin rights:

```bash
usermod -aG sudo deploy
```

Tell the owner: "We now have a personal account on the server called `deploy`. Think of root as the master key that opens everything — we're going to stop using it. Your `deploy` account is safer because it has to ask permission before doing anything serious."

## Step 2 — Copy your SSH key to the new user

From your local machine (not the server), run:

```bash
ssh-copy-id deploy@<server-ip>
```

If `ssh-copy-id` isn't available, manually copy the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Then on the server, as root:

```bash
mkdir -p /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
# paste the public key into the next command between the quotes
echo "PASTE_PUBLIC_KEY_HERE" >> /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
chown -R deploy:deploy /home/deploy/.ssh
```

## Step 3 — Test the new login (DO NOT SKIP THIS)

Open a **second terminal window** and try:

```bash
ssh deploy@<server-ip>
```

It should log you in without asking for a password (the key handles it). Once you're in, confirm you can run sudo:

```bash
sudo whoami
```

It should say `root`.

Tell the owner:

> "Your personal account works and has admin rights. Now I'm going to close the root door. Keep both windows open until I say we're done."

Do not proceed until this test passes.

## Step 4 — Harden the SSH configuration

On the server, as the `deploy` user with sudo:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
sudo nano /etc/ssh/sshd_config
```

Find and set these lines (add them if they're missing, change them if they exist):

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
```

Save the file (`Ctrl+O`, Enter, `Ctrl+X` to exit nano).

Restart SSH:

```bash
sudo systemctl restart sshd
```

**Do not close the current session yet.**

## Step 5 — Test the new SSH port

From your local machine, in the second terminal window:

```bash
ssh -p 2222 deploy@<server-ip>
```

It should connect. If it does, you have confirmed SSH works on port 2222 with the new user. You can now close the old session.

Update your SSH config on your local machine so you don't have to type `-p 2222` every time:

```
# add to ~/.ssh/config
Host myserver
    HostName <server-ip>
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

After that, `ssh myserver` is all you need.

## Step 6 — Enable the firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp comment 'SSH'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw enable
sudo ufw status verbose
```

The output should show ports 2222, 80, and 443 open, everything else blocked.

## Step 7 — Install and enable fail2ban

fail2ban watches your SSH port and automatically bans IPs that fail login too many times:

```bash
sudo apt update && sudo apt install -y fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status
```

You should see `Status` with a `sshd` jail listed.

## Step 8 — Confirm Postgres and Redis bind to localhost only

If Postgres or Redis are installed, confirm they are NOT listening on a public interface.

For Postgres:

```bash
sudo grep -i "^listen_addresses" /etc/postgresql/*/main/postgresql.conf 2>/dev/null || echo "not installed yet"
```

It should show `listen_addresses = 'localhost'`. If it shows `'*'` or an external IP, fix it:

```bash
sudo sed -i "s/listen_addresses = '\*'/listen_addresses = 'localhost'/" /etc/postgresql/*/main/postgresql.conf
sudo systemctl restart postgresql
```

For Redis:

```bash
sudo grep -i "^bind" /etc/redis/redis.conf 2>/dev/null || echo "not installed yet"
```

It should show `bind 127.0.0.1`. If it shows `0.0.0.0`, fix it:

```bash
sudo sed -i "s/^bind 0.0.0.0/bind 127.0.0.1/" /etc/redis/redis.conf
sudo systemctl restart redis
```

Tell the owner: "Your database will only talk to programs running on this same server. It's invisible to the rest of the internet — that's exactly what we want."

---

## Proof checklist

Walk the owner through confirming each of these:

- [ ] `ssh -p 2222 deploy@<server-ip>` connects without a password prompt
- [ ] `ssh root@<server-ip>` is refused (connection refused or permission denied)
- [ ] `sudo ufw status verbose` shows only ports 2222, 80, 443 open
- [ ] `sudo fail2ban-client status` shows the sshd jail active
- [ ] Postgres `listen_addresses = 'localhost'` (or not yet installed)
- [ ] Redis `bind 127.0.0.1` (or not yet installed)

---

## Common mistakes

**Closing the original session before testing the new login.** This is how people get locked out. Always test in a second window first.

**Forgetting to update the local SSH config.** Without the `~/.ssh/config` entry, every future SSH command needs `-p 2222`. Add it now while you remember.

**Firewall enabled before adding the SSH port rule.** If you run `ufw enable` before `ufw allow 2222/tcp`, you lock yourself out. The steps above are ordered correctly — follow them in order.

**Postgres or Redis already exposed.** On a fresh VPS from most providers, the DB isn't installed yet, so this check is quick. If it is installed and listening on `0.0.0.0`, treat it as an emergency — fix it before doing anything else.

---

## The win

Tell the owner:

> "Your server is hardened. Root login is disabled, SSH is on a non-standard port, the firewall blocks everything except web traffic and your key-based SSH, and your database is invisible to the public internet. We've closed every door an attacker tries first. Now we can actually build something — and it'll be built on a solid foundation you own."

Log this in `CaptainsLog.md`: hardening complete, date, SSH port used, server IP.
