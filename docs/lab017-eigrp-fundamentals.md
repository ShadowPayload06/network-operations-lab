# Lab 017 - EIGRP Fundamentals

**Difficulty:** ⭐⭐⭐⭐ Intermediate  
**Category:** Dynamic Routing

## Objective

Configure Enhanced Interior Gateway Routing Protocol (EIGRP) to enable dynamic route exchange between multiple routers and verify end-to-end network connectivity.

## Key Commands

```bash
router eigrp 100
network 192.168.10.0 0.0.0.255
network 10.0.12.0 0.0.0.3
no auto-summary
show ip eigrp neighbors
show ip route
```

## Verification

- Successfully established EIGRP neighbor relationships.
- Verified dynamically learned routes using the routing table.
- Confirmed end-to-end connectivity between both LANs using ping.

## Key Concepts

- EIGRP
- Autonomous System (AS)
- Neighbor Discovery
- DUAL Algorithm
- Dynamic Routing

## Conclusion

Successfully configured EIGRP to dynamically exchange routing information between routers. Verified neighbor relationships, learned routes, and end-to-end communication across the network.