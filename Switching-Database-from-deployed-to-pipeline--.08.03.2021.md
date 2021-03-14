## Issues:
* Database was deployed using vagrant when simulation started
* After CI and CD was done the database used wasn't the one deployed

## Attempts to solve:
* SSH into server:
  * Didn't have keys from vagrant deploy --> failed
* Reset root user through digital ocean --> access to web terminal
* Web terminal --> add ssh public key to authorized users
* SSH into webserver & used mysqldump to get database dump
* Alter database dump to fit latest model
* Tranfer altered database to remote database server
## Final actions taken:
* redeploy and change floating ip to point to new server
* Sigh of relief

