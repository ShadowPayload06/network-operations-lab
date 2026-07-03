# Lab 014 - IP SLA

**Difficulty:** ⭐⭐⭐⭐ Intermediate  
**Category:** Enterprise High Availability

## Objective

Understand how IP SLA monitors remote network reachability and enables intelligent failover decisions in enterprise networks.

## Key Commands

```bash
ip sla 1
icmp-echo 8.8.8.8
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
show ip sla statistics
```

## Verification

- Studied the IP SLA configuration workflow.
- Understood how IP SLA monitors remote destinations using ICMP Echo.
- Verified that Cisco Packet Tracer does not support IP SLA.
- Practical implementation will be completed later using GNS3.

## Key Concepts

- IP SLA
- ICMP Echo
- Reachability Monitoring
- High Availability

## Conclusion

Studied the concept of IP SLA and its role in enterprise networks for intelligent failover by monitoring remote reachability instead of only interface status. Practical implementation will be demonstrated later using GNS3.