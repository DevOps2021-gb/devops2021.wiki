# Prometheus / COllecting data
* Adding prometheus involved adding metrics endpoint, which prometheus calls at regular intervals to get information from the prometheus clients  
* Promethus gets current value and transfer it to grafana


## Logging done on event
1. Logging response time for frontage, is done by taking the difference between a timestamp taken before and one taken after the public timeline request is being registered.  
2. Number of requests is incremented before each request


### Logging number of users
* Each of these are recorded at a regular interval/period.
1. Logs number of users by taking count of number of users  
2. Logs number of messages by taking count of number of messages  
3. Logs number of followers by taking count of number of followers  
4. Logs CPU load by using OperatingSystemMXBean to get system information. CPU load is then average system load / number of processors 

## Grafana / Visualization
2 dashboards:  
1. For database information
  * Minitwit DB info: logs: users total, messages total, followers total, average followers per user and average messages per user
2. For minitwit information
  * Minitwit app: logs: requests total + response time on frontpage
3. For Prometheus information
  * Use a standard imported prometheus dashboard

