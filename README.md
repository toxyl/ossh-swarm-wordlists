# ossh-swarm-wordlists

Daily exports from my swarm of SSH honeypots.  

## Available Data

All datasets are sorted by count in descending order, i.e. the first line of each file is the most commonly used value.  
Datasets starting with `new` represent values that have never been seen before the given period. For example `new-passwords-1d.txt` will contain the passwords used in the last 24 hours that have not been seen in the data before `now - 24 hours`. 

| Dataset | Records | Description |
| --- | --- | --- |
| hosts-1d | 531 | Hosts that connected within the last 24 hours. |
| hosts-3d | 1472 | Hosts that connected within the last 3 days. |
| hosts-1w | 3277 | Hosts that connected within the last 7 days. |
| hosts-3w | 8936 | Hosts that connected within the last 21 days. |
| hosts-1m | 11965 | Hosts that connected within the last month. |
| hosts-3m | 31935 | Hosts that connected within the last 3 months. |
| users-1d | 1064 | Usernames used to connect within the last 24 hours. |
| users-3d | 1344 | Usernames used to connect within the last 3 days. |
| users-1w | 2844 | Usernames used to connect within the last 7 days. |
| users-3w | 4182 | Usernames used to connect within the last 21 days. |
| users-1m | 5039 | Usernames used to connect within the last month. |
| users-3m | 30382 | Usernames used to connect within the last 3 months. |
| passwords-1d | 7047 | Passwords used to connect within the last 24 hours. |
| passwords-3d | 8715 | Passwords used to connect within the last 3 days. |
| passwords-1w | 28961 | Passwords used to connect within the last 7 days. |
| passwords-3w | 53998 | Passwords used to connect within the last 21 days. |
| passwords-1m | 63122 | Passwords used to connect within the last month. |
| passwords-3m | 145759 | Passwords used to connect within the last 3 months. |
| destinations-1d | 6 | Destinations of proxy attempts within the last 24 hours. |
| destinations-3d | 10 | Destinations of proxy attempts within the last 3 days. |
| destinations-1w | 45 | Destinations of proxy attempts within the last 7 days. |
| destinations-3w | 73 | Destinations of proxy attempts within the last 21 days. |
| destinations-1m | 78 | Destinations of proxy attempts within the last month. |
| destinations-3m | 137 | Destinations of proxy attempts within the last 3 months. |
| payloads-1d | 46 | Payloads execution attempts within the last 24 hours. |
| payloads-3d | 55 | Payloads execution attempts within the last 3 days. |
| payloads-1w | 102 | Payloads execution attempts within the last 7 days. |
| payloads-3w | 186 | Payloads execution attempts within the last 21 days. |
| payloads-1m | 203 | Payloads execution attempts within the last month. |
| payloads-3m | 502 | Payloads execution attempts within the last 3 months. |
| new-hosts-1d | 0 | New hosts that connected within the last 24 hours. |
| new-hosts-3d | 1 | New hosts that connected within the last 3 days. |
| new-hosts-1w | 16 | New hosts that connected within the last 7 days. |
| new-hosts-3w | 155 | New hosts that connected within the last 21 days. |
| new-hosts-1m | 173 | New hosts that connected within the last month. |
| new-hosts-3m | 573 | New hosts that connected within the last 3 months. |
| new-users-1d | 0 | New usernames used to connect within the last 24 hours. |
| new-users-3d | 1 | New usernames used to connect within the last 3 days. |
| new-users-1w | 4 | New usernames used to connect within the last 7 days. |
| new-users-3w | 107 | New usernames used to connect within the last 21 days. |
| new-users-1m | 115 | New usernames used to connect within the last month. |
| new-users-3m | 178 | New usernames used to connect within the last 3 months. |
| new-passwords-1d | 180 | New passwords used to connect within the last 24 hours. |
| new-passwords-3d | 507 | New passwords used to connect within the last 3 days. |
| new-passwords-1w | 3432 | New passwords used to connect within the last 7 days. |
| new-passwords-3w | 10320 | New passwords used to connect within the last 21 days. |
| new-passwords-1m | 13282 | New passwords used to connect within the last month. |
| new-passwords-3m | 67296 | New passwords used to connect within the last 3 months. |
| new-destinations-1d | 0 | New destinations of proxy attempts within the last 24 hours. |
| new-destinations-3d | 1 | New destinations of proxy attempts within the last 3 days. |
| new-destinations-1w | 2 | New destinations of proxy attempts within the last 7 days. |
| new-destinations-3w | 21 | New destinations of proxy attempts within the last 21 days. |
| new-destinations-1m | 21 | New destinations of proxy attempts within the last month. |
| new-destinations-3m | 23 | New destinations of proxy attempts within the last 3 months. |
| new-payloads-1d | 0 | New payloads execution attempts within the last 24 hours. |
| new-payloads-3d | 1 | New payloads execution attempts within the last 3 days. |
| new-payloads-1w | 4 | New payloads execution attempts within the last 7 days. |
| new-payloads-3w | 85 | New payloads execution attempts within the last 21 days. |
| new-payloads-1m | 90 | New payloads execution attempts within the last month. |
| new-payloads-3m | 111 | New payloads execution attempts within the last 3 months. |
