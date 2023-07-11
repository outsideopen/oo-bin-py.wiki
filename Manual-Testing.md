<p align="center">
<a href="#tunnels">Tunnels</a> &mdash;
<a href="#dns">DNS</a> &mdash;
<a href="#rdp">RDP</a> &mdash;
<a href="#vnc">VNC</a> &mdash;
<a href="#hexme">HexMe</a> &mdash;
<a href="#macme">MacMe</a>
</p>

## Tunnels
`oo tunnels cpsa`

Expected output:

- Multiple tabs should be opened
- Tabs should load sucessfully (you might get a self signed cert warning that needs to be accepted first)

---

`oo tunnels svsb`

Expected output:

Error: Socks tunnel already in use.

---

`oo tunnels stop`

Expected output:

`cpsa` should be stopped

---

`oo tunnels svsb`

Expected output:

- Multiple tabs should be opened
- Tabs should load sucessfully (you might get a self signed cert warning that needs to be accepted first)

---

`oo tunnels status`

Expected output:

`svsb` should be running

---

`oo tunnels stop`

Expected output:

`svsb` should be stopped

---

## DNS

`oo dnsme cpsa.com`

Expected output:

(There is a bug with dnspython that outputs `we have com` at the top of the dns output)

```
Registrar Info
Registrar: GoDaddy.com, LLC
cpsa.com expires in x days on 2023-12-07 05:00:00-08:00

A Records
20.104.79.251

MX Records
10 d136783a.ess.barracudanetworks.com.
20 d136783b.ess.barracudanetworks.com.

NS Records
dns1.easydns.com.
dns2.easydns.net.
dns3.easydns.ca.

Reverse DNS

SPF Records
"v=spf1 a ip4:64.40.187.24 ip4:208.124.158.3 ip4:192.254.121.248 ip4:23.21.109.197 ip4:23.21.109.212 ip4:147.160.167.0/26 include:spf.protection.outlook.com include:spf.ess.barracudanetworks.com  include:mail.zendesk.com  include:customers.clickdimensions." "com ~all"

DMARC Record
"v=DMARC1;p=none;rua=mailto:dmarcreports@cpsa.com"

DKIM Records (Office 365 only)
selector1-cpsa-com._domainkey.cpsa1.onmicrosoft.com.
selector2-cpsa-com._domainkey.cpsa1.onmicrosoft.com.

TXT Records
"MS=ms94832132"
"google-site-verification:Fl-CNM2_ntrZn873SmG_2gSppK23V0yhV2b38WDE-Gs"
"google-site-verification=_orFFekb1KqVGi4x-Oqohj6q6CG2yeik8J8Elq8dntQ"
"v=spf1 a ip4:64.40.187.24 ip4:208.124.158.3 ip4:192.254.121.248 ip4:23.21.109.197 ip4:23.21.109.212 ip4:147.160.167.0/26 include:spf.protection.outlook.com include:spf.ess.barracudanetworks.com  include:mail.zendesk.com  include:customers.clickdimensions." "com ~all"
```

---

`oo dnsme sblandtrust.org`

Expected output:

```
Registrar Info
Registrar: eNom, Inc.
sblandtrust.org expires in x days on 2024-04-15 18:01:51-07:00

A Records
104.21.6.15
172.67.134.40

MX Records
0  sblandtrust-org.mail.protection.outlook.com.

NS Records
andy.ns.cloudflare.com.
jill.ns.cloudflare.com.

Reverse DNS

SPF Records
"v=DMARC1; p=reject; pct=100; rua=mailto:re+kvpetjdn33t@dmarc.postmarkapp.com; sp=none; aspf=r;"
"v=spf1 a mx include:emailsrvr.com ip4:98.179.254.45 include:spf.protection.outlook.com include:spf.emailsignatures365.com -all"

DMARC Record
"v=DMARC1; p=none; pct=100; rua=mailto:re+kvpetjdn33t@dmarc.postmarkapp.com; sp=none; aspf=r;"

DKIM Records (Office 365 only)
selector1-sblandtrust-org._domainkey.sblandtrust.onmicrosoft.com.
selector2-sblandtrust-org._domainkey.sblandtrust.onmicrosoft.com.

TXT Records
"MS=ms94881117"
"MS=F30A2E1406D9CE02007CC6D4DE562B4EC3A77BFC"
"google-site-verification=M9hgyfWyIdN9qWqbVm55D9boNz0AKxn35bNTUojIsCE"
"v=DMARC1; p=reject; pct=100; rua=mailto:re+kvpetjdn33t@dmarc.postmarkapp.com; sp=none; aspf=r;"
"v=spf1 a mx include:emailsrvr.com ip4:98.179.254.45 include:spf.protection.outlook.com include:spf.emailsignatures365.com -all"
```

---

## RDP

`oo rdp svsb svsb-dc3`

Expected output:

On the terminal:

`RDP url: rdp://127.0.0.1:60022`

**WSL**

**mstsc** should start (with maybe the correct profile)

**Mac**

Will open **Microsoft Remote Desktop App**, but will not start a profile

---

`oo rdp svsb 10.50.1.151`

Expected output:

`RDP url: rdp://127.0.0.1:36125` (port will be dynamically assigned)

---

`oo rdp status`

Expected output:

`svsb` on port `60022`
`svsb` on port `36125` (dynamically assigned as above)

---

`oo rdp stop`

Expected output:

Stop the 2 tunnels as described above

---

`oo rdp status`

Expected output:

`No tunnels running!`

---

## VNC

`oo vnc ehy creative-backup`

Expected output:

`VNC url: vnc://127.0.0.1:60002`

VNC profile should be started

---

`oo vnc ehy 10.20.70.7`

Expected output:

`VNC url: vnc://127.0.0.1:48625` (port will be dynamically assigned)

---

`oo vnc status`

Expected output:

`ehy` on port `60002`
`ehy` on port `48625` (dynamically assigned as above)

---

`oo vnc stop`

Expected output:

Stop the 2 tunnels as described above

---

`oo vnc status`

Expected output:

`No tunnels running!`

---

<!-- ## Updates -->

<!-- `oo --update` -->

<!-- Expected output: -->

<!-- --- -->

## Hexme

`oo hexme`

Expected output:

- Created a random 32 character string
- Copied to clipboard

---

## Macme

`oo macme bc:d0:74:0a:b5:e8`\
`oo macme bcd0740ab5e8`\
`oo macme bc-d0-74-0a-b5-e8`\
`oo macme bcd0.740a.b5e8`

Expected output:

`Apple, Inc.`

---

`oo macme  3c:21:9c:ff:ff:ff`

Expected output:

`Intel Corporate`
