# ossh-swarm-wordlists

Daily exports from my swarm of SSH honeypots.  

## Available Data

All datasets are sorted by count in descending order, i.e. the first line of each file is the most commonly used value.  
Datasets starting with `new` represent values that have never been seen before the given period. For example `new-passwords-1d.txt` will contain the passwords used in the last 24 hours that have not been seen in the data before `now - 24 hours`. 

| Dataset | Records | Description |
| --- | --- | --- |
| hosts-1d | 649 | Hosts that connected within the last 24 hours. |
| hosts-3d | 1513 | Hosts that connected within the last 3 days. |
| hosts-1w | 3238 | Hosts that connected within the last 7 days. |
| hosts-3w | 8888 | Hosts that connected within the last 21 days. |
| hosts-1m | 11684 | Hosts that connected within the last month. |
| hosts-3m | 30723 | Hosts that connected within the last 3 months. |
| users-1d | 1077 | Usernames used to connect within the last 24 hours. |
| users-3d | 1324 | Usernames used to connect within the last 3 days. |
| users-1w | 1612 | Usernames used to connect within the last 7 days. |
| users-3w | 4182 | Usernames used to connect within the last 21 days. |
| users-1m | 4639 | Usernames used to connect within the last month. |
| users-3m | 29276 | Usernames used to connect within the last 3 months. |
| passwords-1d | 4976 | Passwords used to connect within the last 24 hours. |
| passwords-3d | 8524 | Passwords used to connect within the last 3 days. |
| passwords-1w | 15606 | Passwords used to connect within the last 7 days. |
| passwords-3w | 42129 | Passwords used to connect within the last 21 days. |
| passwords-1m | 62467 | Passwords used to connect within the last month. |
| passwords-3m | 131338 | Passwords used to connect within the last 3 months. |
| destinations-1d | 2 | Destinations of proxy attempts within the last 24 hours. |
| destinations-3d | 11 | Destinations of proxy attempts within the last 3 days. |
| destinations-1w | 34 | Destinations of proxy attempts within the last 7 days. |
| destinations-3w | 74 | Destinations of proxy attempts within the last 21 days. |
| destinations-1m | 98 | Destinations of proxy attempts within the last month. |
| destinations-3m | 143 | Destinations of proxy attempts within the last 3 months. |
| payloads-1d | 59 | Payloads execution attempts within the last 24 hours. |
| payloads-3d | 100 | Payloads execution attempts within the last 3 days. |
| payloads-1w | 162 | Payloads execution attempts within the last 7 days. |
| payloads-3w | 244 | Payloads execution attempts within the last 21 days. |
| payloads-1m | 302 | Payloads execution attempts within the last month. |
| payloads-3m | 574 | Payloads execution attempts within the last 3 months. |
| new-hosts-1d | 0 | New hosts that connected within the last 24 hours. |
| new-hosts-3d | 0 | New hosts that connected within the last 3 days. |
| new-hosts-1w | 1 | New hosts that connected within the last 7 days. |
| new-hosts-3w | 127 | New hosts that connected within the last 21 days. |
| new-hosts-1m | 172 | New hosts that connected within the last month. |
| new-hosts-3m | 502 | New hosts that connected within the last 3 months. |
| new-users-1d | 0 | New usernames used to connect within the last 24 hours. |
| new-users-3d | 0 | New usernames used to connect within the last 3 days. |
| new-users-1w | 1 | New usernames used to connect within the last 7 days. |
| new-users-3w | 93 | New usernames used to connect within the last 21 days. |
| new-users-1m | 112 | New usernames used to connect within the last month. |
| new-users-3m | 166 | New usernames used to connect within the last 3 months. |
| new-passwords-1d | 701 | New passwords used to connect within the last 24 hours. |
| new-passwords-3d | 1143 | New passwords used to connect within the last 3 days. |
| new-passwords-1w | 1868 | New passwords used to connect within the last 7 days. |
| new-passwords-3w | 8058 | New passwords used to connect within the last 21 days. |
| new-passwords-1m | 13008 | New passwords used to connect within the last month. |
| new-passwords-3m | 55839 | New passwords used to connect within the last 3 months. |
| new-destinations-1d | 0 | New destinations of proxy attempts within the last 24 hours. |
| new-destinations-3d | 0 | New destinations of proxy attempts within the last 3 days. |
| new-destinations-1w | 1 | New destinations of proxy attempts within the last 7 days. |
| new-destinations-3w | 20 | New destinations of proxy attempts within the last 21 days. |
| new-destinations-1m | 21 | New destinations of proxy attempts within the last month. |
| new-destinations-3m | 22 | New destinations of proxy attempts within the last 3 months. |
| new-payloads-1d | 0 | New payloads execution attempts within the last 24 hours. |
| new-payloads-3d | 0 | New payloads execution attempts within the last 3 days. |
| new-payloads-1w | 1 | New payloads execution attempts within the last 7 days. |
| new-payloads-3w | 79 | New payloads execution attempts within the last 21 days. |
| new-payloads-1m | 85 | New payloads execution attempts within the last month. |
| new-payloads-3m | 107 | New payloads execution attempts within the last 3 months. |
