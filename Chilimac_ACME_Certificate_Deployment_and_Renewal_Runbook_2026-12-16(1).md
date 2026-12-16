# Let's Encrypt Certificate Lifecycle and Deployment Runbook

**Infrastructure:** chilimac.org home lab  
**Owner:** Danny Brigance  
**Implementation:** December 15–16, 2026 (CST, UTC−06:00)  
**Revision:** 1.1 — implementation baseline with custom SSH port redacted, December 16, 2026  
**Status:** Initial deployment and same-certificate automation tests passed; first unattended renewal remains to be observed.

> **Purpose:** A reproducible reference for rebuilding, operating, validating, and troubleshooting the certificate infrastructure. This is not just a list of commands: it records the design decisions, why each component exists, actual results, and the limitations of what was tested.

## Contents

1. [Executive summary and scope](#1-executive-summary-and-scope)
2. [Architecture and inventory](#2-architecture-and-inventory)
3. [Certificate baseline and security model](#3-certificate-baseline-and-security-model)
4. [OPNsense central ACME service](#4-opnsense-central-acme-service)
5. [Common Linux deployment framework](#5-common-linux-deployment-framework)
6. [Proxmox Backup Server](#6-proxmox-backup-server)
7. [Proxmox VE hosts](#7-proxmox-ve-hosts)
8. [TrueNAS native ACME](#8-truenas-native-acme)
9. [Automation configuration and end-to-end testing](#9-automation-configuration-and-end-to-end-testing)
10. [Ongoing renewal and operational verification](#10-ongoing-renewal-and-operational-verification)
11. [Failure handling and recovery](#11-failure-handling-and-recovery)
12. [Troubleshooting history](#12-troubleshooting-history)
13. [Security, backups, and outstanding work](#13-security-backups-and-outstanding-work)
14. [Completion checklist and evidence](#14-completion-checklist-and-evidence)
15. [Appendix A: PBS installer source](#appendix-a-pbs-installer-source)
16. [Appendix B: PVE installer source](#appendix-b-pve-installer-source)
17. [Appendix C: TrueNAS HE authenticator source](#appendix-c-truenas-he-authenticator-source)

---

## 1. Executive summary and scope

**Documentation convention:** The actual SSH port is intentionally omitted. Wherever this runbook says "custom SSH port" or `<CUSTOM_SSH_PORT>`, substitute the configured numeric SSH port for the target. The HTTPS management ports are unchanged.

The project replaces manual certificate copying and expired certificates with two deliberately different models:

- **OPNsense** obtains and renews one trusted Let's Encrypt wildcard certificate using Hurricane Electric (HE) DNS-01. It distributes the full certificate chain and matching private key to PBS and both independent Proxmox VE hosts. Each target validates and activates the certificate with a narrowly authorized installer. OPNsense also has its own Web UI reload automation.
- **TrueNAS** obtains its own non-wildcard Let's Encrypt certificate using its built-in ACME lifecycle and a dedicated HE dynamic TXT record. Its private key stays on TrueNAS; OPNsense no longer sends its wildcard key there. Only the DNS authenticator is custom.
- **SIP/Asterisk / FreePBX** is outside the active central distribution scope. The separate SIP public certificate workflow was discontinued for this project; its self-signed certificate was acceptable to the owner. Do not re-enable the old SIP automations incidentally.

### Why this design?

| Decision | Rationale |
|---|---|
| Reuse the existing wildcard for the Linux targets | Centralizes issuance and DNS credentials; one certificate can cover the selected single-label hosts. No need for one ACME account and DNS challenge per target. |
| DNS-01 challenge | The certificate endpoints are infrastructure management services; DNS validation does not require opening their management HTTPS ports to the public Internet. A wildcard requires DNS validation. |
| Fullchain instead of leaf-only | Corrects the pre-existing leaf-only deployments on both PVE nodes and provides the issuer chain to clients. |
| Two explicit automations per Linux host | Separate upload from privileged activation; logs show which phase succeeds or fails. |
| Unprivileged SFTP/SSH account plus exact sudo command | Avoid direct root login for routine certificate distribution and prohibit the account from requesting force/check modes or arbitrary privileged commands. |
| Native PVE certificate manager | Respects pmxcfs, Proxmox's certificate lock, and platform-managed custom certificate paths. |
| Native TrueNAS ACME | Avoids modifying read-only appliance OS files or maintaining a separate privileged installation script; middleware manages attachment and renewal. A dedicated credential and dedicated private key reduce the shared-key exposure. |
| Idempotent installers | Re-running the automation with unchanged, trusted, live certificate should not rewrite certificates, replace backups, or restart/reload the proxy. |
| Validate live TLS, not only files | A correct PEM on disk is insufficient if a running service presents something else or the client cannot verify the served chain. |

**Evidence convention:** **Verified** means observed in the December installation session (commands/logs/GUI). **Configured** means settings were recorded or observed, but not necessarily exercised by a future scheduled renewal. **Recommended** means a maintenance or recovery procedure, not a change already performed. A first real renewal, simulated corruption/rollback, and restoration following a catastrophic failure have not been tested.

## 2. Architecture and inventory

```mermaid
flowchart LR
    HE["Hurricane Electric DNS<br/>chilimac.org"]
    LE["Let's Encrypt<br/>production ACME"]
    FW["OPNsense / condo<br/>192.168.48.254<br/>Wildcard issuer + distributor"]
    P["PBS<br/>192.168.48.123:8007"]
    V1["proxmox<br/>192.168.48.243:8006"]
    V2["pve<br/>192.168.48.230:8006"]
    TN["TrueNAS<br/>192.168.48.246:443<br/>Native ACME"]
    FW -->|"DNS-01: _acme-challenge.chilimac.org"| HE
    FW <-->|"ACME order / fullchain"| LE
    FW -->|"SSH/SFTP custom SSH port + sudo installer"| P
    FW -->|"SSH/SFTP custom SSH port + sudo installer"| V1
    FW -->|"SSH/SFTP custom SSH port + sudo installer"| V2
    TN -->|"DNS-01: _acme-challenge.truenas.chilimac.org"| HE
    TN <-->|"Dedicated ACME order"| LE
    FW -.->|"No wildcard transfer"| TN
```

Text equivalent (for Markdown renderers without Mermaid): OPNsense talks outbound to HE and Let's Encrypt, then pushes wildcard PEM files to three Linux systems over the custom SSH port. TrueNAS talks directly to HE and Let's Encrypt and maintains its own certificate; there is no continuing OPNsense-to-TrueNAS certificate transfer.

| Host / FQDN | LAN IP | Product observed | HTTPS | SSH | Lifecycle |
|---|---|---|---:|---:|---|
| condo.chilimac.org | 192.168.48.254 | OPNsense 26.1 family; os-acme-client 4.17; acme.sh 3.1.6 | Existing configured Web UI port (verify locally) | Existing | Central wildcard ACME |
| pbs.chilimac.org | 192.168.48.123 | PBS 4.2.14, Debian Trixie | 8007 | Custom SSH port | Central SFTP + PBS installer |
| proxmox.chilimac.org | 192.168.48.243 | PVE 9.2.28, kernel 7.0.14-29-pve | 8006 | Custom SSH port | Central SFTP + PVE installer |
| pve.chilimac.org | 192.168.48.230 | PVE 9.2.30, kernel 7.0.14-30-pve | 8006 | Custom SSH port | Central SFTP + PVE installer |
| truenas.chilimac.org | 192.168.48.246 | SCALE 25.04.2.6, kernel 6.12.15-production+truenas | 443 | Custom SSH port (not used for ACME) | Native ACME + HE shell authenticator |

Both PVE nodes are standalone: `pvecm status` reports no Corosync configuration. This is expected; `pve-cluster.service` is still active because it provides pmxcfs. They are not members of a shared PVE cluster. Do not make cluster-level certificate changes in this workflow.

### Lifecycle sequence

```mermaid
sequenceDiagram
    participant C as OPNsense ACME
    participant D as HE DNS
    participant L as Let's Encrypt
    participant S as Linux target staging
    participant I as Root installer
    participant P as HTTPS proxy
    C->>D: Set DNS-01 challenge TXT
    C->>L: Request certificate, complete validation
    L-->>C: Signed certificate and chain
    C->>S: SFTP certificate, fullchain, chain, key
    C->>I: SSH restricted account / exact sudo command
    I->>S: Copy validated snapshot as deployment user
    I->>I: Verify hostname, trust, dates, matching key
    alt Already current and live TLS correct
        I-->>C: Success (no rewrite or reload)
    else Changed or activation required
        I->>I: Preserve previous certificate and key
        I->>P: Install and activate
        I->>P: Verify live TLS fingerprint and API response
        alt Verification passes
            I-->>C: Success
        else Activation fails
            I->>P: Restore previous pair and activate
            I-->>C: Failure; inspect logs
        end
    end
```

## 3. Certificate baseline and security model

### 3.1 Wildcard as installed on PBS and both PVE hosts

| Property | Value observed on Dec 15–16 |
|---|---|
| Subject | CN=chilimac.org |
| SANs | DNS:*.chilimac.org, DNS:chilimac.org |
| Issuer | C=US, O=Let's Encrypt, CN=YR1 |
| Key | RSA 4096-bit |
| Valid from (UTC) | 2026-11-22 20:56:58 |
| Valid until (UTC) | 2027-02-20 20:56:57 |
| SHA-256 fingerprint | `23:F9:6E:CA:AD:28:1B:A6:BD:81:AF:2E:A0:2E:93:69:D8:6A:D9:D3:81:FB:31:19:15:08:7C:0D:3A:58:D3:40` |
| SHA-256 of DER SPKI | `6a1ba6567ba5ebdbfbe93b98013c1e507e49b9f785bdd0b7efb761691dfc4baa` |
| Fullchain | 6013 bytes, 3 PEM certificate blocks |
| Leaf / CA bundle / key sizes | 2143 / 3870 / 3243 bytes |

These fingerprints and sizes identify the certificate generation seen during deployment only. They must not be hardcoded as expected values after renewal. The installer derives the new fingerprint from the staged certificate. Wildcard SAN covers the individual hosts shown, not arbitrary nested subdomains.

The prior expired certificate on TrueNAS and both PVE nodes had fingerprint `AA:D8:4D:92:CF:39:EA:F2:99:76:99:71:EA:E6:73:33:A9:E4:03:E2:5C:98:E4:8C:EF:EF:D3:7F:F5:0F:AB:FD` and was valid 2026-09-13 04:04:43 through 2026-12-12 04:04:42 UTC. PVE had only the leaf certificate on disk and on the wire. PBS already had the current November certificate before this project.

A certificate fingerprint hashes the certificate, not the private key. For key matching, hash the **same public-key encoding**, as in Section 5.5. The earlier public-key hash `72cd126a8b15f16cf98808a4be22b694c790742bd9bd574c96472a2d4a4448a4` was derived from a PEM public-key representation, not the DER SPKI above; differing encodings are not evidence of a key mismatch.

### 3.2 Dedicated TrueNAS certificate

| Property | Value observed |
|---|---|
| Certificate name / ID | truenas-letsencrypt / 11 |
| Subject / SAN | CN=truenas.chilimac.org; DNS:truenas.chilimac.org only |
| Issuer | Let's Encrypt YR1 (production) |
| Valid from (UTC) | 2026-12-15 23:34:34 |
| Valid until (UTC) | 2027-03-15 23:34:33 |
| SHA-256 fingerprint | `EB:C9:D9:4B:9F:7D:EF:51:3B:BD:35:17:C5:75:6D:F1:04:80:F2:64:2F:06:73:28:0C:D7:AD:2F:B6:AA:F4:C8` |
| SHA-256 DER SPKI | `7b178a88f74ff60347601f09cd3c025de2bd2551f4aa24ffa5f77705a5652034` |
| Key | RSA 4096-bit, generated locally in TrueNAS CSR workflow |
| Renewal threshold | 30 days |

### 3.3 Trust boundaries

- HE DNS update credentials are secrets. Use separate per-record passwords. Never paste credentials into terminal command history, logs, support chats, or this runbook.
- The wildcard private key is shared across the firewall and three intended Linux systems. A compromise of any copy can affect all names covered by that key. The TrueNAS-native design removes one additional copy. Consider per-host keys in the future when the risk warrants greater complexity.
- The OPNsense SSH client key is shared between the three distribution targets; its **public** key is recorded below for reference. Never export or paste the private counterpart.
- Host keys authenticate the server; the authorized key authenticates OPNsense. These are different identities. Verify the fingerprint on the target console before trusting/pinning its public host key. Do not indiscriminately remove known-hosts entries or disable strict host-key checks to fix a mismatch.
- Trust the CA and requested hostname for HTTPS; a recorded certificate fingerprint is a useful generation check, not a permanent pin. Avoid pinning a rotating wildcard in clients unless explicitly required and managed.
- This service account is restricted but not chroot/SFTP-only in the final Linux setup. General unprivileged shell commands from the allowed source can run. Sudo permits only the installer without arguments; that installer and its dependencies are therefore part of the privileged trust boundary.

## 4. OPNsense central ACME service

### 4.1 Configuration baseline

Use the GUI (Services → ACME Client). Names below are the recorded deployment names; exact labels can differ in later plugin versions. Preserve existing account and certificate objects rather than re-registering for every renewal.

| Configuration | Value |
|---|---|
| Main application enabled | Yes |
| Automatic renewal enabled | Yes |
| ACME plugin / acme.sh | 4.17 / 3.1.6 |
| Account | chilimac domain |
| Certificate name / CN | chilimac.org |
| Alternative names | *.chilimac.org (and apex in the resulting cert) |
| Challenge type | chilimac-he-ddns (DNS-01, Hurricane Electric DDNS) |
| Renewal interval | 60 days |
| Key length | RSA 4096 |
| DNS alias mode | No |
| OCSP must-staple | Disabled |
| Certificate profile | Default/blank |
| HAProxy integration | Not used |
| Local HTTP / TLS-ALPN ports | 43580 / 43581 (not the DNS challenge transport) |
| Automation timeout | 600 seconds |
| Log level | Normal |

HE: manage the dynamic TXT record `_acme-challenge.chilimac.org` and use the associated record credential in existing OPNsense challenge configuration. This runbook intentionally does not reproduce the password. TrueNAS uses another record and another password; changing one must not disrupt the other.

Source certificate object ID as observed: `67d9b048e15cd2.25382077`.

```sh
# OPNsense shell -- read-only inspection
pkg info os-acme-client
acme.sh --version
ls -ld /var/etc/acme-client/certs/67d9b048e15cd2.25382077
ls -l /var/etc/acme-client/certs/67d9b048e15cd2.25382077
openssl x509 -in /var/etc/acme-client/certs/67d9b048e15cd2.25382077/fullchain.pem \
    -noout -subject -issuer -dates -fingerprint -sha256 -ext subjectAltName
```

OPNsense stores the certificate material below:

- `/var/etc/acme-client/certs/67d9b048e15cd2.25382077/cert.pem`
- `/var/etc/acme-client/certs/67d9b048e15cd2.25382077/chain.pem`
- `/var/etc/acme-client/certs/67d9b048e15cd2.25382077/fullchain.pem`
- `/var/etc/acme-client/keys/67d9b048e15cd2.25382077/private.key`

IDs can change when objects are recreated. Do not edit generated certificates or change ownership of plugin-managed stores. OPNsense is FreeBSD; examples intended for Linux target hosts use Bash and GNU tools, so do not paste them into the firewall's default shell without adapting them.

### 4.2 Retired SIP automation

The separate SIP certificate object (directory ID `6b044b563102f3.46144153`) and former `FreePBX Certificate SFTP` / `sip_certificate_install` workflow were disabled/removed from the active plan. No further issuance for SIP is needed for this scope. TrueNAS's temporary SFTP automation was also removed both from the certificate assignments and inventory; the owner explicitly confirmed it.

### 4.3 Daily renewal scheduler — verified

The active ACME cron entry is **nobody's** crontab, not root's. This was the final scheduler check on December 16.

```sh
crontab -u nobody -l
service cron status
grep -A 10 '^\[cron-auto-renew\]' \
    /usr/local/opnsense/service/conf/actions.d/actions_acmeclient.conf
```

Observed:

```text
# Origin/Description: AcmeClient/AcmeClient Cronjob for Certificate AutoRenewal
0  0  *  *  *  /usr/local/sbin/configctl -d -- acmeclient cron-auto-renew
```

The installed configd action:

```ini
[cron-auto-renew]
command:/usr/sbin/daemon -f /usr/local/opnsense/scripts/OPNsense/AcmeClient/lecert.php --mode issue --all --cron
parameters:
type:script
message:cronjob running to sign or renew certificates
description:Renew ACME certificates
```

The job checks eligibility at midnight local time. It is not an instruction to issue a new certificate every midnight. Cron was running (PID 48698 on Dec 16). Root's crontab and /etc/crontab did not contain this job; /usr/local/etc/cron.d was absent. No manual cron entry is needed.

Given the November 22 issuance and the configured 60-day interval, the anticipated next eligible renewal is around **January 21–22, 2027**, subject to plugin calculation and schedule. Treat this as an estimate, not an appointment or a guarantee. The actual first automated renewal has not occurred in the recorded session.

## 5. Common Linux deployment framework

Run commands in Sections 5–7 as root **on the named target**, not on the firewall or the other host. Check `hostname -f` each time. For long operations use `tmux` or `screen` when available. Keep a separate existing admin SSH session/console open before changing sshd.

### 5.1 Preflight

```bash
date
hostname -f
ip -br -4 addr
ip route show default
systemctl is-active ssh.service
ss -lntp | grep sshd
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
cat /etc/ssh/ssh_host_ed25519_key.pub  # Public key only
getent passwd acme-deploy
getent group acme-deploy
command -v sudo
systemctl --failed
```

Verify target IP and hostname match inventory, SSH runs on the custom SSH port, and the intended certificate proxy is active. Check for an existing deployment account and artifacts before creating anything. Do not blindly overwrite an existing setup.

If sudo is absent, ensure the repository trust is good first:

```bash
apt-get update -o APT::Update::Error-Mode=any
apt-get install --no-install-recommends sudo
sudo --version | head -n 1
visudo -c
```

PVE had sudo 1.9.16p2-3+deb13u5 installed by this process. See Section 12 for the keyring repair on proxmox and NUT sudoers permission fix on pve. A general package upgrade or reboot is not part of this certificate change.

### 5.2 Create account and directories (fresh system only)

```bash
useradd --system --user-group --create-home \
    --home-dir /var/lib/acme-deploy --shell /bin/bash \
    --comment "OPNsense ACME Certificate Deployment" acme-deploy
passwd -l acme-deploy
chmod 0700 /var/lib/acme-deploy
install -d -o acme-deploy -g acme-deploy -m 0700 \
    /var/lib/acme-deploy/.ssh /var/lib/acme-deploy/incoming
install -d -o root -g root -m 0700 /var/backups/acme-certs
install -d -o root -g root -m 0755 /etc/ssh/authorized_keys
```

| Host | Account UID:GID | Directory | Ownership / mode |
|---|---|---|---|
| PBS | 999:990 | /var/lib/acme-deploy, .ssh, incoming | acme-deploy:acme-deploy 0700 |
| proxmox | 999:996 | same | same |
| pve | 999:990 | same | same |
| All three | — | /var/backups/acme-certs | root:root 0700 |
| All three | — | /usr/local/sbin/install-acme-cert | root:root 0750 |
| All three | — | /etc/ssh/authorized_keys | root:root 0755 |

Numeric UID/GID need not be identical across machines; local names and permissions matter. Verify `id acme-deploy` shows only its primary group; `passwd -S acme-deploy` shows L. Locking the password does not prohibit successful public-key authentication with the installed PAM/sshd configuration.

### 5.3 Restrict SSH

Public key from OPNsense (verified at targets):

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICpoVWSyfpPugKY5DJcN2VF3u/Mz1xGJS3Ze8Uqsr5j9 root@condo.chilimac.org
```

Fingerprint: `SHA256:v6NjuSPuErRojWBaEFoYTGCokn14juSJU0QqenGHA3I`.

Write the root-controlled authorized key and account-specific sshd drop-in. These exact settings were verified on the PVE nodes; PBS was migrated from its initial SFTP-only arrangement to the command-capable deployment model.

```bash
cat > /etc/ssh/authorized_keys/acme-deploy <<'KEY'
restrict,from="192.168.48.254" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICpoVWSyfpPugKY5DJcN2VF3u/Mz1xGJS3Ze8Uqsr5j9 root@condo.chilimac.org
KEY
chown root:root /etc/ssh/authorized_keys/acme-deploy
chmod 0644 /etc/ssh/authorized_keys/acme-deploy
cat > /etc/ssh/sshd_config.d/90-acme-deploy.conf <<'SSH'
# Restricted account for OPNsense ACME certificate deployment.
Match User acme-deploy
    AuthorizedKeysFile /etc/ssh/authorized_keys/%u
    AuthenticationMethods publickey
    PubkeyAuthentication yes
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    PermitTTY no
    DisableForwarding yes
    PermitUserRC no
Match all
SSH
chown root:root /etc/ssh/sshd_config.d/90-acme-deploy.conf
chmod 0644 /etc/ssh/sshd_config.d/90-acme-deploy.conf
sshd -t
sshd -T -C user=acme-deploy,host=condo.chilimac.org,addr=192.168.48.254 |
    grep -E '^(port|authorizedkeysfile|authenticationmethods|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permittty|disableforwarding|permituserrc|forcecommand) '
# Only reload if configuration validation passes:
systemctl reload ssh.service
systemctl is-active ssh.service
ssh-keygen -lf /etc/ssh/authorized_keys/acme-deploy
```

Expected effective settings: custom SSH port, publickey yes, password and keyboard-interactive no, no TTY, no forwarding, no user rc, authorized keys in /etc/ssh/authorized_keys/%u, authenticationmethods publickey, forcecommand none. `restrict` and `from=` constrain use of the key. Keep `Match all` to terminate the match block before subsequent config. Do not set global port/password options for unrelated admin users.

The early PBS `command="internal-sftp"` / forced-SFTP arrangement did not permit the second SSH automation. In the final model, no forced command or chroot applies; OpenSSH's configured SFTP subsystem handles upload and the same account executes the limited sudo command. Validate `sshd -T` rather than assuming old match blocks are inactive.

### 5.4 Host identity pinning

At the firewall, use the GUI's appropriate SSH host-key verification workflow or maintain the plugin's known-hosts entry only after verifying console fingerprints. For a nondefault port, a known-hosts entry uses bracketed host/IP and port.

| Target | ED25519 host fingerprint observed |
|---|---|
| pbs | SHA256:uXERsCjgfNwdQTB37DzZWC3pAGe52XN3Xqs2Jb8V3Ug |
| proxmox | SHA256:PlzkfsYK9EV/fDVvcvWN3gU+tNxvBw4iHq8P+8y0P7M |
| pve | SHA256:IYMxR9g4iDYfZsDgAG9UA1abb6Gxm0H7j+U5mc+G/kA |

Observed public keys (not secrets; the custom port is represented by a placeholder):

```text
[192.168.48.123]:<CUSTOM_SSH_PORT> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA7I2unNf+KxcdiyV42PlGiPA9Fat8bnYPRaPbqQm1g9
[192.168.48.243]:<CUSTOM_SSH_PORT> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIC8maYpj4C9aIqUuvTbupF44oe+XWgPTD+nk5ICwjKBT
[192.168.48.230]:<CUSTOM_SSH_PORT> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKHKef2ZKEuC7V1O1bbF51/Z5Bpd+UbYxzQ2ejOnK1cv
```

Use the actual connection hostname if the automation addresses the server by FQDN. A key returned by a network scan alone is not proof of identity. During OPNsense Test Connection, an initial connection closed preauth and then a successful accepted public-key session were observed. Successful Test Connection validates connection/authentication, not actual upload, sudo, or certificate deployment.

### 5.5 Upload and validate staging

A single host's SFTP automation uploads this layout under `/var/lib/acme-deploy/incoming`:

```text
incoming/                         acme-deploy 0700
├── chilimac.org/
│   ├── cert.pem                 2143 bytes
│   └── ca.pem                   3870 bytes
├── chilimac.org.fullchain.pem    6013 bytes, 0644
└── chilimac.org.key              3243 bytes, 0600
```

Even when the leaf/CA filename fields in the GUI are blank, the plugin still uploaded those files in the nested directory. Nested directory mode on PVE was 0775 and leaf/CA files 0644 after upload. The parent is 0700; do not make it broadly accessible. Installer consumes the flat fullchain and key, not the nested leaf.

```bash
STAGING=/var/lib/acme-deploy/incoming
CERT="$STAGING/chilimac.org.fullchain.pem"
KEY="$STAGING/chilimac.org.key"
find "$STAGING" -maxdepth 2 -printf '%M %u:%g %s bytes %p\n'
openssl x509 -in "$CERT" -noout -subject -issuer -dates \
    -fingerprint -sha256 -ext subjectAltName
openssl verify -purpose sslserver -verify_hostname "$(hostname -f)" \
    -untrusted "$CERT" "$CERT"
openssl x509 -in "$CERT" -noout -checkend 86400
openssl pkey -in "$KEY" -check -noout
openssl x509 -in "$CERT" -pubkey -noout |
    openssl pkey -pubin -outform DER | sha256sum
openssl pkey -in "$KEY" -pubout -outform DER | sha256sum
grep -c '^-----BEGIN CERTIFICATE-----' "$CERT"
cat "$STAGING/chilimac.org/cert.pem" "$STAGING/chilimac.org/ca.pem" |
    cmp - "$CERT"
echo "Fullchain comparison: $?"
```

Expected on initial generation: openssl verify OK, key valid, both SPKI hashes equal to the wildcard SPKI in Section 3.1, 3 certificate blocks, fullchain comparison 0. No private key bytes need be printed. Test in the user's current shell or ensure pipeline failures are caught (`set -o pipefail` in Bash).

### 5.6 Install and validate the platform-specific script

**Do not mix the PBS installer and the PVE installer**, although their basename intentionally matches. The former manipulates PBS's proxy pair, the latter uses native PVE tools and a dynamically derived hostname restricted to the two configured nodes.

```bash
# After obtaining the correct approved source, store it root-only,
# then install it at the common pathname:
install -o root -g root -m 0750 /root/install-acme-cert \
    /usr/local/sbin/install-acme-cert
head -n 1 /usr/local/sbin/install-acme-cert | cat -A
od -An -tx1 -N2 /usr/local/sbin/install-acme-cert
bash -n /usr/local/sbin/install-acme-cert
stat -c '%A %a %U:%G %n' /usr/local/sbin/install-acme-cert
sha256sum /usr/local/sbin/install-acme-cert
/usr/local/sbin/install-acme-cert --check
echo "Validation exit status: $?"
```

Expected first line `#!/usr/bin/env bash$`, first two bytes 23 21, syntax check zero, owner root:root 0750. Validation-only operation should leave certificate inode/mtime, service status and previous backups unchanged. It can create/remove a temporary root-only work directory and take a lock; directory timestamps may change.

Manual privileged install:

```bash
/usr/local/sbin/install-acme-cert
echo "Deployment exit status: $?"
# Repeat to test idempotence:
/usr/local/sbin/install-acme-cert
echo "Idempotency exit status: $?"
```

Root can also use `--force` if deliberately testing reactivation of identical files. This is not a routine step; it can replace the previous backup with the current generation and reload or restart the proxy. Never grant this option to the automation account.

### 5.7 Grant narrow sudo only after local validation

```bash
cat > /etc/sudoers.d/acme-deploy <<'SUDO'
# Permit OPNsense ACME certificate deployment without arguments.
acme-deploy ALL=(root) NOPASSWD: /usr/local/sbin/install-acme-cert ""
SUDO
chown root:root /etc/sudoers.d/acme-deploy
chmod 0440 /etc/sudoers.d/acme-deploy
visudo -c
sudo -l -U acme-deploy
```

The trailing empty quoted argument string is intentional: it limits the rule to invocation with no arguments, rather than any arguments to the script.

```bash
runuser -u acme-deploy -- /usr/bin/sudo -n /usr/bin/id
echo "Unauthorized id: $?"
runuser -u acme-deploy -- /usr/bin/sudo -n /usr/local/sbin/install-acme-cert --force
echo "Unauthorized force: $?"
runuser -u acme-deploy -- /usr/bin/sudo -n /usr/local/sbin/install-acme-cert --check
echo "Unauthorized check: $?"
runuser -u acme-deploy -- /usr/bin/sudo -n /usr/local/sbin/install-acme-cert
echo "Authorized deployment: $?"
```

Expected first three exit 1, final exits 0 and reports current certificate, good live TLS/API, no reload. Check the result of `sudo -l -U acme-deploy`; extra permissive sudo rules are unacceptable.

### 5.8 Installer behavior and root-controlled snapshots

Both scripts take an exclusive flock on /run/lock/acme-deploy.lock; they read the staged files as the deployment user and copy them to a root-controlled working directory under /var/backups/acme-certs, rather than blindly following user-controlled paths as root. A Python snapshot rejects a terminal symlink, nonregular file, wrong owner, empty or oversized file and file changes during the read. Both scripts validate hostname, CA trust, at least 24 hours remaining, private-key integrity and key match. PVE also checks multiple cert blocks and rejects older certificate issuance (see Section 7).

The root backup directory contains only one previous generation (`previous.pem`, `previous.key`, root:root 0600). It is not a historical archive. The script cleans working files on success; on rollback failure it tries to preserve recovery files and log the work path. Staged files remain in place so rerunning the workflow is possible. The PBS script has no explicit older-issuance guard; check generation and expiration during manual recovery.

---

## 6. Proxmox Backup Server

### 6.1 Baseline and native paths

PBS host pbs.chilimac.org, TCP 8007; service `proxmox-backup-proxy.service`. The certificate and private key live in:

| Path | Observed owner/mode |
|---|---|
| /etc/proxmox-backup | backup:backup 0700 |
| /etc/proxmox-backup/proxy.pem | root:backup 0640 |
| /etc/proxmox-backup/proxy.key | root:backup 0640 |
| /var/backups/acme-certs/previous.pem and previous.key | root:root 0600 |

The PBS manager certificate update command is for regenerating its own certificate, not the selected external import mechanism. The installer uses controlled file replacements with the correct native permissions, then reloads the proxy. PBS's backup and destination must reside on the same filesystem for the script's individual atomic renames; this was satisfied in the observed XFS installation.

```bash
hostname -f
proxmox-backup-manager versions
systemctl show proxmox-backup-proxy.service \
    -p MainPID -p NRestarts -p ActiveEnterTimestamp -p CanReload
stat -c '%A %U:%G %i %y %n' \
    /etc/proxmox-backup/proxy.pem /etc/proxmox-backup/proxy.key
stat -c '%d %n' /etc/proxmox-backup /var/backups/acme-certs
openssl x509 -in /etc/proxmox-backup/proxy.pem \
    -noout -subject -issuer -dates -fingerprint -sha256
```

### 6.2 Installer and activation

Install the exact PBS source reproduced in Appendix A, then follow Section 5.6 and 5.7. Use:

```bash
/usr/local/sbin/install-acme-cert --check
/usr/local/sbin/install-acme-cert
systemctl is-active proxmox-backup-proxy.service
```

The script uses `systemctl reload` and verifies expected live certificate and API; if reload/verification fails, it attempts restart; if deployment still fails, it restores the previous pair and attempts activation again. It does not require stopping the backup server for routine certificate changes. The separate replacements of the two files are not atomic as a pair, so keep activity serialized and retain backups.

Live verification without bypassing TLS:

```bash
openssl s_client -connect 127.0.0.1:8007 -servername pbs.chilimac.org \
    -verify_hostname pbs.chilimac.org -verify_return_error </dev/null
curl --noproxy '*' --resolve pbs.chilimac.org:8007:127.0.0.1 \
    --connect-timeout 5 --max-time 15 -sS -o /dev/null \
    -w 'HTTP status: %{http_code}\nSSL verify result: %{ssl_verify_result}\n' \
    https://pbs.chilimac.org:8007/api2/json/version
```

Expect HTTP 401 without auth (or 200 if endpoint behavior differs) and SSL verify result 0. 401 here is not a certificate failure. Do not use credentials for this probe. PBS clients that already use CA verification should continue doing so; check the backup job(s) after actual renewal rather than introducing a fixed SHA256 pin.

### 6.3 Verified results

| Test (Dec 15, CST) | Result |
|---|---|
| Validation-only and local normal invocation | Staged wildcard and installed generation equal; both cert/key checks passed. No reload required. |
| Normal/idempotent 14:29 | Current files detected, correct live TLS/API. |
| Restricted sudo around 14:35 | Successful no-argument invocation after correcting script shebang. |
| Firewall automations around 15:05 | Staging received, remote sudo invoked, no-op deployment exited successfully. |
| Root force run 15:08:13–15:08:19 | Exit 0; validated, backed up, installed and reloaded identical active certificate. |
| MainPID | 5240 → 1829253 (graceful reload replaced process); NRestarts remained 0. ActiveEnterTimestamp remained Nov 27 15:06:38. |
| Certificate/key inodes | 579759/579774 → 201350269/201350270; mode remained 0640. |
| Previous/live comparisons | Both certificate and private-key comparisons exit 0; forced test used identical generation. |
| Failed systemd units | 0. |

Logs showed new PBS proxy applying and committing RRD journal and old daemon shutting down after the reload. The unauthenticated localhost GET received HTTP 401, as expected. This proves activation of the known valid pair, not transition to a newly issued certificate; PBS's actual different-generation renewal is still pending. The forced test backup was the same current certificate, not the older September pair.

## 7. Proxmox VE hosts

### 7.1 Preflight and platform interface

On **each** independent node:

```bash
hostname -f
pveversion
pvecm status
readlink -f /etc/pve/local
findmnt --mountpoint /etc/pve
systemctl is-active pve-cluster.service
pvenode cert info
pvenode help cert set --verbose
pvenode help cert delete --verbose
systemctl show pveproxy.service \
    -p MainPID -p NRestarts -p ActiveEnterTimestamp \
    -p ActiveState -p SubState -p CanReload
systemctl --failed
```

The filesystem is pmxcfs (FUSE). /etc/pve/local resolves to /etc/pve/nodes/proxmox or /etc/pve/nodes/pve, respectively. The custom UI path is /etc/pve/local/pveproxy-ssl.pem and .key, owned root:www-data 0640 by pmxcfs. **Never overwrite** the stock /etc/pve/local/pve-ssl.pem, its key, or the PVE cluster CA when installing a custom Web UI certificate.

The locally inspected installed APIs supported:

```bash
pvenode cert set /path/to/fullchain.pem /path/to/key.pem --force 1 --restart 0
systemctl reload-or-restart pveproxy.service
```

These paths are examples, not commands to run outside a controlled transaction. The CLI takes filenames, not literal PEM argument content. In the installed API, `PVE::CLI::pvenode` maps file inputs; `upload_custom_cert` calls `PVE::CertHelpers::set_cert_files` under a certificate lock. The helper uses .old copies if present and tests loading chain and key through Net::SSLeay. Recovery is attempted on native setting failure. These are reasons to use the native manager rather than rename files into pmxcfs. The dedicated installer handles a larger transaction and live checks.

Source evidence (read-only local inspection):

```bash
grep -n -A 150 -B 10 "name => 'upload_custom_cert'" \
    /usr/share/perl5/PVE/API2/Certificates.pm
grep -n -A 35 -B 15 'upload_custom_cert' /usr/share/perl5/PVE/CLI/pvenode.pm
grep -n -A 150 -B 5 '^sub set_cert_files' /usr/share/perl5/PVE/CertHelpers.pm
systemctl cat pveproxy.service
```

The installed service's ExecReload was /usr/bin/pveproxy restart, which during both initial installs sent HUP, recycled workers and kept the same MainPID. Do not equate the command's name with a full unit restart; verify logs and PID. Temporary connections to management UI may still be interrupted during worker turnover. A reload is not inferred to prove zero VM impact; no VM lifecycle operation was performed.

### 7.2 Script implementation

The single PVE script is byte-identical on both hosts, confirmed on both by `sha256sum`:

```text
cb951f2e42a384c66d779ff896188cf52748f8c3634ec16d1bc4c2cb64f0f446  /usr/local/sbin/install-acme-cert
```

Observed length: 565 lines. The script derives the target FQDN rather than hardcoding proxmox on pve. It uses the safe snapshots, lock, trust/hostname validation and key matching shared with the PBS design, plus ensures the host and /etc/pve/local are correct, validates the existing/custom paths, requires multiple certificate blocks, rejects a staged certificate older than the installed certificate, records the old fingerprint, preserves an old pair, uses `pvenode cert set ... --force 1 --restart 0`, checks installed contents, then `systemctl reload-or-restart pveproxy.service` with live verification. It attempts restart if necessary and rollback on failure. PVE supports rollback to a previously untrusted certificate for recovery of service availability; that does **not** make the old certificate trusted. The expired pre-install baseline is explicitly logged as untrusted.

Use Appendix B for source preservation and installation. It is unnecessary to re-create the script independently on the second host: copy the verified root-owned installer from proxmox to pve. If rebuilding with a new FQDN, review its hostname allowlist and certificate validation requirements first. The implemented script expects a prior custom certificate/key pair; a fresh node without those files needs an explicitly reviewed bootstrap procedure rather than a blind deployment.

### 7.3 First installation and idempotency

Perform Section 5 on proxmox, then on pve. Confirm `--check` reports the correct target, old and new fingerprints, and 3 certificate blocks. Confirm no changed inode/mtime or proxy touch in check mode. Then run root normal mode, followed by a repeat.

```bash
# On proxmox or pve specifically (not PBS):
FQDN=$(hostname -f)
case "$FQDN" in
    proxmox.chilimac.org|pve.chilimac.org) ;;
    *) echo "Unexpected host; aborting"; exit 1 ;;
esac
openssl s_client -connect 127.0.0.1:8006 -servername "$FQDN" \
    -verify_hostname "$FQDN" -verify_return_error </dev/null
curl --noproxy '*' --resolve "$FQDN:8006:127.0.0.1" \
    --connect-timeout 5 --max-time 10 -sS -o /dev/null \
    -w 'HTTP status: %{http_code}\nSSL verify result: %{ssl_verify_result}\n' \
    "https://$FQDN:8006/api2/json/version"
grep -c '^-----BEGIN CERTIFICATE-----' /etc/pve/local/pveproxy-ssl.pem
cmp -s /etc/pve/local/pveproxy-ssl.pem /var/lib/acme-deploy/incoming/chilimac.org.fullchain.pem
echo "Certificate comparison: $?"
cmp -s /etc/pve/local/pveproxy-ssl.key /var/lib/acme-deploy/incoming/chilimac.org.key
echo "Key comparison: $?"
```

HTTP 401 and SSL verify result 0 were observed on proxmox; the installer verified live TLS/API service on pve as well. Certificate compare 0 and key compare 0 establish identical contents at that time (not a condition to hardcode for future redeployments). The expected chain count was 3; fingerprint the actual presented leaf to verify it matches the staged one.

| Test / metric, Dec 16 CST | proxmox | pve |
|---|---|---|
| Check only | 13:32:14–15, exit 0 | 14:29:58–59, exit 0 |
| Install different generation | 13:33:29–40, success | 14:31:18–30, exit 0 |
| Old fingerprint | AA:D8:4D…AB:FD | AA:D8:4D…AB:FD |
| New fingerprint | 23:F9:6E…D3:40 | 23:F9:6E…D3:40 |
| MainPID before and after | 2157 / 2157 | 1171 / 1171 |
| NRestarts | 0 | 0 |
| ActiveEnterTimestamp | Nov 18 12:42:57 | Nov 30 11:54:40 |
| Cert/key inode before | 152332 / 152333 | 324890 / 324889 |
| Cert/key inode after | 566612 / 566613 | 325484 / 325485 |
| Mode after | root:www-data 0640 | root:www-data 0640 |
| Previous pair | root:root 0600, 2143 / 3243 bytes | same |
| Idempotent local rerun | 13:37:46–50, exit 0 | 14:33:33–37, exit 0 |
| Authorized sudo | 13:39:52–56, exit 0 | 14:34:53–57, exit 0 |
| OPNsense transfer+install | 13:45:48–13:46:03, success | 14:40:50–14:41:05, success |
| Extra reload during idempotent test | None | None |
| Failed systemd units | pre-existing ZFS import failure (see Sec 12) | None |

Both initially served expired leaf-only certificates. The warning "Existing certificate does not pass TLS trust validation" was expected during upgrade; backup still preserved the previous pair. Both now serve the trusted fullchain and have matching wildcard private key. Do not mistake a PVE backing up an expired pair for a clean trusted fallback.

---
## 8. TrueNAS native ACME

### 8.1 Why the appliance uses a different approach

TrueNAS SCALE 25.04.2.6 has an immutable/read-only /usr filesystem. Initially, the Linux-style SFTP account, staging directory and dataset were created, the wildcard uploaded and validated, and middleware API capabilities inspected. During this investigation the owner noticed the native ACME UI. Using the native lifecycle was preferable to maintaining a privileged custom installer on an appliance, with a separate single-host certificate and DNS credential. No external deployment installer was actually activated on TrueNAS. No developer mode, remount of /usr, direct database writes or manual nginx file edits were needed.

TrueNAS does not list HE as a built-in DNS authenticator in this installed version. The available choices were Cloudflare, DigitalOcean, Route53, OVH and shell. The shell authenticator is sufficient to handle the dynamic TXT record using Python's standard library. The credential and executable are stored on a persistent dataset; middleware continues managing the certificate and UI attachment.

```mermaid
sequenceDiagram
    participant M as TrueNAS middleware
    participant S as HE authenticator (acme-deploy)
    participant D as HE authoritative DNS
    participant L as Let's Encrypt
    participant U as TrueNAS UI
    M->>L: ACME order for truenas.chilimac.org
    M->>S: set domain record challenge
    S->>D: HTTPS dynamic TXT update
    D-->>S: good / nochg
    S-->>M: Exit and syslog
    Note over M,D: Wait 300 seconds for DNS propagation
    M->>L: Request DNS-01 validation and finalize
    L-->>M: Certificate fullchain
    M->>S: unset domain record challenge
    Note over S,D: Retain permanent dynamic TXT record
    M->>M: Persist new certificate; generate ssl files
    M->>U: Redeploy UI certificate attachment
```

### 8.2 Persistent filesystem and account

Baseline root filesystem discovery:

```bash
findmnt -T /usr/local/sbin  # /usr was read-only
findmnt -T /var/lib
zfs get -H -o property,value \
    acltype,aclmode,exec,setuid,readonly,encryption data_pool
zpool list
midclt call user.shell_choices
```

Create the dataset with the middleware API (or equivalent UI), not by modifying the boot-pool. The initial quota of 104857600 was rejected; TrueNAS required quota of at least 1073741824 bytes or zero. The final dataset has a 1 GiB quota.

```bash
midclt call pool.dataset.create '{
    "name": "data_pool/acme-deploy",
    "type": "FILESYSTEM",
    "share_type": "GENERIC",
    "comments": "Persistent OPNsense ACME certificate deployment infrastructure",
    "compression": "LZ4",
    "atime": "OFF",
    "exec": "ON",
    "readonly": "OFF",
    "acltype": "POSIX",
    "aclmode": "DISCARD",
    "quota": 1073741824,
    "inherit_encryption": true
}' | jq '{id,name,type,mountpoint}'
```

Observed mountpoint /mnt/data_pool/acme-deploy; ZFS dataset mounted, POSIX ACL/discard, exec on, readonly off, lz4, atime off, quota 1G, encryption off (inherited from parent), setuid on by default. The actual final contents are only home, scripts and credentials. Do not share this dataset via SMB/NFS or make it accessible to applications. For recovery, ensure it is available/unlocked before renewal. The comment was created for the abandoned SFTP route and can remain as historical metadata.

Create home and then the native local user. Middleware ensures the account survives regeneration and upgrades.

```bash
DEPLOY_BASE=/mnt/data_pool/acme-deploy
chown root:root "$DEPLOY_BASE"
chmod 0755 "$DEPLOY_BASE"
install -d -o root -g root -m 0700 "$DEPLOY_BASE/home"
midclt call user.create '{
    "username": "acme-deploy",
    "full_name": "OPNsense ACME Certificate Deployment",
    "group_create": true,
    "home": "/mnt/data_pool/acme-deploy/home",
    "home_create": false,
    "home_mode": "700",
    "shell": "/usr/bin/bash",
    "smb": false,
    "password_disabled": true,
    "ssh_password_enabled": false,
    "locked": false,
    "groups": [],
    "sudo_commands": [],
    "sudo_commands_nopasswd": []
}' | jq '{id,uid,username,group,home,shell,password_disabled,ssh_password_enabled,locked}'
chown acme-deploy:acme-deploy "$DEPLOY_BASE/home"
chmod 0700 "$DEPLOY_BASE/home"
install -d -o root -g acme-deploy -m 0750 \
    "$DEPLOY_BASE/credentials" "$DEPLOY_BASE/scripts"
```

Observed user ID72, UID/GID3001; group database ID111. ID numbers are machine-specific; look them up after a rebuild. It has no password, no authorized SSH key in the final setup, no sudo, only its primary group, and does not need a network login. It is intentionally not locked in middleware because it must execute the authenticator as that identity.

### 8.3 Create HE challenge record and store credential

In the HE DNS control panel for chilimac.org:

1. Create the TXT record named `_acme-challenge.truenas.chilimac.org` (name relative to zone if the portal expects that syntax). Configure it for dynamic updates, using a persistent initial value, e.g. `truenas-acme-initial`.
2. Use TTL 300 seconds. Generate the dedicated dynamic-update password for that record. The owner confirmed creation and password generation.
3. Do not reuse the wildcard challenge record or its password. Do not delete the permanent dynamic TXT record; TrueNAS will replace its value when it needs validation.

Store the record password in the root-managed credential file. On TrueNAS as root using Bash (not a command-line argument or shell history):

```bash
DEPLOY_BASE=/mnt/data_pool/acme-deploy
umask 077
read -r -s -p "HE dynamic TXT password: " HE_PASSWORD
printf '\n'
if [ -n "$HE_PASSWORD" ]; then
    printf '%s\n' "$HE_PASSWORD" > "$DEPLOY_BASE/credentials/he-ddns-password"
    chown root:acme-deploy "$DEPLOY_BASE/credentials/he-ddns-password"
    chmod 0640 "$DEPLOY_BASE/credentials/he-ddns-password"
else
    echo "No credential written: empty password"
fi
unset HE_PASSWORD
stat -c '%A %U:%G %n' "$DEPLOY_BASE/credentials/he-ddns-password"
```

This file is readable, not writable, by the execution identity. Parent credentials directory is root:acme-deploy 0750; home is acme-deploy:acme-deploy 0700. Do not print or cat the password file.

### 8.4 Install the HE authenticator

Use exact Python source in Appendix C. It is specific to this one domain and record; it accepts only set/unset, normalizes trailing dots/case, checks the 43-character base64url DNS validation value, uses HTTPS POST to `https://dyn.dns.he.net/nic/update` with TLS verification and recognizes success codes good/nochg. It does not log passwords, arbitrary response contents, request payloads, or the DNS challenge value. Logger tag is `he-dns-authenticator`. The cleanup callback deliberately leaves the dynamic record in place; the next challenge overwrites it.

Save the source in the persistent scripts directory. Then:

```bash
DEPLOY_BASE=/mnt/data_pool/acme-deploy
SCRIPT="$DEPLOY_BASE/scripts/he-dns-authenticator"
chown root:acme-deploy "$SCRIPT"
chmod 0750 "$SCRIPT"
head -n 1 "$SCRIPT" | cat -A
od -An -tx1 -N2 "$SCRIPT"
python3 - "$SCRIPT" <<'PYTHON'
import ast
import sys
from pathlib import Path
p = Path(sys.argv[1])
ast.parse(p.read_text(), filename=str(p))
print("Python syntax validation: PASSED")
PYTHON
stat -c '%A %U:%G %s %n' "$SCRIPT"
namei -l "$SCRIPT"
runuser -u acme-deploy -- test -x "$SCRIPT"; echo "Executable: $?"
runuser -u acme-deploy -- test -w "$SCRIPT"; echo "Writable: $?"
runuser -u acme-deploy -- test -w "$(dirname "$SCRIPT")"; echo "Script directory writable: $?"
runuser -u acme-deploy -- test -r "$DEPLOY_BASE/credentials/he-ddns-password"; echo "Credential readable: $?"
runuser -u acme-deploy -- test -w "$DEPLOY_BASE/credentials/he-ddns-password"; echo "Credential writable: $?"
```

Verified 4883 bytes. Expected exit codes 0 for executable and credential readable, 1 for write tests. Owner supplied installed source after the implementation; it is included without alteration.

### 8.5 Negative and DNS propagation tests

Do not run a test SET while genuine production validation is in progress: it will replace the current challenge. The following tests were done before issuance. They do not request a new certificate.

```bash
runuser -u acme-deploy -- "$SCRIPT"
echo "Missing args: $?"  # 1
runuser -u acme-deploy -- "$SCRIPT" set example.org _acme-challenge.example.org invalid
echo "Unauthorized domain: $?"  # 1
TEST_TOKEN=$(openssl rand -base64 32 | tr '+/' '-_' | tr -d '=\n')
runuser -u acme-deploy -- "$SCRIPT" set truenas.chilimac.org \
    _acme-challenge.truenas.chilimac.org "$TEST_TOKEN"
echo "SET exit status: $?"
for NS in $(dig -4 +short NS chilimac.org | sort); do
    echo "========== $NS =========="
    dig -4 @"$NS" _acme-challenge.truenas.chilimac.org TXT +short
done
dig -4 @1.1.1.1 _acme-challenge.truenas.chilimac.org TXT +short
dig -4 @8.8.8.8 _acme-challenge.truenas.chilimac.org TXT +short
echo "Expected TXT value: $TEST_TOKEN"
runuser -u acme-deploy -- "$SCRIPT" unset truenas.chilimac.org \
    _acme-challenge.truenas.chilimac.org "$TEST_TOKEN"
echo "UNSET exit status: $?"
journalctl -t he-dns-authenticator --since "30 minutes ago" --no-pager
unset TEST_TOKEN
```

Observed: negative tests returned 1, SET returned good and exit 0, all five authoritative HE name servers and both public resolvers returned the same 43-character test token. An earlier query without -4 encountered connection refused to HE IPv6 DNS addresses before succeeding over IPv4; `dig -4` removed that noise. UNSET returned 0 and TXT retained its last value. This confirms the persistent-record design. Multiple simultaneous ACME validations that use this same record must be avoided; a single dynamic TXT value is overwritten by each request.

### 8.6 Configure native ACME DNS authenticator

GUI: Credentials → Certificates → ACME DNS-Authenticators (names may move in newer releases). Add Shell authenticator:

| Field | Implemented |
|---|---|
| Name | chilimac-he-dns |
| Authenticator | shell |
| Authentication script | /mnt/data_pool/acme-deploy/scripts/he-dns-authenticator |
| Running user | acme-deploy |
| Script timeout | 60 s |
| Propagation delay | 300 s |
| Database ID | 1 |

Equivalent middleware create request for a fresh rebuild (avoid a duplicate if it already exists):

```bash
midclt call acme.dns.authenticator.authenticator_schemas | jq .
midclt call acme.dns.authenticator.create '{
  "name": "chilimac-he-dns",
  "attributes": {
    "authenticator": "shell",
    "script": "/mnt/data_pool/acme-deploy/scripts/he-dns-authenticator",
    "user": "acme-deploy",
    "timeout": 60,
    "delay": 300
  }
}'
midclt call acme.dns.authenticator.query '[["id","=",1]]' | jq .
```

The query confirmed the authenticator type under `attributes.authenticator`, not the top-level field. The delay is enforced by the middleware, not by a sleep in the script itself.

**Installed-source evidence, TrueNAS 25.04.2.6:** The implementation in `/usr/lib/python3/dist-packages/middlewared/plugins/acme_protocol_/authenticators/shell.py` invokes script set/unset with the domain, validation name and validation content. Its module docstring suggests a timeout argument, but the actual invocation does not pass it to the script. Timeout is applied by the execution wrapper. `base.py` performs the record propagation sleep. `/usr/lib/python3/dist-packages/middlewared/utils/user_context.py` executes via sudo/user context, suppresses output with output=False and returns a CompletedProcess; the installed shell authenticator does not check its returned exit status directly. Therefore syslog is particularly important: a bad update may instead surface as CA DNS validation failure after the delay. Do not patch the appliance source; re-inspect installed behavior following upgrades.

### 8.7 Generate a dedicated CSR

Use the TrueNAS Certificates screen to create a CSR, not an imported wildcard. Recorded CSR:

| Field | Value |
|---|---|
| Name | truenas-csr (ID 9) |
| Common Name | truenas.chilimac.org |
| SAN | DNS:truenas.chilimac.org |
| Key type and size | RSA 4096 |
| Digest | SHA256 |
| Country/state/locality | US / Texas / Fort Worth |
| Organization / OU | Bowl of Chili! / Infrastructure |
| Email | Existing configured contact (not reproduced here) |
| Basic Constraints | CA:FALSE, critical |
| Extended Key Usage | TLS Web Server Authentication |
| Key Usage | Digital Signature, Key Encipherment; critical |

Verify only CSR (safe public material):

```bash
midclt call certificate.query |
    jq -r '.[] | select(.name == "truenas-csr") | .CSR' |
    openssl req -noout -text -verify
```

Observed self-signature verification OK, RSA4096 and exactly the requested DNS SAN. The CA determines final certificate subject and extensions; the generated certificate was confirmed separately.

### 8.8 Staging issuance (verified)

From CSR action Create ACME Certificate:

- Name: truenas-letsencrypt-staging.
- Agree to ACME terms; choose Let's Encrypt staging directory `https://acme-staging-v02.api.letsencrypt.org/directory/`.
- Renewal days 30.
- Assign chilimac-he-dns to both displayed mapping entries `truenas.chilimac.org` and `DNS:truenas.chilimac.org`.
- Start issuance, monitor task progress and `journalctl -f -n 0 -t he-dns-authenticator`.

Logs Dec 15 17:26:52 SET good, 17:31:56 UNSET. Staging certificate ID10 succeeded with intended single SAN and a staging issuer, (STAGING) Dastardly Durum YR1. SHA256 `4B:D8:79:E0:08:6F:1A:03:10:0B:17:89:F4:77:8E:CA:C8:11:FA:AD:5E:8C:42:86:E7:6B:43:CF:36:11:C8:F5`; validity 2026-12-15 22:33:24 → 2027-02-17 22:33:23 UTC. It was never assigned to the UI; standard clients should not trust the staging CA.

### 8.9 Production issuance (verified)

Repeat Create ACME Certificate using same CSR and same DNS mapping; production directory `https://acme-v02.api.letsencrypt.org/directory/`, name `truenas-letsencrypt`, renewal days30, accept terms. Avoid forcing repeated production orders just to test; staging already proved the DNS path. The produced certificate (ID11) has the properties in Section 3.2. Inspect safe fields only:

```bash
midclt call certificate.query | jq '.[] | select(.name == "truenas-letsencrypt") | {
    id,name,common,san,issuer,from,until,expired,renew_days,
    certificate_path,privatekey_path,acme_directory:.acme.directory,
    domains_authenticators
}'
CERT_PATH=/etc/certificates/truenas-letsencrypt.crt
KEY_PATH=/etc/certificates/truenas-letsencrypt.key
openssl x509 -in "$CERT_PATH" -noout -subject -issuer -dates \
    -fingerprint -sha256 -ext subjectAltName
openssl verify -purpose sslserver -verify_hostname truenas.chilimac.org \
    -untrusted "$CERT_PATH" "$CERT_PATH"
openssl x509 -in "$CERT_PATH" -pubkey -noout | openssl pkey -pubin -outform DER | sha256sum
openssl pkey -in "$KEY_PATH" -pubout -outform DER | sha256sum
```

Both public hashes equal Section 3.2 and openssl verify OK. Production has CA trust; do not substitute the staging certificate.

### 8.10 Assign the UI certificate and verify

GUI: System Settings → General → GUI Settings; select truenas-letsencrypt, save and reconnect to https://truenas.chilimac.org/. Keep administrator shell available. Keep original HTTPS port 443, HTTP port 80, and HTTPS redirect false; do not conflate changing certificates with changing management ports or HTTP behavior.

```bash
midclt call system.general.config | jq '{
    ui_certificate:{id:.ui_certificate.id,name:.ui_certificate.name},
    ui_httpsport,ui_httpsredirect,ui_port,ui_address,ui_v6address
}'
openssl s_client -connect 127.0.0.1:443 -servername truenas.chilimac.org \
    -verify_hostname truenas.chilimac.org -verify_return_error </dev/null
curl --noproxy '*' --resolve truenas.chilimac.org:443:127.0.0.1 \
    --connect-timeout 10 --max-time 20 -sS -o /dev/null \
    -w 'HTTP status: %{http_code}\nSSL verify result: %{ssl_verify_result}\n' \
    https://truenas.chilimac.org/
midclt call certificate.get_attachments 11 | jq .
midclt call system.general.checkin_waiting
midclt call service.started http
systemctl --failed
```

Verified ID11, HTTPS port443, redirect false, live certificate fingerprint equals production fingerprint, HTTP302 and SSL verify result0, attachments ["UI Service"], checkin_waiting null, service.started http True, no failed units. The UI certificate settings have rollback/check-in semantics if rollback_timeout is used; check the status before assuming a change is permanent.

### 8.11 Remove the abandoned workflow and stale certificate objects

After successful independent verification, old imported wildcard ID8 (chilimac) and staging ID10 had no attachments. They were deleted from TrueNAS local inventory; do not revoke the common wildcard at Let's Encrypt, because it remains active elsewhere. Keep CSR ID9 and production certificate ID11; production record has CSR data, ACME directory, domain mapping and renew-days. Verify no additional attachment before removing a certificate on a rebuilt system. GUI deletion was followed by query confirming only IDs9/11.

Remove the old SSH client key from the service account via the supported middleware API:

```bash
midclt call user.update 72 '{"sshpubkey": ""}' |
    jq '{id,username,sshpubkey,password_disabled,ssh_password_enabled,locked}'
midclt call user.query '[["username","=","acme-deploy"]]' | jq '.[] | {
  id,username,home,sshpubkey,password_disabled,ssh_password_enabled,
  locked,sudo_commands,sudo_commands_nopasswd}'
AUTH_KEYS=/mnt/data_pool/acme-deploy/home/.ssh/authorized_keys
if [ -s "$AUTH_KEYS" ]; then echo "WARNING: authorized keys still present"; else echo "PASS: No authorized keys present"; fi
```

Verified sshpubkey null, no authorized key file content, no sudo. Account and its home remain because shell authenticator depends on the user identity. Do not delete that user or persist a root SSH key for it. Delete the old inactive SFTP automation from wildcard assignments AND automation inventory in OPNsense; owner confirmed both done.

Initial staged wildcard still existed in the dataset. The following explicit removal/empty-directory cleanup was executed once:

```bash
DEPLOY_BASE=/mnt/data_pool/acme-deploy
rm -v -- "$DEPLOY_BASE/incoming/chilimac.org/ca.pem" \
    "$DEPLOY_BASE/incoming/chilimac.org/cert.pem" \
    "$DEPLOY_BASE/incoming/chilimac.org.key" \
    "$DEPLOY_BASE/incoming/chilimac.org.fullchain.pem"
rmdir -v -- "$DEPLOY_BASE/incoming/chilimac.org" \
    "$DEPLOY_BASE/incoming" "$DEPLOY_BASE/backups"
```

Do not repeat blindly if paths no longer exist. Deletion removes live namespace copies, not copies potentially in ZFS snapshots, replication or backups. Final tree:

```text
/mnt/data_pool/acme-deploy                   root:root          0755
├── credentials                              root:acme-deploy   0750
│   └── he-ddns-password                     root:acme-deploy   0640
├── home                                     acme-deploy        0700
│   ├── .ssh                                 acme-deploy        0700 (no authorized keys)
│   ├── .bash_logout
│   ├── .bashrc
│   └── .profile
└── scripts                                  root:acme-deploy   0750
    └── he-dns-authenticator                 root:acme-deploy   0750
```

Verified final executable/readable and nonwritable checks. No inbound transfer or sudo needed at renewal.

### 8.12 Native renewal mechanism: verified implementation, future execution pending

Installed file `/usr/lib/python3/dist-packages/middlewared/plugins/crypto_/renew_certs.py` contains a private job with periodic(86400) and lock acme_cert_renewal. It queries ACME certificates; when the remaining days fall below configured renew_days, it issues a new ACME order using the saved directory and DNS mapping and the existing certificate/CSR, updates the same certificate database record (fullchain and order URI), regenerates ssl and calls certificate.redeploy_cert_attachments. The deployed UI attachment was verified using certificate.get_attachments; system certificate delegate is registered under `plugins/system/cert_attachments.py`. Source files confirm dependent service redeployment; in the observed model the UI service is reloaded, not a manually scheduled third-party job.

No external cron or OPNsense automation should renew TrueNAS. With March 15 expiry and renew_days 30, expect eligibility in approximately mid-February 2027 (Feb 13–14, subject to middleware's daily cycle and date calculation). Actual unattended renewal and live UI rotation have not yet been observed. Inspect middleware logs/journal, certificates and attachments during the first eligible window.

---

## 9. Automation configuration and end-to-end testing

### 9.1 OPNsense ACME automation inventory and assignment

The intended final wildcard certificate automation order (seven entries):

| Order | Automation name | Purpose |
|---:|---|---|
| 1 | Reload Web UI | Apply wildcard to OPNsense if assigned to its web configuration |
| 2 | PBS Certificate SFTP | Upload wildcard to PBS staging |
| 3 | pbs_certificate_install | Remote activate on PBS |
| 4 | Proxmox Certificate SFTP | Upload wildcard to proxmox staging |
| 5 | proxmox_certificate_install | Remote activate on proxmox |
| 6 | PVE Certificate SFTP | Upload wildcard to pve staging |
| 7 | pve_certificate_install | Remote activate on pve |

Create/select the inventory entries under Services → ACME Client → Automations, and assign them to the existing chilimac.org certificate in the listed order. Verify the assignment after saving. Inventory alone is insufficient: automations must be assigned to the certificate. TrueNAS and SIP are not assigned.

### 9.2 SFTP automation field matrix

| Field | PBS | proxmox | pve |
|---|---|---|---|
| Connection target | 192.168.48.123 | 192.168.48.243 | 192.168.48.230 |
| Port | Custom SSH port | Custom SSH port | Custom SSH port |
| Username | acme-deploy | acme-deploy | acme-deploy |
| SSH key | OPNsense ED25519 | Same | Same |
| Remote directory | /var/lib/acme-deploy/incoming | Same | Same |
| Preserve mtime | unchecked | unchecked | unchecked |
| Certificate permissions | 0644 | 0644 | 0644 |
| Private key permissions | 0600 | 0600 | 0600 |
| Group | blank | blank | blank |
| cert.pem override | blank | blank | blank |
| key filename override | chilimac.org.key | Same | Same |
| ca.pem override | blank | blank | blank |
| fullchain override | chilimac.org.fullchain.pem | Same | Same |

Verify destination-side owner and sizes as in Section 5.5. Test Connection for each target before running actual automations. Fingerprints in Section 5.4 apply to the corresponding target, not the OPNsense client identity.

### 9.3 Remote command automation

Use the SSH command action with same destination identity and port as its SFTP action; the command is exactly:

```text
/usr/bin/sudo -n /usr/local/sbin/install-acme-cert
```

No flags, no shell interpolation of private material. The sudoers policy restricts arguments. `-n` prevents hanging on password prompts. Keep SFTP action immediately before that host's installation action. If the firewall reports a failure, verify both the upload timestamp and the sudo/installer logs; a successful no-op based on old staging is not proof that a new transfer happened.

### 9.4 Manual end-to-end test without issuance

Use the GUI's **Run Automations** action on the existing wildcard certificate. This reuses the already-issued certificate. Do not click Issue/Renew or force a new certificate solely to test distribution.

On targets before/after:

```bash
date
journalctl -u ssh.service --since "5 minutes ago" --no-pager
journalctl -t sudo --since "5 minutes ago" --no-pager
journalctl -t acme-deploy --since "5 minutes ago" --no-pager
stat -c '%A %a %U:%G %s %y %n' \
    /var/lib/acme-deploy/incoming/chilimac.org.fullchain.pem \
    /var/lib/acme-deploy/incoming/chilimac.org.key
```

| Interpretation of logs | What was observed |
|---|---|
| SFTP uploaded | New staging mtime on both files, SSH accepted key from 192.168.48.254 |
| SSH command executed | A later login via same pinned host identity, sudo command /usr/local/sbin/install-acme-cert |
| Installer completed | Certificate/key/trust checks pass; already current; live TLS/API passes |
| No unnecessary reload | Installed cert/key inode and mtimes retained; proxy PID/activation time stable |

Primary and secondary PVE end-to-end times are in Section 7.3. On pve, 14:40:50 SFTP session accepted, fullchain mtime 14:40:53, key 14:40:54, sudo 14:41:01, success 14:41:05. Installed files remained at 14:31:20, PID1171. On proxmox, 13:45:48 SFTP; 13:45:51/52 staging; sudo 13:45:59; completed 13:46:03; installed files retained 13:33:30, PID2157. PBS same-certificate SFTP/command test passed on Dec15.

**Important:** Connection test, manual transfer+command test, actual changed-generation install (on PVE), forced identical activation (on PBS), and scheduled renewal are separate assertions. Do not label the latter as verified based solely on the earlier tests.

## 10. Ongoing renewal and operational verification

### 10.1 What normal operations should look like

- OPNsense runs daily midnight check. When due it should obtain one new wildcard generation and execute the ordered automations. Inspect GUI status and ACME logs, and independently inspect live endpoints.
- TrueNAS runs its native daily renewal job. HE script logs SET and UNSET around 300 seconds of propagation; a new certificate should remain attached to UI Service.
- No scheduled tasks are needed on PBS/PVE; they receive certificate automation from OPNsense. No inbound ports beyond already-configured management/SSH connectivity are needed for this design.
- Compare new issuance date and SHA256 fingerprint between OPNsense source, staged file, installed file and actual live TLS on each Linux host. TrueNAS fingerprint is independent and must *not* equal the wildcard fingerprint.
- Do not routinely force renewal or force installer; let idempotence work.

### 10.2 Read-only monitoring from a trusted Linux client

The following optional check is a recommended operational tool, not an installed monitor. Run from a trusted LAN client with correct DNS routing and CA store; it does not modify certificates, use authentication, or bypass TLS. It checks TLS hostname, trusted chain and remaining days. It explicitly bypasses proxy environment for curl where used elsewhere. Add OPNsense Web UI with its actual HTTPS port if desired; that endpoint was not independently probed in the supplied evidence.

```bash
#!/usr/bin/env bash
set -u
umask 077
WORK=$(mktemp -d)
trap 'rm -rf -- "$WORK"' EXIT
rc=0
for endpoint in pbs.chilimac.org:8007 proxmox.chilimac.org:8006 \
                pve.chilimac.org:8006 truenas.chilimac.org:443; do
    host=${endpoint%:*}
    port=${endpoint##*:}
    printf '\n========== %s ==========%s' "$endpoint" $'\n'
    if ! timeout 15 openssl s_client -connect "$host:$port" \
        -servername "$host" -verify_hostname "$host" -verify_return_error \
        </dev/null >"$WORK/live.pem" 2>"$WORK/tls.log"; then
        echo "FAIL: TLS connection or trust validation"
        cat "$WORK/tls.log"
        rc=1
        continue
    fi
    if ! openssl x509 -in "$WORK/live.pem" -noout -subject -issuer -dates \
        -fingerprint -sha256; then
        rc=1
        continue
    fi
    if ! openssl x509 -in "$WORK/live.pem" -noout -checkend 1209600; then
        echo "WARNING: expires within 14 days"
        rc=1
    fi
done
exit "$rc"
```

After central renewal, check the source certificate in OPNsense and each host's installed and served fingerprint. Check Proxmox backup jobs continue authenticating and completing. Test a browser on each trusted hostname, not only loopback.

### 10.3 Operational calendar (estimates, not scheduled tasks)

| Event | Anticipated |
|---|---|
| OPNsense wildcard becomes eligible | Jan 21–22, 2027, approximately |
| Wildcard current expiry | Feb 20, 2027 at 20:56:57 UTC |
| TrueNAS production becomes eligible | Feb 13–14, 2027, approximately |
| TrueNAS current expiry | Mar 15, 2027 at 23:34:33 UTC |

Record first scheduled success date, new fingerprint, latest expiration and each target's verification in a future revision of this runbook. Set up alerting for certificates nearing expiry (recommend 14 days, critical 7 days); monitoring is not yet implemented in this project.

## 11. Failure handling and recovery

### 11.1 Diagnose before changing anything

```bash
hostname -f
date
journalctl -t acme-deploy --since "2 hours ago" --no-pager
journalctl -t sudo --since "2 hours ago" --no-pager
journalctl -u ssh.service --since "2 hours ago" --no-pager
find /var/backups/acme-certs -maxdepth 2 -printf '%M %u:%g %s %p\n'
```

Check the correct unit (PBS or PVE), staging files, on-disk certificate/key and served fingerprint first. If a deployment is active, do not race it. If rollback failed, preserve .deploy.* working directories, the previous pair and current logs before re-running anything. Do not dump private keys. Root can execute --check safely for existing staged data, but do not authorize --force remotely.

| Symptom | Check | Corrective action |
|---|---|---|
| OPNsense ACME issuance fails | HE dynamic record / correct password, DNS TXT across authoritative NS, clock, Internet HTTPS, ACME status | Resolve actual error; use staging where possible; avoid repeated production issuance |
| No auto renewal | nobody crontab / service cron / plugin global and cert toggles / actual due date | Re-save supported GUI settings if missing; don't add duplicate cron |
| Test Connection success but no new files | SFTP action runs? destination path, directory permissions, mtime | Run assigned SFTP automation, confirm timestamps and correct target |
| Files updated but no sudo/installer log | Separate SSH action assigned after transfer? correct user/path/port? | Check automation inventory and order, sshd config, sudo -l |
| Host-key mismatch | Console fingerprint vs known-host entry (host and port) | Investigate; update entry only after trusted verification |
| Key mismatch, corrupt or partial upload | openssl verify, DER public key hashes, fullchain compare | Re-upload complete pair; no reload until validation passes |
| Older PVE certificate rejected | Issuance date of source and installed leaf | Find correct latest source; do not force downgrade |
| API HTTP 401 plus TLS verify 0 | No auth requested | Expected availability check; no corrective action |
| TLS verify nonzero | Check chain, hostname, clock, CA bundle, SNI, live fingerprint | Repair actual cause; do not enable permanent insecure mode |
| PVE pvenode set fails | pmxcfs mount and service, local symlink, current pair | Fix native platform state; do not overwrite cluster keys |
| Installer reports current but UI still shows old | Confirm browser hostname, proxy/network path, DNS, fingerprint; verify staging | Check actual live endpoint and use local trusted verify; rerun correct automation after resolving |
| TrueNAS cert stays old | Certificate job/alert, authenticator log, DS permissions, attachment ID | Restore credential/script and rerun appropriate supported native certificate action; verify after |
| TrueNAS SET fails but job waits | HE auth/error logs, middleware wrapper exit handling | Fix DNS update, investigate CA error after delay; use staging for diagnosis |

### 11.2 Linux manual rollback: emergency-only procedure

Automatic script rollback path exists, but no actual failure/rollback was induced on production systems. The procedures below are recommended recovery references and have not been executed in this session. Do not run unless service recovery is necessary. Schedule maintenance, retain console access, stop new certificate automations temporarily, ensure exclusive access, preserve current and previous generations in a root-only recovery directory, and validate the previous certificate/key public hashes match before using the pair.

```bash
# Run ONLY as root on the correct host, after confirming no deployment is in progress.
RECOVERY=$(mktemp -d /var/backups/acme-certs/recovery.XXXXXX)
chmod 0700 "$RECOVERY"
# Select the correct platform pair for the current host:
case "$(hostname -f)" in
    pbs.chilimac.org)
        CERT=/etc/proxmox-backup/proxy.pem
        KEY=/etc/proxmox-backup/proxy.key ;;
    proxmox.chilimac.org|pve.chilimac.org)
        CERT=/etc/pve/local/pveproxy-ssl.pem
        KEY=/etc/pve/local/pveproxy-ssl.key ;;
    *) echo "Unexpected host; aborting"; exit 1 ;;
esac
install -m 0600 "$CERT" "$RECOVERY/current.pem"
install -m 0600 "$KEY" "$RECOVERY/current.key"
install -m 0600 /var/backups/acme-certs/previous.pem "$RECOVERY/previous.pem"
install -m 0600 /var/backups/acme-certs/previous.key "$RECOVERY/previous.key"
openssl x509 -in "$RECOVERY/previous.pem" -noout -subject -dates -fingerprint -sha256
openssl x509 -in "$RECOVERY/previous.pem" -pubkey -noout |
    openssl pkey -pubin -outform DER | sha256sum
openssl pkey -in "$RECOVERY/previous.key" -pubout -outform DER | sha256sum
openssl verify -purpose sslserver -verify_hostname "$(hostname -f)" \
    -untrusted "$RECOVERY/previous.pem" "$RECOVERY/previous.pem"
```

Compare hashes and trust before proceeding. On PVE the initial retained pair is **expired and leaf-only**, and on PBS the retained pair from forced test is the same November certificate. A backup only restores the state that existed when captured; prefer a known-good still-valid pair. If no trusted certificate is available, restore reachability via console/native self-signed recovery only as a temporary measure, then install current trusted certificate immediately. Never claim an expired rollback restores trusted TLS.

PVE recovery using the preserved verified pair:

```bash
# ONLY on proxmox or pve:
pvenode cert set "$RECOVERY/previous.pem" "$RECOVERY/previous.key" --force 1 --restart 0
systemctl reload-or-restart pveproxy.service
```

PBS recovery with root/backup ownership and same destination filesystem:

```bash
# ONLY on PBS:
install -o root -g backup -m 0640 "$RECOVERY/previous.pem" "$RECOVERY/restore.pem"
install -o root -g backup -m 0640 "$RECOVERY/previous.key" "$RECOVERY/restore.key"
# Confirm same filesystem and no automation in progress.
stat -c '%d %n' "$RECOVERY" /etc/proxmox-backup
mv -fT -- "$RECOVERY/restore.key" /etc/proxmox-backup/proxy.key
mv -fT -- "$RECOVERY/restore.pem" /etc/proxmox-backup/proxy.pem
systemctl reload proxmox-backup-proxy.service
```

Follow the live TLS and service checks from Section 6 or 7, respectively. If reload fails or cannot serve the intended certificate, investigate logs and consider a controlled service restart in maintenance window. Re-enable automations once correct state and trusted live certificate are established. Never change PVE cluster CA files. Never delete recovery files before independently confirming recovery. If using a previously untrusted pair just to restore availability, do not submit credentials over an untrusted connection; use trusted console or existing SSH for repair.

### 11.3 TrueNAS recovery

The native certificate remains in the middleware database and is connected to UI Service. Correct the authenticator before re-issuing. Verify `system.general.config` and `certificate.get_attachments`. Use native UI certificate selection to switch to another valid certificate if recovery is needed. A local console is essential if UI is inaccessible; use supported middleware methods (inspect schemas with `core.get_methods`) or supported appliance recovery. Do not modify /etc/certificates files or middleware database directly. Neither old wildcard nor staging certificate remains in the inventory, so they are not available as GUI fallback. Restore from secure configuration backup / native recovery if necessary.

## 12. Troubleshooting history

### 12.1 PBS initial SFTP-only restriction and shebang

An initial internal-sftp restriction worked for uploads but prevented command execution. The final account was adjusted to allow both SFTP subsystem and noninteractive command execution via the exact sudo rule. A script paste introduced a blank line before the shebang, leading execution through an unintended shell. Correct first line and LF encoding; `head -n 1 | cat -A` and `od` confirmed 23 21, then Bash syntax and sudo tests succeeded. PBS force reload replaced MainPID without a unit restart; this was expected from logged graceful proxy replacement rather than evidence of a service failure.

### 12.2 proxmox Proxmox APT repository keyring missing

`apt update` returned warnings for both pve and ceph-squid repositories: sqv could not read /usr/share/keyrings/proxmox-archive-keyring.gpg. Debian repos worked; stale Proxmox indices were retained. dpkg-query showed proxmox-archive-keyring 4.0 installed but dpkg -V showed missing file. Signed-By in proxmox.sources and ceph.sources pointed to that exact path. Do not disable signature verification.

A cached package was available. The observed SHA256 matched the cached package metadata for 4.0:

```bash
dpkg-query -W proxmox-archive-keyring
dpkg -V proxmox-archive-keyring
sha256sum /var/cache/apt/archives/proxmox-archive-keyring_4.0_all.deb
apt-cache show proxmox-archive-keyring=4.0 | grep -E '^(Package|Version|Filename|Size|SHA256):'
```

Verified cached hash `b27bda977be44e1ac0bbbbf7bf88b0c835fb50b9ffc7c9690ed13adefac56e11`. That check used previously cached metadata associated with the package; it is not a general procedure for trusting arbitrary .deb files. With matching trusted package, reinstall:

```bash
dpkg -i /var/cache/apt/archives/proxmox-archive-keyring_4.0_all.deb
dpkg -V proxmox-archive-keyring
apt-get update -o APT::Update::Error-Mode=any
apt-cache policy proxmox-archive-keyring
apt-get -s install --only-upgrade proxmox-archive-keyring
apt-get install --only-upgrade proxmox-archive-keyring
dpkg-query -W proxmox-archive-keyring
dpkg -V proxmox-archive-keyring
ls -l /usr/share/keyrings/proxmox-archive-keyring.gpg
stat -L -c '%A %a %U:%G %n' /usr/share/keyrings/proxmox-archive-keyring.gpg
apt-get update -o APT::Update::Error-Mode=any
```

Result version4.1, package verification no output, new .gpg symlink to proxmox-archive-keyring.pgp, target root:root0644. All repositories updated strict exit0. Symlink mode 777 is normal; check target mode with stat -L. 87 other packages initially unupgraded after repair; no general upgrade performed. On pve, initial 4.0 keyring was healthy; targeted version4.1 upgrade and strict update both succeeded. 86 packages remained unupgraded. These observations are not a recommendation to defer all security upgrades indefinitely; treat general maintenance separately.

### 12.3 pve existing NUT sudoers permissions

Individual syntax check passed, but full visudo -c warned /etc/sudoers.d/nut-shutdown mode 0644 should be 0440. The contents were unchanged:

```sudoers
nut ALL=(root) NOPASSWD: /usr/sbin/upsmon -c fsd
```

Actual fix and verification:

```bash
chmod 0440 /etc/sudoers.d/nut-shutdown
visudo -c
stat -c '%A %a %U:%G %n' /etc/sudoers.d/nut-shutdown
sudo -l -U nut
systemctl is-active nut-monitor.service
```

All parsed OK; NUT monitor active and permission listed. **Do not execute upsmon -c fsd as a verification**; it can initiate the forced shutdown sequence. No UPS shutdown was triggered.

### 12.4 proxmox pre-existing virtual_pool import unit

At baseline one failed unit, zfs-import@virtual_pool.service. Journal at boot Nov18 showed `cannot import 'virtual_pool': more than one matching pool` / import by numeric ID instead. Actual pool status ONLINE, mirror WD SN770 and SN7100, read/write/checksum counters zero, Dec13 scrub 0 errors. The unit failure did not originate from the certificate changes. It was deferred, not masked, reset, imported/exported or upgraded. Do not run zpool upgrade just to eliminate the feature warning; separately investigate duplicate-name pool labels and boot-time import configuration during planned maintenance.

### 12.5 OPNsense WARN on known-host lookup

Observed at Dec16 14:21:52 in AcmeClient log (custom SSH port redacted):

```text
WARN: process: # Host [proxmox.chilimac.org]:<CUSTOM_SSH_PORT> found: line 9
WARN: process: [proxmox.chilimac.org]:<CUSTOM_SSH_PORT> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIC8maYpj4C9aIqUuvTbupF44oe+XWgPTD+nk5ICwjKBT
```

Public host key matches verified proxmox fingerprint. These look like ordinary known-host lookup output classified as WARN rather than a mismatch or failed authentication; exact logging source was not independently confirmed. Successful target-side SFTP/SSH/sudo and TLS logs are the deciding evidence. Never disable host-key checking merely to suppress warning lines.

### 12.6 TrueNAS dataset, shell authenticator and DNS

- /usr is read-only. Persistent dataset selected instead of circumventing appliance protections.
- 100 MiB quota rejected, changed to supported 1 GiB.
- Native Python client discovery (truenas_api_client.Client) showed factory returns JSONRPCClient with call; local middleware read-only queries worked. A separate installer was abandoned before activation in favor of native ACME.
- Shell authenticator schemas validated; delay configured 300, timeout60. Test scripts missing args/unauthorized record rejected. IPv6 HE DNS queries refused; use IPv4 for authoritative spot checks.
- Initial wildcard was expired and the external certificate object was not automatically renewable in TrueNAS. Staging/production issuance, UI assignment and cleanup resolved this. 
- Some terminal copy/pastes overlapped or initially targeted wrong shell (PBS instead of PVE). Rechecked hostname and collected corrected output; no target filesystem changes from those read-only misdirected commands.

## 13. Security, backups, and outstanding work

### 13.1 Preserve configuration and secrets separately

Recommended backup inventory (secure encrypted backup destination, not public documentation):

- OPNsense configuration backup with ACME objects, account data, automations, DNS credentials and SSH identity, respecting plugin storage/backup behavior. Verify that any required private keys and plugin data can be restored, rather than assuming config export alone contains them.
- PBS/PVE /usr/local/sbin/install-acme-cert, sshd match drop-in, authorized public key, sudoers rule, inventory and expected certificate paths. Preserve system configuration backups as already arranged. Protect staged and previous private keys and any VM-level backup that includes them.
- TrueNAS configuration export, local account and dataset metadata, root-owned script and separately protected HE record password. If restoring appliance configuration, ensure native cert/CSR private data is retained in the appropriate protected backup. Restore dataset access and permissions before allowing renewal. Dataset encryption was off; backup encryption/access controls are particularly important.
- Preserve approved script baselines using the appendices and check hashes. Do not embed private keys, HE passwords or ACME account credentials in runbooks. The script itself is not a secret.

### 13.2 Limitations and follow-ups

1. First automatic renewals have not yet been observed. Capture live certificate verification and new generation across all endpoints; do not label end-to-end renewal complete until verified.
2. OPNsense Web UI reload action is assigned; live firewall UI endpoint trust was not independently checked in supplied evidence. Confirm assigned Web UI certificate and actual live served certificate using a trusted client.
3. Rollback was implemented but not deliberately triggered in production. Previous pairs on PVE were expired and leaf-only; rollback could restore reachability without restoring trust. Test failure/rollback in non-production before relying on it as a disaster recovery guarantee.
4. PBS lacks explicit old-issuance rejection and PVE has it; both retain incoming files. Upload and install are separate, not an atomically linked bundle. Keep staging/upload timestamps and source fingerprint in checks. If tightening in future, consider transactional uploads, stale-generation detection on PBS, certificate/key mode checks on staged key and monitoring. Do not change the installed sources as part of this documentation.
5. Shared SSH client identity and wildcard key broaden trust. A stolen wildcard key requires coordinated rotation/revocation and re-deployment to remaining endpoints, not just one target. Do not revoke the shared active certificate merely to remove an old local object.
6. TrueNAS earlier unfiltered `midclt call ssh.config` output included base64-encoded SSH host private key data. It is omitted here. Treat those host keys as potentially exposed; plan supported rotation of TrueNAS host keys using console access and carefully re-pin trusted SSH clients. No rotation has been performed. For SSH status, use filtered queries or public keys only. Example safe command below.
7. Snapshot and backup copies of the temporarily uploaded wildcard on TrueNAS may persist despite file deletion. Review retention and access rather than assuming removal securely erased all copies. Do not destroy snapshots casually.
8. Primary proxmox ZFS import issue remains a separate maintenance item. Keyring repairs and NUT file permission corrections are complete; future package updates are separate.
9. Maintain correct system time and DNS on all endpoints, monitor ACME/HE errors and expiry. Renew/propagation can fail if Internet connectivity, DNS or pool availability fails.
10. The runbook contains implementation-time versions and unique object IDs. Revalidate installed API/CLI schemas and service behavior after major upgrades.

```bash
# TrueNAS safe SSH config summary; never print unfiltered ssh.config.
midclt call ssh.config | jq '{tcpport,bindiface,passwordauth,tcpfwd}'
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## 14. Completion checklist and evidence

| Item | Status as of Dec 16, 2026 |
|---|---|
| Central wildcard source valid, CA and SAN inspected | Verified |
| PBS staged chain/key, trust, normal and forced activation | Verified |
| PBS restricted sudo and OPNsense upload+command | Verified |
| proxmox new fullchain installed; PID retained, no-op validated | Verified |
| pve new fullchain installed; PID retained, no-op validated | Verified |
| Both PVE script files match recorded SHA256 | Verified |
| TrueNAS dedicated HE TXT update and authoritative/recursive propagation | Verified |
| TrueNAS staging and production certificate issuance | Verified |
| TrueNAS production selected in UI and live TLS verification 0 | Verified |
| TrueNAS old wildcard/staging objects, staged wildcard and SSH key removed | Verified |
| TrueNAS SFTP automation removed inventory and assignment | Owner confirmed |
| TrueNAS periodic native renewal implemented in installed source | Verified code/config; first actual renewal pending |
| Seven wildcard automations assigned; manual transfer+activation tested | Configured; Linux path verified |
| OPNsense midnight cron in nobody crontab and daemon active | Verified |
| OPNsense actual UI live certificate | Independent verification pending |
| First real unattended wildcard renewal and TrueNAS rotation | Pending |
| Deliberate rollback/failure injection | Not performed |
| ZFS pre-existing import failure | Deferred / separate work |

### Evidence and provenance

The runbook is based on commands, output, screenshots and the installed-product source excerpts supplied during the December 15–16 implementation session. Exact scripts were provided via PBS terminal capture and subsequently pasted by the owner from the two installed PVE/TrueNAS files. Version-specific descriptions refer to those installed systems, not an assertion about all releases. No new infrastructure changes have been made by creating this document. Future procedures and improvements are labeled as recommendations rather than claimed tests.

---

## Appendix A: PBS installer source

**Installed location:** /usr/local/sbin/install-acme-cert on pbs only, root:root 0750.

**Source provenance:** Extracted from the user's supplied terminal capture (`cat /usr/local/sbin/install-acme-cert`), removing the first and last terminal prompt lines only. Local copy 420 lines, 11184 bytes. Syntax check passed. SHA256 of extracted source: `589812963660242ee527d05174989c4f0daa73f7980f857695e1c0bb7e252290`. This extraction checksum has not been separately compared with a host-side hash. The actual operational tests above were on the host.

Save only the contents of this code fence as the script, with Unix LF line endings and no leading blank line. Install and verify as described in Section 5.6. Do not copy this source onto a PVE host.

```bash
#!/usr/bin/env bash
#
# Install the centrally managed Let's Encrypt wildcard certificate
# on Proxmox Backup Server.
#
# Source: OPNsense ACME Client (condo.chilimac.org)
# Certificate: chilimac.org / *.chilimac.org
# Destination: pbs.chilimac.org
#
# Based on the original Asterisk certificate deployment framework.
#
# Usage:
#   install-acme-cert
#   install-acme-cert --check
#   install-acme-cert --force
#

set -Eeuo pipefail
umask 077
export PATH=/usr/sbin:/usr/bin:/sbin:/bin

# --- Platform configuration -----------------------------------------------

readonly DOMAIN="pbs.chilimac.org"
readonly CERT_NAME="chilimac.org"
readonly DEPLOY_USER="acme-deploy"

readonly STAGING="/var/lib/acme-deploy/incoming"
readonly BACKUP="/var/backups/acme-certs"
readonly DEST="/etc/proxmox-backup"

readonly CERT_SRC="${STAGING}/${CERT_NAME}.fullchain.pem"
readonly KEY_SRC="${STAGING}/${CERT_NAME}.key"

readonly CERT_DEST="${DEST}/proxy.pem"
readonly KEY_DEST="${DEST}/proxy.key"

readonly SERVICE="proxmox-backup-proxy.service"
readonly TLS_ADDRESS="127.0.0.1"
readonly TLS_PORT="8007"
readonly LOCK="/run/lock/acme-deploy.lock"
readonly LOG_TAG="acme-deploy"

FORCE=false
CHECK=false
WORK=""
KEEP_WORK=false
ROLLBACK_REQUIRED=false

# --- Logging and argument handling ----------------------------------------

log() {
    printf '[%(%F %T)T] %s\n' -1 "$*"
    logger -t "$LOG_TAG" -- "$*" || true
}

die() {
    log "ERROR: $*" >&2
    exit 1
}

[[ $# -le 1 ]] || die "Too many arguments."

case "${1:-}" in
    "")      ;;
    --check) CHECK=true ;;
    --force) FORCE=true ;;
    *) die "Usage: ${0##*/} [--check|--force]" ;;
esac

# --- Certificate fingerprint ----------------------------------------------

fingerprint() {
    openssl x509 -in "$1" -noout -fingerprint -sha256 |
        cut -d= -f2
}

# --- Service verification -------------------------------------------------

verify_service() {
    local expected="$1"
    local served
    local status

    systemctl is-active --quiet "$SERVICE" || return 1

    # Verify hostname and CA trust while retrieving the live certificate.
    timeout 10 openssl s_client \
        -connect "${TLS_ADDRESS}:${TLS_PORT}" \
        -servername "$DOMAIN" \
        -verify_hostname "$DOMAIN" \
        -verify_return_error \
        </dev/null >"${WORK}/served.pem" 2>/dev/null ||
        return 1

    served=$(fingerprint "${WORK}/served.pem") || return 1

    [[ "$served" == "$expected" ]] || return 1

    # An unauthenticated PBS API request normally returns HTTP 401.
    status=$(curl --silent --show-error \
        --output /dev/null \
        --write-out '%{http_code}' \
        --max-time 10 \
        --resolve "${DOMAIN}:${TLS_PORT}:${TLS_ADDRESS}" \
        "https://${DOMAIN}:${TLS_PORT}/api2/json/version") ||
        return 1

    case "$status" in
        200|401) return 0 ;;
        *)       return 1 ;;
    esac
}

wait_for_service() {
    local expected="$1"
    local i

    for ((i = 0; i < 15; i++)); do
        if verify_service "$expected"; then
            return 0
        fi
        sleep 2
    done

    return 1
}

activate_certificate() {
    local expected="$1"

    log "Reloading ${SERVICE}..."

    if systemctl reload "$SERVICE" 9>&- &&
       wait_for_service "$expected"; then
        log "Service reload and TLS verification succeeded."
        return 0
    fi

    log "Reload verification failed; attempting service restart."

    if systemctl restart "$SERVICE" 9>&- &&
       wait_for_service "$expected"; then
        log "Service restart and TLS verification succeeded."
        return 0
    fi

    return 1
}

# --- Rollback and cleanup -------------------------------------------------

rollback() {
    local failed=0
    local previous

    log "Restoring previous certificate and private key..."

    previous=$(fingerprint "${WORK}/old.pem") || return 1

    install -o root -g backup -m 0640 \
        "${WORK}/old.pem" "${WORK}/restore.pem" || return 1

    install -o root -g backup -m 0640 \
        "${WORK}/old.key" "${WORK}/restore.key" || return 1

    mv -fT -- "${WORK}/restore.key" "$KEY_DEST" || failed=1
    mv -fT -- "${WORK}/restore.pem" "$CERT_DEST" || failed=1

    [[ $failed -eq 0 ]] || return 1

    activate_certificate "$previous" || return 1

    log "Rollback succeeded."
    return 0
}

cleanup() {
    local rc=$?
    trap - EXIT ERR HUP INT TERM

    if $ROLLBACK_REQUIRED; then
        KEEP_WORK=true

        if rollback; then
            KEEP_WORK=false
        else
            log "CRITICAL: Rollback failed. Manual recovery required." >&2
        fi

        rc=1
    fi

    if $KEEP_WORK; then
        log "Recovery files retained in ${WORK}" >&2
    elif [[ -n "$WORK" && -d "$WORK" ]]; then
        rm -rf -- "$WORK"
    fi

    exit "$rc"
}

trap cleanup EXIT
trap 'die "Unexpected failure at line ${LINENO}"' ERR
trap 'die "Deployment interrupted."' HUP INT TERM

# --- Preconditions --------------------------------------------------------

[[ $EUID -eq 0 ]] || die "Must be run as root."

for cmd in openssl install systemctl flock cmp cp mv rm \
           mktemp sha256sum cut sleep id logger timeout \
           runuser stat curl python3; do
    command -v "$cmd" >/dev/null ||
        die "Required command not found: $cmd"
done

id "$DEPLOY_USER" >/dev/null 2>&1 ||
    die "Deployment account does not exist."

exec 9>"$LOCK"
flock -n 9 || die "Another deployment is already running."

[[ -d "$STAGING" && ! -L "$STAGING" ]] ||
    die "Invalid staging directory."

[[ -d "$DEST" && ! -L "$DEST" ]] ||
    die "Invalid destination directory."

[[ -d "$BACKUP" && ! -L "$BACKUP" ]] ||
    die "Invalid backup directory."

[[ $(stat -c '%u:%a' "$BACKUP") == "0:700" ]] ||
    die "Backup directory must be root-owned with mode 0700."

[[ $(stat -c '%d' "$BACKUP") == $(stat -c '%d' "$DEST") ]] ||
    die "Backup and destination must be on the same filesystem."

for file in "$CERT_DEST" "$KEY_DEST"; do
    [[ -f "$file" && ! -L "$file" ]] ||
        die "Destination is missing or not a regular file: $file"
done

# --- Secure snapshot ------------------------------------------------------
#
# Keep working files under the root-controlled backup directory,
# not inside the PBS configuration directory owned by backup.
#
# Read staged files as the unprivileged deployment account.
# Reject symlinks, nonregular files and excessively large files.

WORK=$(mktemp -d "${BACKUP}/.deploy.XXXXXX")

snapshot() {
    local src="$1"
    local dst="$2"

    timeout 15 runuser -u "$DEPLOY_USER" -- \
        python3 - "$src" >"$dst" 9>&- <<'PYTHON'
import os
import stat
import sys

path = sys.argv[1]
limit = 1024 * 1024

fd = os.open(
    path,
    os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK
)

with os.fdopen(fd, "rb") as source:
    before = os.fstat(source.fileno())

    if not stat.S_ISREG(before.st_mode):
        raise SystemExit("Source is not a regular file")

    if before.st_uid != os.getuid():
        raise SystemExit("Unexpected source file owner")

    if before.st_size == 0 or before.st_size > limit:
        raise SystemExit("Invalid source file size")

    data = source.read(limit + 1)
    after = os.fstat(source.fileno())

    if len(data) != before.st_size or len(data) > limit:
        raise SystemExit("Source file size changed")

    if (before.st_mtime_ns, before.st_ctime_ns) != (
        after.st_mtime_ns, after.st_ctime_ns
    ):
        raise SystemExit("Source file changed during snapshot")

    sys.stdout.buffer.write(data)
PYTHON
}

log "Beginning certificate validation for ${DOMAIN}."

snapshot "$CERT_SRC" "${WORK}/src.pem" ||
    die "Unable to snapshot staged certificate."

snapshot "$KEY_SRC" "${WORK}/src.key" ||
    die "Unable to snapshot staged private key."

# --- Certificate validation -----------------------------------------------

openssl x509 -in "${WORK}/src.pem" -noout \
    -checkend 86400 >/dev/null ||
    die "Certificate is expired or expires within 24 hours."

openssl verify \
    -purpose sslserver \
    -verify_hostname "$DOMAIN" \
    -untrusted "${WORK}/src.pem" \
    "${WORK}/src.pem" >/dev/null ||
    die "Certificate hostname or CA chain verification failed."

log "Certificate hostname, expiration and CA trust checks passed."

openssl pkey -in "${WORK}/src.key" \
    -check -noout </dev/null >/dev/null ||
    die "Private key validation failed."

cert_pub=$(openssl x509 -in "${WORK}/src.pem" -noout -pubkey |
    openssl pkey -pubin -outform DER |
    sha256sum | cut -d' ' -f1) ||
    die "Could not hash certificate public key."

key_pub=$(openssl pkey -in "${WORK}/src.key" \
    -pubout -outform DER </dev/null |
    sha256sum | cut -d' ' -f1) ||
    die "Could not hash private key public component."

[[ "$cert_pub" == "$key_pub" ]] ||
    die "Certificate and private key do not match."

log "Certificate and private key match."

NEW_FP=$(fingerprint "${WORK}/src.pem") ||
    die "Unable to calculate certificate fingerprint."

log "Validated certificate fingerprint: ${NEW_FP}"

openssl x509 -in "${WORK}/src.pem" -noout -dates

# --- Validation-only mode -------------------------------------------------

if $CHECK; then
    log "Validation successful (--check). No changes made."
    exit 0
fi

# --- Skip unnecessary deployment ------------------------------------------

if ! $FORCE &&
   cmp -s "${WORK}/src.pem" "$CERT_DEST" &&
   cmp -s "${WORK}/src.key" "$KEY_DEST" &&
   [[ $(stat -c '%U:%G:%a' "$CERT_DEST") == "root:backup:640" ]] &&
   [[ $(stat -c '%U:%G:%a' "$KEY_DEST") == "root:backup:640" ]]; then

    if verify_service "$NEW_FP"; then
        log "Installed certificate is already current."
        log "Live TLS and PBS API verification passed."
        log "No service reload or restart required."
        exit 0
    fi

    log "Files are current, but live service verification failed."
    log "Attempting certificate activation."
fi

# --- Prepare replacement and rollback files -------------------------------

install -o root -g root -m 0600 \
    "$CERT_DEST" "${WORK}/old.pem"

install -o root -g root -m 0600 \
    "$KEY_DEST" "${WORK}/old.key"

install -o root -g backup -m 0640 \
    "${WORK}/src.pem" "${WORK}/new.pem"

install -o root -g backup -m 0640 \
    "${WORK}/src.key" "${WORK}/new.key"

# Retain the previous generation for manual recovery.
# Both files remain protected by the root-only backup directory.

install -o root -g root -m 0600 \
    "${WORK}/old.pem" "${WORK}/previous.pem"

install -o root -g root -m 0600 \
    "${WORK}/old.key" "${WORK}/previous.key"

mv -fT -- "${WORK}/previous.pem" "${BACKUP}/previous.pem"
mv -fT -- "${WORK}/previous.key" "${BACKUP}/previous.key"

log "Previous certificate and key backed up."

# --- Deploy ---------------------------------------------------------------

ROLLBACK_REQUIRED=true

log "Installing certificate and private key..."

mv -fT -- "${WORK}/new.key" "$KEY_DEST"
mv -fT -- "${WORK}/new.pem" "$CERT_DEST"

if ! activate_certificate "$NEW_FP"; then
    die "Deployment verification failed; initiating rollback."
fi

ROLLBACK_REQUIRED=false

log "Deployment succeeded for ${DOMAIN}."
log "Installed certificate fingerprint: ${NEW_FP}"

exit 0
```

## Appendix B: PVE installer source

**Installed location:** /usr/local/sbin/install-acme-cert on both proxmox and pve, root:root 0750.

**Source provenance:** Supplied verbatim from installed script by the owner after requesting the exact source. Local copy is 565 lines, 14676 bytes; Bash syntax check passed, SHA256 matches both hosts exactly:

```text
cb951f2e42a384c66d779ff896188cf52748f8c3634ec16d1bc4c2cb64f0f446
```

For a new installation on one of these two named hosts, place this contents-only source in /root/install-acme-cert, use Section 5.6 to install, compare SHA256, then perform validation and the initial root installation.

For repeatable deployment on pve, the original method used an authenticated admin transfer from proxmox, with host key verification:

```bash
# Run on proxmox as an authorized administrator after the receiving
# host's SSH host key is verified. This is a one-time script transfer,
# not the ongoing acme-deploy automation.
read -r -p "Custom SSH port: " SSH_PORT
scp -P "$SSH_PORT" /usr/local/sbin/install-acme-cert root@192.168.48.230:/root/install-acme-cert
# Then on pve:
sha256sum /root/install-acme-cert
install -o root -g root -m 0750 /root/install-acme-cert /usr/local/sbin/install-acme-cert
sha256sum /usr/local/sbin/install-acme-cert
bash -n /usr/local/sbin/install-acme-cert
```

```bash
#!/usr/bin/env bash
#
# Install the centrally managed Let's Encrypt wildcard certificate
# on Proxmox Virtual Environment.
#
# Source: OPNsense ACME Client (condo.chilimac.org)
# Certificate: chilimac.org / *.chilimac.org
#
# Based on the PBS and Asterisk certificate deployment frameworks.
#
# Usage:
#   install-acme-cert
#   install-acme-cert --check
#   install-acme-cert --force
#

set -Eeuo pipefail
umask 077
export PATH=/usr/sbin:/usr/bin:/sbin:/bin

# --- Platform configuration -----------------------------------------------

readonly DOMAIN="$(hostname -f)"
readonly CERT_NAME="chilimac.org"
readonly DEPLOY_USER="acme-deploy"

readonly STAGING="/var/lib/acme-deploy/incoming"
readonly BACKUP="/var/backups/acme-certs"
readonly DEST="/etc/pve/local"

readonly CERT_SRC="${STAGING}/${CERT_NAME}.fullchain.pem"
readonly KEY_SRC="${STAGING}/${CERT_NAME}.key"

readonly CERT_DEST="${DEST}/pveproxy-ssl.pem"
readonly KEY_DEST="${DEST}/pveproxy-ssl.key"

readonly SERVICE="pveproxy.service"
readonly TLS_ADDRESS="127.0.0.1"
readonly TLS_PORT="8006"
readonly LOCK="/run/lock/acme-deploy.lock"
readonly LOG_TAG="acme-deploy"

FORCE=false
CHECK=false
WORK=""
KEEP_WORK=false
ROLLBACK_REQUIRED=false
OLD_TRUSTED=false

# --- Logging and argument handling ----------------------------------------

log() {
    printf '[%(%F %T)T] %s\n' -1 "$*"
    logger -t "$LOG_TAG" -- "$*" || true
}

die() {
    log "ERROR: $*" >&2
    exit 1
}

[[ $# -le 1 ]] || die "Too many arguments."

case "${1:-}" in
    "")      ;;
    --check) CHECK=true ;;
    --force) FORCE=true ;;
    *) die "Usage: ${0##*/} [--check|--force]" ;;
esac

# --- Certificate helper functions -----------------------------------------

fingerprint() {
    openssl x509 -in "$1" -noout -fingerprint -sha256 |
        cut -d= -f2
}

cert_public_hash() {
    openssl x509 -in "$1" -noout -pubkey |
        openssl pkey -pubin -outform DER |
        sha256sum | cut -d' ' -f1
}

key_public_hash() {
    openssl pkey -in "$1" -pubout -outform DER \
        </dev/null |
        sha256sum | cut -d' ' -f1
}

verify_trust() {
    openssl verify \
        -purpose sslserver \
        -verify_hostname "$DOMAIN" \
        -untrusted "$1" \
        "$1" >/dev/null 2>&1
}

certificate_start() {
    local value

    value=$(openssl x509 -in "$1" -noout -startdate) ||
        return 1

    date -d "${value#notBefore=}" +%s
}

# --- Installed certificate verification -----------------------------------

verify_installed() {
    local expected_cert="$1"
    local expected_key="$2"
    local expected_pub
    local installed_pub

    [[ -f "$CERT_DEST" && ! -L "$CERT_DEST" ]] ||
        return 1

    [[ -f "$KEY_DEST" && ! -L "$KEY_DEST" ]] ||
        return 1

    cmp -s "$expected_cert" "$CERT_DEST" ||
        return 1

    expected_pub=$(key_public_hash "$expected_key") ||
        return 1

    installed_pub=$(key_public_hash "$KEY_DEST") ||
        return 1

    [[ "$expected_pub" == "$installed_pub" ]] ||
        return 1

    [[ $(stat -c '%U:%G:%a' "$CERT_DEST") \
        == "root:www-data:640" ]] || return 1

    [[ $(stat -c '%U:%G:%a' "$KEY_DEST") \
        == "root:www-data:640" ]] || return 1

    return 0
}

# --- Service verification -------------------------------------------------

verify_service() {
    local expected="$1"
    local trusted="${2:-true}"
    local served
    local status
    local -a tls_options=()
    local -a curl_options=()

    systemctl is-active --quiet "$SERVICE" ||
        return 1

    if [[ "$trusted" == "true" ]]; then
        tls_options=(
            -verify_hostname "$DOMAIN"
            -verify_return_error
        )
    else
        # Used only to verify restoration of a previously
        # untrusted certificate during rollback.
        curl_options=(--insecure)
    fi

    timeout 10 openssl s_client \
        -connect "${TLS_ADDRESS}:${TLS_PORT}" \
        -servername "$DOMAIN" \
        "${tls_options[@]}" \
        </dev/null >"${WORK}/served.pem" 2>/dev/null ||
        return 1

    served=$(fingerprint "${WORK}/served.pem") ||
        return 1

    [[ "$served" == "$expected" ]] ||
        return 1

    # An unauthenticated Proxmox API request returns HTTP 401.
    status=$(curl --noproxy '*' \
        --silent --show-error \
        --output /dev/null \
        --write-out '%{http_code}' \
        --connect-timeout 5 \
        --max-time 10 \
        --resolve "${DOMAIN}:${TLS_PORT}:${TLS_ADDRESS}" \
        "${curl_options[@]}" \
        "https://${DOMAIN}:${TLS_PORT}/api2/json/version") ||
        return 1

    case "$status" in
        200|401) return 0 ;;
        *)       return 1 ;;
    esac
}

wait_for_service() {
    local expected="$1"
    local trusted="${2:-true}"
    local i

    for ((i = 0; i < 15; i++)); do
        if verify_service "$expected" "$trusted"; then
            return 0
        fi
        sleep 2
    done

    return 1
}

activate_certificate() {
    local expected="$1"
    local trusted="${2:-true}"

    log "Activating certificate through ${SERVICE}..."

    if systemctl reload-or-restart "$SERVICE" 9>&- &&
       wait_for_service "$expected" "$trusted"; then

        log "Service activation and certificate verification succeeded."
        return 0
    fi

    log "Initial activation failed; attempting service restart."

    if systemctl restart "$SERVICE" 9>&- &&
       wait_for_service "$expected" "$trusted"; then

        log "Service restart and certificate verification succeeded."
        return 0
    fi

    return 1
}

# --- Native Proxmox certificate installation ------------------------------

native_install() {
    local cert="$1"
    local key="$2"

    pvenode cert set "$cert" "$key" \
        --force 1 \
        --restart 0 9>&-
}

# --- Rollback and cleanup -------------------------------------------------

rollback() {
    local previous

    log "Restoring previous certificate and private key..."

    previous=$(fingerprint "${WORK}/old.pem") ||
        return 1

    native_install \
        "${WORK}/old.pem" \
        "${WORK}/old.key" ||
        return 1

    verify_installed \
        "${WORK}/old.pem" \
        "${WORK}/old.key" ||
        return 1

    if ! $OLD_TRUSTED; then
        log "WARNING: Previous certificate was not trusted."
        log "Rollback will verify fingerprint and local API availability."
    fi

    activate_certificate "$previous" "$OLD_TRUSTED" ||
        return 1

    if $OLD_TRUSTED; then
        log "Rollback succeeded with trusted TLS."
    else
        log "Rollback restored previous certificate and API availability."
        log "WARNING: Trusted TLS has not been restored."
    fi

    return 0
}

cleanup() {
    local rc=$?
    trap - EXIT ERR HUP INT TERM

    if $ROLLBACK_REQUIRED; then
        KEEP_WORK=true

        if rollback; then
            KEEP_WORK=false
        else
            log "CRITICAL: Rollback failed. Manual recovery required." >&2
        fi

        rc=1
    fi

    if $KEEP_WORK; then
        log "Recovery files retained in ${WORK}" >&2
    elif [[ -n "$WORK" && -d "$WORK" ]]; then
        rm -rf -- "$WORK"
    fi

    exit "$rc"
}

trap cleanup EXIT
trap 'die "Unexpected failure at line ${LINENO}"' ERR
trap 'die "Deployment interrupted."' HUP INT TERM

# --- Preconditions --------------------------------------------------------

[[ $EUID -eq 0 ]] ||
    die "Must be run as root."

for cmd in openssl pvenode install systemctl flock cmp cp mv rm \
           mktemp sha256sum cut sleep id logger timeout \
           runuser stat curl python3 hostname date readlink \
           findmnt grep; do

    command -v "$cmd" >/dev/null ||
        die "Required command not found: $cmd"
done

case "$DOMAIN" in
    proxmox.chilimac.org|pve.chilimac.org) ;;
    *) die "Unexpected destination hostname: ${DOMAIN}" ;;
esac

id "$DEPLOY_USER" >/dev/null 2>&1 ||
    die "Deployment account does not exist."

exec 9>"$LOCK"
flock -n 9 ||
    die "Another deployment is already running."

[[ -d "$STAGING" && ! -L "$STAGING" ]] ||
    die "Invalid staging directory."

[[ -d "$BACKUP" && ! -L "$BACKUP" ]] ||
    die "Invalid backup directory."

[[ $(stat -c '%u:%a' "$BACKUP") == "0:700" ]] ||
    die "Backup directory must be root-owned with mode 0700."

# /etc/pve/local is a legitimate Proxmox-managed symbolic link.

[[ -d "$DEST" && -L "$DEST" ]] ||
    die "Invalid Proxmox local configuration directory."

[[ $(readlink -f "$DEST") == "/etc/pve/nodes/$(hostname -s)" ]] ||
    die "Unexpected Proxmox local directory target."

[[ $(findmnt -n -o FSTYPE --mountpoint /etc/pve) == "fuse" ]] ||
    die "Expected pmxcfs filesystem is not mounted."

systemctl is-active --quiet pve-cluster.service ||
    die "Proxmox cluster filesystem service is not active."

for file in "$CERT_DEST" "$KEY_DEST"; do
    [[ -f "$file" && ! -L "$file" ]] ||
        die "Destination is missing or not a regular file: $file"
done

# --- Secure snapshot ------------------------------------------------------

WORK=$(mktemp -d "${BACKUP}/.deploy.XXXXXX")

snapshot() {
    local src="$1"
    local dst="$2"

    timeout 15 runuser -u "$DEPLOY_USER" -- \
        python3 - "$src" >"$dst" 9>&- <<'PYTHON'
import os
import stat
import sys

path = sys.argv[1]
limit = 1024 * 1024

fd = os.open(
    path,
    os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK
)

with os.fdopen(fd, "rb") as source:
    before = os.fstat(source.fileno())

    if not stat.S_ISREG(before.st_mode):
        raise SystemExit("Source is not a regular file")

    if before.st_uid != os.getuid():
        raise SystemExit("Unexpected source file owner")

    if before.st_size == 0 or before.st_size > limit:
        raise SystemExit("Invalid source file size")

    data = source.read(limit + 1)
    after = os.fstat(source.fileno())

    if len(data) != before.st_size or len(data) > limit:
        raise SystemExit("Source file size changed")

    if (before.st_mtime_ns, before.st_ctime_ns) != (
        after.st_mtime_ns, after.st_ctime_ns
    ):
        raise SystemExit("Source file changed during snapshot")

    sys.stdout.buffer.write(data)
PYTHON
}

log "Beginning certificate validation for ${DOMAIN}."

snapshot "$CERT_SRC" "${WORK}/src.pem" ||
    die "Unable to snapshot staged certificate."

snapshot "$KEY_SRC" "${WORK}/src.key" ||
    die "Unable to snapshot staged private key."

# --- Certificate validation -----------------------------------------------

openssl x509 -in "${WORK}/src.pem" -noout \
    -checkend 86400 >/dev/null ||
    die "Certificate is expired or expires within 24 hours."

verify_trust "${WORK}/src.pem" ||
    die "Certificate hostname or CA chain verification failed."

CHAIN_COUNT=$(grep -c '^-----BEGIN CERTIFICATE-----' \
    "${WORK}/src.pem") ||
    die "Unable to identify certificate chain."

[[ "$CHAIN_COUNT" -ge 2 ]] ||
    die "Staged certificate does not contain a fullchain."

log "Certificate hostname, expiration and CA trust checks passed."
log "Staged certificate chain contains ${CHAIN_COUNT} certificates."

openssl pkey -in "${WORK}/src.key" \
    -check -noout </dev/null >/dev/null ||
    die "Private key validation failed."

cert_pub=$(cert_public_hash "${WORK}/src.pem") ||
    die "Could not hash certificate public key."

key_pub=$(key_public_hash "${WORK}/src.key") ||
    die "Could not hash private key public component."

[[ "$cert_pub" == "$key_pub" ]] ||
    die "Certificate and private key do not match."

log "Certificate and private key match."

NEW_FP=$(fingerprint "${WORK}/src.pem") ||
    die "Unable to calculate certificate fingerprint."

OLD_FP=$(fingerprint "$CERT_DEST") ||
    die "Unable to calculate installed certificate fingerprint."

log "Validated certificate fingerprint: ${NEW_FP}"
log "Currently installed fingerprint: ${OLD_FP}"

openssl x509 -in "${WORK}/src.pem" -noout -dates

# --- Prevent accidental certificate downgrade -----------------------------

NEW_START=$(certificate_start "${WORK}/src.pem") ||
    die "Unable to determine staged certificate start date."

OLD_START=$(certificate_start "$CERT_DEST") ||
    die "Unable to determine installed certificate start date."

if (( NEW_START < OLD_START )); then
    die "Staged certificate is older than installed certificate."
fi

# --- Validation-only mode -------------------------------------------------

if $CHECK; then
    log "Validation successful (--check). No changes made."
    exit 0
fi

# --- Skip unnecessary deployment ------------------------------------------

if ! $FORCE &&
   verify_installed "${WORK}/src.pem" "${WORK}/src.key"; then

    if verify_service "$NEW_FP"; then
        log "Installed certificate is already current."
        log "Live TLS and Proxmox API verification passed."
        log "No service reload or restart required."
        exit 0
    fi

    log "Files are current, but live service verification failed."
    log "Attempting certificate activation."
fi

# --- Prepare rollback files -----------------------------------------------

install -o root -g root -m 0600 \
    "$CERT_DEST" "${WORK}/old.pem"

install -o root -g root -m 0600 \
    "$KEY_DEST" "${WORK}/old.key"

old_cert_pub=$(cert_public_hash "${WORK}/old.pem") ||
    die "Unable to validate previous certificate public key."

old_key_pub=$(key_public_hash "${WORK}/old.key") ||
    die "Unable to validate previous private key."

[[ "$old_cert_pub" == "$old_key_pub" ]] ||
    die "Existing certificate and private key do not match."

if verify_trust "${WORK}/old.pem"; then
    OLD_TRUSTED=true
else
    log "WARNING: Existing certificate does not pass TLS trust validation."
fi

# Retain the previous generation for manual recovery.

install -o root -g root -m 0600 \
    "${WORK}/old.pem" "${WORK}/previous.pem"

install -o root -g root -m 0600 \
    "${WORK}/old.key" "${WORK}/previous.key"

mv -fT -- "${WORK}/previous.pem" "${BACKUP}/previous.pem"
mv -fT -- "${WORK}/previous.key" "${BACKUP}/previous.key"

log "Previous certificate and key backed up."

# --- Deploy ---------------------------------------------------------------

ROLLBACK_REQUIRED=true

log "Installing certificate using native Proxmox certificate manager..."

native_install "${WORK}/src.pem" "${WORK}/src.key" ||
    die "Native certificate installation failed."

verify_installed "${WORK}/src.pem" "${WORK}/src.key" ||
    die "Installed certificate verification failed."

log "Installed certificate and private key verification passed."

if ! activate_certificate "$NEW_FP"; then
    die "Deployment verification failed; initiating rollback."
fi

ROLLBACK_REQUIRED=false

log "Deployment succeeded for ${DOMAIN}."
log "Installed certificate fingerprint: ${NEW_FP}"

exit 0
```

## Appendix C: TrueNAS HE authenticator source

**Installed location:** /mnt/data_pool/acme-deploy/scripts/he-dns-authenticator, root:acme-deploy 0750. This is not an installer for PBS/PVE.

**Source provenance:** Supplied verbatim from installed file by the owner. Local Python AST syntax validation succeeded. 199 lines, 4883 bytes matches recorded installed size. Local SHA256 `1e479d831578bcbd834137041a41cd2d604ce1ad380124b4eb3ddd830541e8d2`; compare on TrueNAS when maintaining this runbook (no host-side hash was supplied). Secret value is deliberately not included; see Section 8.3 to create it separately.

```python
#!/usr/bin/python3

"""
Hurricane Electric Dynamic TXT authenticator for TrueNAS SCALE.

TrueNAS invocation:
    script set domain validation_name validation_content
    script unset domain validation_name validation_content

This authenticator is restricted to truenas.chilimac.org.
"""

import os
import re
import sys
import syslog
import ssl
import urllib.parse
import urllib.request

from pathlib import Path


# ============================================================
# Configuration
# ============================================================

DOMAIN = "truenas.chilimac.org"
RECORD = "_acme-challenge.truenas.chilimac.org"

UPDATE_URL = "https://dyn.dns.he.net/nic/update"

PASSWORD_FILE = Path(
    "/mnt/data_pool/acme-deploy/credentials/he-ddns-password"
)

LOG_TAG = "he-dns-authenticator"
HTTP_TIMEOUT = 20

os.umask(0o077)

syslog.openlog(
    LOG_TAG,
    syslog.LOG_PID,
    syslog.LOG_DAEMON
)


# ============================================================
# Logging
# ============================================================

def log(message, priority=syslog.LOG_INFO):
    syslog.syslog(priority, message)
    print(message, flush=True)


def fail(message):
    log(f"ERROR: {message}", syslog.LOG_ERR)
    sys.exit(1)


# ============================================================
# Hurricane Electric DNS update
# ============================================================

def update_txt_record(value):

    try:
        password = PASSWORD_FILE.read_text().strip()
    except OSError:
        fail("Unable to read DDNS credential file")

    if not password:
        fail("DDNS credential file is empty")

    payload = urllib.parse.urlencode({
        "hostname": RECORD,
        "password": password,
        "txt": value
    }).encode("ascii")

    request = urllib.request.Request(
        UPDATE_URL,
        data=payload,
        headers={
            "Content-Type":
                "application/x-www-form-urlencoded",
            "User-Agent":
                "TrueNAS-HE-ACME-Authenticator/1.0"
        },
        method="POST"
    )

    # Require normal TLS certificate validation.
    context = ssl.create_default_context()

    try:
        with urllib.request.urlopen(
            request,
            timeout=HTTP_TIMEOUT,
            context=context
        ) as response:

            result = response.read(4096).decode(
                "utf-8",
                errors="replace"
            ).strip()

    except Exception as exc:
        # Do not log request contents or credentials.
        fail(f"HE HTTPS request failed: {type(exc).__name__}")

    response_code = result.split()[0] if result else ""

    if response_code in ("good", "nochg"):
        log(
            f"HE DNS update accepted for {RECORD}: "
            f"{response_code}"
        )
        return

    # Log only recognized response codes, not arbitrary
    # response content that could contain sensitive data.
    known_errors = {
        "badauth": "Authentication failed",
        "nohost": "DNS record not found",
        "notfqdn": "Invalid DNS record name",
        "abuse": "Updates blocked by provider",
        "911": "Provider temporarily unavailable",
        "badagent": "Client rejected by provider",
        "dnserr": "Provider DNS error"
    }

    fail(
        known_errors.get(
            response_code,
            "Unexpected response from HE DNS"
        )
    )


# ============================================================
# Main
# ============================================================

def main():

    if len(sys.argv) != 5:
        fail(
            "Usage: he-dns-authenticator "
            "{set|unset} domain validation_name validation_content"
        )

    action, domain, validation_name, validation_content = \
        sys.argv[1:]

    domain = domain.rstrip(".").lower()
    validation_name = validation_name.rstrip(".").lower()

    if action not in ("set", "unset"):
        fail("Unsupported authenticator action")

    if domain != DOMAIN:
        fail("Requested domain is not authorized")

    if validation_name != RECORD:
        fail("Requested TXT record is not authorized")

    if not re.fullmatch(
        r"[A-Za-z0-9_-]{43}",
        validation_content
    ):
        fail("Invalid ACME DNS validation content")

    log(f"Processing {action.upper()} request for {DOMAIN}")

    if action == "set":

        update_txt_record(validation_content)

        log(
            "SET completed successfully; "
            "TrueNAS will handle DNS propagation delay"
        )

    elif action == "unset":

        # HE dynamic DNS requires a persistent TXT record.
        # Retain the existing value for the next renewal
        # to overwrite.
        log(
            "UNSET completed; permanent dynamic TXT "
            "record retained"
        )


if __name__ == "__main__":
    main()
```

---

**End of runbook.** Retain this revision as the implementation baseline and update certificate-generation evidence after the first unattended renewals.
