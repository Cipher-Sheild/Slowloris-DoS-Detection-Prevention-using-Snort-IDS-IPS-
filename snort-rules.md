# Snort Rules (Overview)

Custom Snort rules were written to:
- Identify abnormal HTTP header patterns
- Detect excessive concurrent connections
- Flag Slowloris-style behavior

Rule logic focused on **behavioral patterns**
rather than hard-coded signatures.

1) AS IPS :drop tcp any any -> any 80 ( msg:"BLOCKED Slowloris DoS attempt - high SYN rate"; threshold:type both, track by_src, count 50, seconds 10; sid:10000003; rev:1; )

2) AS IDS :alert tcp any any -> any 80 (msg:" Slowloris Dos attack is detected"; sid:10000006; rev:1;)
