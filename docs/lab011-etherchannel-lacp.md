# Lab 011 - EtherChannel (LACP)

**Difficulty:** ⭐⭐ Intermediate  
**Category:** Switching

## Objective
Configure an EtherChannel using LACP to combine multiple physical links into one logical connection.

## Key Commands

```bash
interface range fa0/1-2
channel-group 1 mode active
show etherchannel summary
```

## Verification

- Port-Channel1 created successfully.
- Both interfaces joined the EtherChannel.
- LACP negotiation verified.

## Key Concepts

- EtherChannel
- LACP
- Port-Channel
- Link Redundancy

## Conclusion

Successfully configured EtherChannel using LACP to improve bandwidth and redundancy.