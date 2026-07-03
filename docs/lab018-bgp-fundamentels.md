# Lab 018 - BGP Fundamentals

**Difficulty:** ⭐⭐⭐⭐⭐ Advanced  
**Category:** Exterior Gateway Routing

## Objective

Configure Border Gateway Protocol (BGP) between two Autonomous Systems (AS) to exchange routing information and verify end-to-end connectivity.

## Key Commands

```bash
router bgp 65001
neighbor 10.0.12.2 remote-as 65002
network 192.168.10.0 mask 255.255.255.0
show ip bgp summary
show ip bgp
show ip route
```

## Verification

- Successfully established the BGP neighbor relationship.
- Verified BGP-learned routes in the routing table.
- Confirmed successful end-to-end communication between both LANs using ping.

## Key Concepts

- Border Gateway Protocol (BGP)
- Autonomous System (AS)
- eBGP
- Neighbor Relationship
- Exterior Gateway Routing

## Conclusion

Successfully configured eBGP between two Autonomous Systems and verified route exchange, neighbor establishment, and end-to-end connectivity. This lab demonstrates the fundamentals of Internet-scale routing using BGP.