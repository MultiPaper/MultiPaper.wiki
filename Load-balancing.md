### What does a Load balancer do?
A load balancer automatically distributes players between servers to balance the load evenly between each server. 

### Why should I use a Load Balancer?
You will need to equally distribute your players between the servers otherwise MultiPaper will be useless and unable to give you any performance gains. You could tell 50 players to join server A, and another 50 players to join server B, but that system does not scale well as new players constantly want to join your server. Instead, a load balancer should be used.

### List of load balancers
1. Multipaper Master
Multipaper Master automatically load balances between servers when it is used as a Bungeecord plugin or as a standalone.
2. A Velocity proxy with the [VelocityLoadBalancer](https://github.com/bhopahk/VelocityLoadBalancer) plugin or the better, but unstable [BetterVelocityLoadBalancer](https://github.com/xymb-endcrystalme/BetterVelocityLoadBalancer/tree/vROTFL). Another purpose built velocity load balancer is [SimpleLoadBalancer](https://github.com/zekepari/SimpleLoadBalancer/)
3. [TCPShield](https://tcpshield.com/) which includes a built-in load balancer and ddos protection.
Enterprise services may even offer own custom load balancer that can also be applied to MultiPaper.
