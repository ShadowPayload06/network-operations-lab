# Lab 013 - HSRP Interface Tracking

**Difficulty:** ⭐⭐⭐ Intermediate  
**Category:** High Availability

## Objective

Understand how HSRP Interface Tracking improves gateway redundancy by monitoring the uplink interface and automatically reducing the Active router's priority during a link failure.

## Key Commands

```bash
show standby
track 1 interface g0/1 line-protocol
standby 1 track 1 decrement 20
show track
```

## Verification

- Successfully configured and verified HSRP Active/Standby operation.
- Attempted to configure HSRP Interface Tracking.
- Verified that Cisco Packet Tracer does not support the required `track` command.
- Full implementation will be completed later using GNS3 with a compatible Cisco IOS image.

## Key Concepts

- HSRP
- Interface Tracking
- Priority Decrement
- High Availability

## Conclusion

Studied the concept of HSRP Interface Tracking and understood how it improves gateway redundancy by transferring the Active role when a tracked uplink fails. Due to Packet Tracer limitations, the practical implementation will be performed later in GNS3.