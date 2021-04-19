## nmap
Found that the group is using:
- PostgreSQL DB 9.6.0 or later
- WSGIServer/0.2 CPython/3.8.5 (twice)

using cvedetails.com, we see that postgresql 9.6.0 is vulnerable to multiple attacks, including but not limited to: CVE-2016-2193, CVE-2016-0766 (rated 9.0), possible CVE-2016-5424 & possible CVE-2016-7084



## metasploit


## sqlmap
- sqlmap -u "157.230.77.141:8000" --level 5

- sqlmap -u "157.230.77.141:8000/register" --level 5

- sqlmap -u "157.230.77.141:8000/login" --level 5
