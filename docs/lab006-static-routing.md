# Lab 006 - Static Routing

**Difficulty:** ⭐⭐ Intermediate  
**Category:** Routing

## Objective
Configure static routes to enable communication between two different networks.

## Key Commands

```bash
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 192.168.10.0 255.255.255.0 10.0.0.1
show ip route
ping 192.168.20.2
```

## Verification

- Static routes appeared in the routing table.
- End-to-end connectivity verified.
- Ping test successful.

## Key Concepts

- Static Routing
- Next-Hop
- Routing Table
- End-to-End Connectivity

## Conclusion

Successfully enabled communication between remote networks using static routing.