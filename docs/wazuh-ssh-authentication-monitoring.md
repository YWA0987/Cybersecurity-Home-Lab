# Detecting repeated SSH login failures in Wazuh

On December 6, 2026, I tested whether six synthetic SSH failures from one source would trigger a rule I wrote. Wazuh Discover returned one indexed alert for the rule. I also built a dashboard to see which sources appeared in the failed-login alerts and when those alerts occurred.

## Building the dashboard

I reused the SSH sample log already monitored on my Wazuh 4.14.11 appliance. In Explore → Visualize, I selected the `wazuh-alerts-*` index pattern and filtered the alerts to that file and the failed-authentication group. [Wazuh appliance setup](wazuh-siem-deployment.md)

```text
location: /var/log/soc-task11-auth.log AND rule.groups: "authentication_failed"
```

I saved both panels on the **SSH Authentication Monitoring** dashboard and selected **Last 7 days** to include both lab sessions.

| Panel | How I counted alert records | What I saw |
| --- | --- | --- |
| SSH Failure Alerts by Source IP | Terms aggregation on `data.srcip` | 5 for `192.0.2.20` and 2 for `192.0.2.10` |
| SSH Failure Alerts Over Time | Date histogram on `timestamp` in three-hour buckets | Two nonempty buckets with 3 and 5 records |

![Wazuh dashboard showing five and two alert records by source IP and three and five in the two nonempty time buckets](../screenshots/wazuh/ssh-authentication-dashboard.png)

The IP panel accounted for **7 records** and the time panel for **8**. The IP aggregation needs a populated `data.srcip` to place a record in a bucket. I couldn’t verify what caused the one-record difference.

## Writing the correlation rule

I created rule **100120** in `/var/ossec/etc/rules/soc_task12_rules.xml` on the Wazuh manager and restarted the manager to load it. I used `if_matched_sid` to select base SSH failure rule **5760** and `same_srcip` to group failures from one source. I set the threshold to **6 failures within 600 seconds** and the alert level to **10**. [View the rule XML transcribed from my configuration](../configs/wazuh/soc_task12_rules.xml)

![Wazuh rule 100120 with level 10, frequency 6, timeframe 600, base rule 5760, and the same-source condition](../screenshots/wazuh/ssh-failure-rule.png)

## Testing the rule

From the Wazuh VM console, I appended six timestamped syslog entries to the monitored file. Each entry represented a failed SSH password for the sample account `labuser` from `192.0.2.20`.

![Six synthetic SSH failed-password records from the same sample account and source address](../screenshots/wazuh/synthetic-ssh-log.png)

In Discover, I searched a **15-minute window** for the custom rule and the source address from my test.

```text
rule.id: "100120" AND data.srcip: "192.0.2.20"
```

The search returned **one hit at 18:13:26.669** on December 6 in the dashboard’s displayed time. That gave me an indexed alert I could trace back to my local test input. Collecting logs from a separate endpoint remains a [roadmap item](../PROJECT_ROADMAP.md).

![Wazuh Discover showing the custom rule and test address in the filter, one hit, and the indexed event timestamp](../screenshots/wazuh/ssh-rule-discover.png)
