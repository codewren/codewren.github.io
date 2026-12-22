# Change Ubuntu Hostname Permanently

## Use Case

You cloned an Ubuntu VM (or reinstalled a home-lab box) and it still calls itself `ubuntu` or the old machine name. You want to rename it to `lab-web01` so that:

- the shell prompt shows the right machine when you SSH in,
- other machines on the LAN can tell it apart,
- the new name **survives a reboot** (the cloud-init case below is the usual reason it doesn't).

Applies to Ubuntu 20.04 / 22.04 / 24.04, server or desktop. All steps are done over SSH.

> **Hostname rules:** lowercase letters, digits and `-` only, up to 63 characters, can't start or end with `-`. No underscores or spaces.

---

## Step 1. Check the current name

```bash
hostnamectl
```

Look at the `Static hostname:` line. That's the name stored in `/etc/hostname` and used at boot.

---

## Step 2. Set the new hostname

```bash
sudo hostnamectl set-hostname lab-web01
```

This one command does two things:

- writes `lab-web01` into `/etc/hostname` (this is what makes it permanent),
- changes the running hostname straight away, so you don't need to reboot.

Confirm:

```bash
hostnamectl
cat /etc/hostname
```

> Your current shell prompt still shows the old name. That's only the prompt; it picks up the new name the next time you log in or run `exec bash`.

---

## Step 3. Update `/etc/hosts`

`hostnamectl` doesn't touch `/etc/hosts`. If the old name is still listed there, `sudo` will pause for a few seconds on every run and print `sudo: unable to resolve host lab-web01`.

```bash
sudo nano /etc/hosts
```

Find the line with the old name (usually `127.0.1.1`) and change it:

```
127.0.0.1   localhost
127.0.1.1   lab-web01
```

If the server has a static LAN IP and you want local tools to resolve its own name to that IP, you can add the IP and the FQDN too:

```
192.168.1.50  lab-web01.home.lan  lab-web01
```

Or do the same edit with a one-liner (replace `oldname`):

```bash
sudo sed -i 's/\boldname\b/lab-web01/g' /etc/hosts
```

---

## Step 4. Stop cloud-init from reverting it (servers / cloud VMs)

On Ubuntu Server and cloud images, **cloud-init** can reset the hostname at every boot. If the old name comes back after a reboot, this is why.

Check whether cloud-init is installed:

```bash
ls /etc/cloud/cloud.cfg 2>/dev/null && echo "cloud-init present"
```

If it is, add a drop-in config so it keeps your hostname:

```bash
echo "preserve_hostname: true" | sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
```

> Putting it in its own file under `cloud.cfg.d/` is safer than editing `/etc/cloud/cloud.cfg`, because package upgrades can overwrite `cloud.cfg`.

---

## Step 5. Reboot and verify

```bash
sudo reboot
```

SSH back in and check:

```bash
hostname          # lab-web01
hostnamectl       # Static hostname: lab-web01
sudo true         # no "unable to resolve host" warning
```

If all three look right, the change is permanent.

---

## Optional: Pretty name

`hostnamectl` also supports a free-form "pretty" name that desktop UIs show (spaces and capitals allowed). The real hostname stays unchanged:

```bash
sudo hostnamectl set-hostname "Lab Web Server 01" --pretty
```

---

## Special Case: WSL Ubuntu

In WSL, `hostnamectl` doesn't stick because WSL regenerates the hostname (from the Windows computer name) and `/etc/hosts` each time the distro starts. Set it in `/etc/wsl.conf` instead:

```bash
sudo nano /etc/wsl.conf
```

```ini
[network]
hostname = lab-wsl01
generateHosts = false
```

Then fix `/etc/hosts` by hand as in Step 3, and restart the distro from Windows PowerShell:

```powershell
wsl --shutdown
```

Open Ubuntu again and run `hostname` to confirm.

---

## Troubleshooting

| Symptom                               | Cause                                 | Fix                                                                                                                                                                                 |
| ------------------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sudo: unable to resolve host ...`  | `/etc/hosts` still has the old name | Step 3                                                                                                                                                                              |
| Old name back after reboot            | cloud-init resets it                  | Step 4                                                                                                                                                                              |
| Prompt still shows old name           | Shell started before the change       | Log out and back in, or `exec bash`                                                                                                                                               |
| Other LAN machines still see old name | Router DHCP lease / DNS cache         | The router usually learns the new name only when the DHCP lease renews. Reboot the server (or release the lease in the router's admin page), then clear the DNS cache on the client |
| WSL name reverts                      | WSL regenerates the hostname          | Use `/etc/wsl.conf` (see WSL section)                                                                                                                                             |
