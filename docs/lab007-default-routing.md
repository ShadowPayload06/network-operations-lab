# Lab 007 - Default Routing

**Difficulty:** ⭐⭐ Intermediate  
**Category:** Routing

## Objective
Configure a default route to forward unknown traffic through an ISP router.

## Key Commands

```bash
ip route 0.0.0.0 0.0.0.0 100.100.100.2
show ip route
ping 200.200.200.2
```

## Verification

- Gateway of Last Resort configured.
- Unknown traffic forwarded correctly.
- Remote server reachable.

## Key Concepts

- Default Route
- Gateway of Last Resort
- Next-Hop Routing

## Conclusion

Successfully configured a default route for communication with external networks.