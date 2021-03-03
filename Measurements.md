## Same for all:
* All information is logged to text files, with one line per measurement  
* All files have a date in its name and a new file is created each day for each type of information.
* All information is added along with a time stamp appended after  


## Logging done on event
1. Logging response time for frontage, is done by taking the difference between a timestamp taken before and one taken after the public timeline request is being registered.   


### Logging number of users
* Each of these are recorded at a regular interval/period.
1. Logs number of users by taking size of number of users  
2. Logs average number of followers by taking size of number of followers and saying count(followers)/count(users)
3. Logs CPU load by using OperatingSystemMXBean to get system information. CPU load is then average system load / number of processors 

#Visualization
From log to graph/number  
Todo  
