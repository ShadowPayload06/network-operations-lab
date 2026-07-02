# Lab 009 - OSPF Dynamic Routing

**Difficulty:** ⭐⭐ Intermediate  
**Category:** Dynamic Routing

## Objective
Configure OSPF to dynamically exchange routes between routers and enable communication across multiple networks.

## Key Commands

```bash
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
show ip protocols
show ip route
```

## Verification

- OSPF neighbors formed successfully.
- Routes learned dynamically.
- End-to-end connectivity verified.

## Key Concepts

- OSPF
- Area 0
- Neighbor Adjacency
- Link-State Routing

## Conclusion

Successfully configured OSPF and verified dynamic route exchange between routers.