---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Introduction to IP]] | [[IPv4 and Ipv6]] | [[Network Types]] | [[Network Devices]]

- [[#Autonomous system]]
- [[#Types of routing protocols]]
    - [[#link state routing protocols]]
    - [[#distance vector protocols]]
        - [[#A look at distance vector protocols ]]
    - [[#Link State protocols]]
        - [[#WHY]]
        - [[#WHAT IS IT?]]
        - [[#Ex of “State”]]
        - [[#Effect ]]
Routing protocols fall into two main categories, interior gateway protocols and exterior gateway protocols
  
Interior gateway protocols are used by routers to share information within a single **autonomous system.**
# Autonomous system
- a collection of networks that all fall under the control of a single network operator.
    - Ex:
        - large corporation that needs to route data between their many offices and each of which might have their own local area network.
            
            png
            
        - the many routers employed by an Internet service provider whose reaches are usually national in scale.
vs
**Exterior routing protocols**
used for the exchange of information between independent autonomous systems
  
# Types of routing protocols
## link state routing protocols
## distance vector protocols
basically just takes its **routing table**, which is a list of every network known to it and how far away these networks are in terms of **hops**. Then the router sends this list to every neighboring router, which is basically every router directly connected to it
- Older standard
- a list in computer science is known as a “vector” , hence the name “distance vector protocols”
- Routers using distance vector protocols, don’t have a large amount of info abt the total state of an autonomous system , just it’s neighboring routers
  
  
### **A look at distance vector protocols**
png
In the graph above, Router A is current using a route through Router C to get to Network X. It’s a total of 4 hops to get from A-C-X
By using the **distance vector protocols,** Router A can get it’s routing table updated by router B, which gets to Network X in 2 hops. Using Router B, Router A would get to Network X in 3 hops total
- This can be improved even more by going through the router in the middle
**Limit** The limit of distance vector protocols is that they share info w/o much context
ex: This router is 4 hops away
- Helpful for finding a quicker route but there isn’t much context added so there may be additional information needed
  
## Link State protocols
### **WHY**
To overcome the limit of distance vector protocols only being able to share certain information, **Link State protocols** were created.
### **WHAT IS IT?**
Link state protocols are protocols to share more information about the connected networks than distance vector protocols. They add context (the state of the link) so that the data can be interpreted for better use.
Ex:  
Instead of saying “ this network is 4 hops away” - distance vector protocol  
You’d say “This network is 4 hops away and it’s connected to a core router directly” - link state protocols
  
### **Ex of “State”**
- The bandwidth based cost of connecting to the network
- If the link is up or down
- Neighboring IDs
    - can tell if connected to core router
- connection type
    - router to router
    - router to network
### **Effect**
Link state protocols
- Require more memory
- Require more processing power
- Largely made distance vector protocols outdated