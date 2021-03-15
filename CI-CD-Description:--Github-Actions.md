## Continuous Integration
* Maven build with tests being run
* Happens on every push/pull request
* This build has to pass for a pull request to be merged
* Utilizes caching for maven dependencies - run time usually under a minute
* Included tests make use of remote database
    * database credentials are provided using Github Secrets
## Continuous Deployment
* Happens on every push to main
    * Only pull request are allowed for main
* Split into Build and Deploy phase
    * Build phase has to pass for deploy phase to run
* Deploys docker containers to a Digital Ocean droplet
    * Github actions build minitwit image, pushes it to DockerHub and starts the containers on the remote server using docker-compose
* Deploys using SSH private key - provided as Github Secrets
    * Only root user and Github Actions has SSH access
* Use minitwit container uses a remote database
    * Database secrets are provided using Github Secrets
* We transfer docker-compose and prometheus config file from the repository to the remote server using wget

### Secrets
* Database connection string
* Test database connection string
* Database username and password
* DigitalOcean access token
* DockerHub username and password
* SSH host, username and private key
