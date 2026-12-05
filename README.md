# ossh-swarm-wordlists

Daily exports from my swarm of SSH honeypots.  

## Available Data

All datasets are sorted by count in descending order, i.e. the first line of each file is the most commonly used value.  
Datasets starting with `new` represent values that have never been seen before the given period. For example `new-passwords-1d.txt` will contain the passwords used in the last 24 hours that have not been seen in the data before `now - 24 hours`. 

| Dataset | Records | Description |
| --- | --- | --- |
| hosts-1d | 612 | Hosts that connected within the last 24 hours. |
| hosts-3d | 1642 | Hosts that connected within the last 3 days. |
| hosts-1w | 3257 | Hosts that connected within the last 7 days. |
| hosts-3w | 8867 | Hosts that connected within the last 21 days. |
| hosts-1m | 11842 | Hosts that connected within the last month. |
| hosts-3m | 31447 | Hosts that connected within the last 3 months. |
| users-1d | 1040 | Usernames used to connect within the last 24 hours. |
| users-3d | 1254 | Usernames used to connect within the last 3 days. |
| users-1w | 1865 | Usernames used to connect within the last 7 days. |
| users-3w | 4138 | Usernames used to connect within the last 21 days. |
| users-1m | 4796 | Usernames used to connect within the last month. |
| users-3m | 29743 | Usernames used to connect within the last 3 months. |
| passwords-1d | 4936 | Passwords used to connect within the last 24 hours. |
| passwords-3d | 10589 | Passwords used to connect within the last 3 days. |
| passwords-1w | 16841 | Passwords used to connect within the last 7 days. |
| passwords-3w | 40303 | Passwords used to connect within the last 21 days. |
| passwords-1m | 61508 | Passwords used to connect within the last month. |
| passwords-3m | 134852 | Passwords used to connect within the last 3 months. |
| destinations-1d | 3 | Destinations of proxy attempts within the last 24 hours. |
| destinations-3d | 27 | Destinations of proxy attempts within the last 3 days. |
| destinations-1w | 50 | Destinations of proxy attempts within the last 7 days. |
| destinations-3w | 91 | Destinations of proxy attempts within the last 21 days. |
| destinations-1m | 96 | Destinations of proxy attempts within the last month. |
| destinations-3m | 154 | Destinations of proxy attempts within the last 3 months. |
| payloads-1d | 70 | Payloads execution attempts within the last 24 hours. |
| payloads-3d | 121 | Payloads execution attempts within the last 3 days. |
| payloads-1w | 140 | Payloads execution attempts within the last 7 days. |
| payloads-3w | 223 | Payloads execution attempts within the last 21 days. |
| payloads-1m | 278 | Payloads execution attempts within the last month. |
| payloads-3m | 566 | Payloads execution attempts within the last 3 months. |
| new-hosts-1d | 0 | New hosts that connected within the last 24 hours. |
| new-hosts-3d | 0 | New hosts that connected within the last 3 days. |
| new-hosts-1w | 1 | New hosts that connected within the last 7 days. |
| new-hosts-3w | 126 | New hosts that connected within the last 21 days. |
| new-hosts-1m | 178 | New hosts that connected within the last month. |
| new-hosts-3m | 514 | New hosts that connected within the last 3 months. |
| new-users-1d | 0 | New usernames used to connect within the last 24 hours. |
| new-users-3d | 0 | New usernames used to connect within the last 3 days. |
| new-users-1w | 1 | New usernames used to connect within the last 7 days. |
| new-users-3w | 93 | New usernames used to connect within the last 21 days. |
| new-users-1m | 118 | New usernames used to connect within the last month. |
| new-users-3m | 167 | New usernames used to connect within the last 3 months. |
| new-passwords-1d | 246 | New passwords used to connect within the last 24 hours. |
| new-passwords-3d | 648 | New passwords used to connect within the last 3 days. |
| new-passwords-1w | 1596 | New passwords used to connect within the last 7 days. |
| new-passwords-3w | 7498 | New passwords used to connect within the last 21 days. |
| new-passwords-1m | 12748 | New passwords used to connect within the last month. |
| new-passwords-3m | 58081 | New passwords used to connect within the last 3 months. |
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
| new-payloads-1m | 90 | New payloads execution attempts within the last month. |
| new-payloads-3m | 107 | New payloads execution attempts within the last 3 months. |
