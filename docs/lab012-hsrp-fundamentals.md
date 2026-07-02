# Lab 012 - HSRP Fundamentals

**Difficulty:** ⭐⭐⭐ Advanced  
**Category:** High Availability

## Objective
Configure HSRP to provide gateway redundancy using Active and Standby routers.

## Key Commands

```bash
standby 1 ip 192.168.10.1
standby 1 priority 110
standby 1 preempt
show standby
```

## Verification

- Active and Standby routers verified.
- Virtual IP operated correctly.
- Automatic failover tested successfully.

## Key Concepts

- HSRP
- Virtual IP
- Priority
- Preemption
- Gateway Redundancy

## Conclusion

Successfully configured HSRP to provide high availability and seamless gateway failover.

> **Note:** Cisco Packet Tracer does not support the `track` command required for HSRP Interface Tracking on the available Cisco IOS image. This feature will be implemented later using GNS3.