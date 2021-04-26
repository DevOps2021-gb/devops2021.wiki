## nmap
Found that the group is using:
- PostgreSQL DB 9.6.0 or later
- WSGIServer/0.2 CPython/3.8.5 (twice)

using cvedetails.com, we see that postgresql 9.6.0 is vulnerable to multiple attacks, including but not limited to: CVE-2016-2193, CVE-2016-0766 (rated 9.0), possible CVE-2016-5424 & possible CVE-2016-7084

## metasploit  
wmap_sites -l  
     Id  Vhost           Host            Port  SSL    Path  
     --  -----           ----            ----  ---    ----  
     0   157.230.77.141  157.230.77.141  8000  false  /  
     1   157.230.77.141  157.230.77.141  8000  false  /login/  
     2   157.230.77.141  157.230.77.141  8000  false  /register/  
     3   157.230.77.141  157.230.77.141  8000  false  /timeline/  
     4   157.230.77.141  157.230.77.141  8000  false  /public/  


## sqlmap
nothing found

- sqlmap -u "157.230.77.141:8000" --level 5

parameter 'User-Agent' appears to be 'MySQL AND boolean-based blind' injectable (with --string="Lezlie Colo")

parameter 'User-Agent' does not seem to be injectable

heuristic (extended) test shows that the back-end DBMS could be 'H2'

parameter 'Referer' appears to be 'AND boolean-based blind' injectable

parameter 'Referer' does not seem to be injectable

parameter 'Host' does not seem to be injectable

\<run ended\>

- sqlmap -u "157.230.77.141:8000/login" --level 5

heuristic (basic) test shows that URI parameter '#1*' might not be injectable

URI parameter '#1*' does not seem to be injectable

heuristic (basic) test shows that parameter 'User-Agent' might not be injectable

parameter 'User-Agent' does not seem to be injectable

heuristic (basic) test shows that parameter 'Referer' might not be injectable

parameter 'Referer' does not seem to be injectable

heuristic (basic) test shows that parameter 'Host' might not be injectable

parameter 'Host' does not seem to be injectable

\<run ended\>

- sqlmap -u "157.230.77.141:8000/register" --level 5

heuristic (basic) test shows that URI parameter '#1*' might not be injectable

URI parameter '#1*' does not seem to be injectable

heuristic (basic) test shows that parameter 'User-Agent' might not be injectable

parameter 'User-Agent' does not seem to be injectable

heuristic (basic) test shows that parameter 'Referer' might not be injectable

parameter 'Referer' does not seem to be injectable

heuristic (basic) test shows that parameter 'Host' might not be injectable

parameter 'Host' does not seem to be injectable

\<run ended\>
