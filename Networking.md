# Overview
A client/server will only have the ability to initiate projectile launches/simulation if the `UTBTerminalBallisticsSubsystem` exists on that client/server.  
The existence of the `UTBTerminalBallisticsSubsystem` on a the client/server is based on the value of [`SimulationNetMode`](Configuration#ballistics) in the plugin configuration which allows for it to exist on the client, server, or on both.  

However, just because a projectile is simulated on one client that does not mean that it will automatically be simulated on any other client, or the server.  
Those implementation details are up to the end user, and I will cover some examples in the [Networking and Replication](#networkingandreplication) section.  

As an example, if "SimulationNetMode" is set to "Client", then any attempts from the server to simulate projectiles will not succeed, as the means to do so simply don't exist for the server.  
Likewise, for a client to initiate the simulation of a projectile when "SimulationNetMode" is set to "Server", it must first fire a server RPC to execute that function on the server, where the means for simulations are accessible.

## Motivations
The reasons for no default implementation of automatic replication of projectile simulation is twofold:
- First of all, any attempt on my part to perform networking and proper replication of simulations between clients and the server would force users into using that particular implementation, and that implementation may not be suited to everyone's needs. Besides that, I do not purport myself to be an expert on networking and do not wish to force users to use what might not be a good or correct system.
- Secondly, the method that you choose to replicate projectiles will heavily depend on your particular project and its needs. There is no end-all method. For example, depending on the number of clients and active projectiles, it may not be desirable to simulate every projectile on every client, or even to simulate them with authority on the server. After all, every client sees the world differently and the same goes for the server.

# Networking and Replication
1. One popular and simple method of projectile replication is to have the initiating client simulate that projectile, while also performing a multicast RPC to all other clients telling them to do the same. In this system, the initiating client is typically authoritive when it comes to the actual impacts, which may be problematic due to latency, packet loss, or even malicious actors.  

1. Another approach is to also use a multicast RPC that allows all clients to simulate the projectile and see whatever VFX it causes, but to make the server the authority when it comes to impacts and damage causing. The downside to this is that now the location of impacts and the path the projectile takes won't always look like what any client sees, but rather what the server sees which is always different.  

1. Alternatively, you can instead make the initiating client partially authoritive, subject to validation by the server. This method could apply to any form of multicast or other replication method providing flexibility while maintaining greater accuracy as the initiating client's experience will not be substantially different than what they expect.  

These are just a few examples and I am sure there are plenty of others, some of which are bound to be far superior to any of those mentioned above. I encourage you to do your research so that you can find the approach that best fits your project and its goals.
