# Final Practice -- Notes

## Task 5: the monitoring signal

Had this CloudWatch alarm watching `AWS/ApplicationELB` `UnHealthyHostCount` existed before Task 2, it would have alerted us immediately that the broken Deployment's Pods were failing readiness checks (due to the mismatched label selector and port 8080 vs 8000) and leaving zero healthy targets behind the service. I chose a threshold of `>= 1` unhealthy host across two consecutive 60-second evaluation periods (matching the 1-minute metric publishing interval) with `treat_missing_data = "breaching"` so a complete lack of healthy targets triggers an alert rather than being treated as healthy.


