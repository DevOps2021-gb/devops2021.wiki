# NMAP
`nmap -v -A -sV 144.126.244.138`

**Found:**
* Open ports:	22, 9200, 9090, 4567, 3000
* Port 22: found 3 keys: RSA, ECDSA, ED25519

`nmap -v -A -sV minitwit-mysql-fra1-65775-do-user-8747419-0.b.db.ondigitalocean.com`

**Found:**
nothing of note → is blocking our ping probes

`nmap -v -A -sV -Pn minitwit-mysql-fra1-65775-do-user-8747419-0.b.db.ondigitalocean.com`

**Found:**
* Open port:	22, 113	(closed)
* Version: couldn’t determine

nginx version found, but cvedetails has no known vulnerabilities for this version

# Cross site scripting
Posting:	<h1 onload=alert('test1')> hi </h1>

Shown as:	%3Ch1+onload%3Dalert%28%27test1%27%29%3E+hi+%3C%2Fh1%3E

# Metasploit pentesting
**Setup:**

`sudo docker pull kalilinux/kali`

`sudo docker run -t -i kalilinux/kali /bin/bash`

`apt-get update`

`apt-get install metasploit-framework`

`service postgresql start`

`msfdb reinit		#if first time running`

`msfconsole`

**Testing:**

`load wmap`

`wmap_sites -a http://144.126.244.138`

`wmap_sites -l`

`wmap_targets -t 144.126.244.138`

`wmap_run -t`

`wmap_run -e`

`vulns`

**Found vulnerabilities:**

| Timestamp  | Host | Name | References |
|---|---|---|---|
|   |   |   |   |

**Testing:**

`load wmap`

`wmap_sites -a http://144.126.244.138:4567/public `

`wmap_sites -l`

`wmap_targets -t 144.126.244.138`

`wmap_run -t`

`wmap_run -e`

`vulns`

**Found vulnerabilities:**
| Timestamp  | Host | Name | References |
|---|---|---|---|
|   |   |   |   |


# SQL map

`sqlmap -u "http://144.126.244.138:4567" --level 5 `

`sqlmap -u "http://144.126.244.138:4567/login" --level 5 `

`sqlmap -u "http://144.126.244.138:4567/register" --level 5 `

_NO SQL Injection or XSS vulnerabilities found_

# Traces in log
Traces of the penetration testing were found in the logs.

**LOG examples:**

INFO: Endpoints : Message :: GET http://144.126.244.138:4567/%28CASE%20WHEN%202227%3D9888%20THEN%202227%20ELSE%20NULL%20END%29 body: {} headers: {}

Group L reported an cross scripting message which worked  
after failing to reproduce we saw in the log that no such message was ever loged  
