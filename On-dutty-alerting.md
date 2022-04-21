The on dutty alerting is configured in Grafana.

### Dashboards and alerts
The dashboard that has all the alerts is: **Alerting Dashboard consolidated** (https://coopdevs.grafana.net/d/I36Xk2Pnk/alerting-dashboard-consolidated?orgId=1)
The charts and alerts configured are:
 - Http Stauts Code 
    - *Alert*: status is outside range 100 and 399)
 - TLS Expiration (Soft). 
    - *Alert*:Certificate expires in less than 2 weeks, there is a rule that avoids to send the alert on weekend
 - TLS Expiration (Hard). 
    - *Alert*: Certificate expires in less than 4 days
 - Disc opcupation % 
    - *Alert*: Disc ocupation is higher than 85%

All the alerts are sending to Zulip channel.


#### Som Connexió
We have another dashboard for Som Connexió : **Alerting Dashboard** https://coopdevs.grafana.net/d/QIeyRTyWk/alerting-dashboard?orgId=1
Because Som Connexió alers are sending also to Telegram group. 