You will need to equally distribute your players between the servers otherwise MultiPaper will be useless and unable to give you any performance gains. You could tell 50 players to join server A, and another 50 players to join server B, but that system does not scale well as new players constantly want to join your server. Instead, a load balancer should be installed to do this for you.

A load balancer automatically distributes players between servers to balance the load evenly between each server. A few options for doing this with Minecraft servers are listed below. Enterprises may even have their own custom load balancer that can also be applied to MultiPaper.

1. A BungeeCord proxy with the [PlayerBalancer](https://www.spigotmc.org/resources/playerbalancer.55011/) plugin.
2. A Velocity proxy with the [VelocityLoadBalancer](https://github.com/bhopahk/VelocityLoadBalancer) plugin.
3. [TCPShield](https://tcpshield.com/) which includes a built-in load balancer and ddos protection.