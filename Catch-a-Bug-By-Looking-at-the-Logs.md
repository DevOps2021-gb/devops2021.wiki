Team A: Nikolaj, Frederik - is only allowed to look at the logs in order to isolate the component in which the bug is
Team B: Jonas - introduces bugs in the deployed system and notifies Team A

Team B introduced the following errors:
1. When a user registers their username is always lowercase
2. On the timeline pages, no limit is added to how many tweets are displayed
3. The gauge "total amount of message" on Prometheus is set to null 

## Could Team A isolate the problematic component? 
Partially - Bug 3 was seen in the logs as:

 "WARNING: MaintenanceServiceMaintenacne: scheduler thread  :  Cannot invoke "io.prometheus.client.Gauge.set(double)" because "services.MaintenanceService.messages" is null"


## If not, how could it have been caught with a better logging infrastructure?
To catch these errors more detailed logging of requests and system actions are needed. 
To accommodate this we started logging all requests and their payloads. Bug 1 and 2 are immediately seen in the logs after making this change. For 1 the username in the payload is lowercase and for 2 the payload is way too large in the logs. 