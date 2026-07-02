# Lab 004 - Extended ACL

**Difficulty:** ⭐ Beginner  
**Category:** Network Security

## Objective
Restrict ICMP traffic using an Extended Access Control List.

## Key Commands

```bash
access-list 101
ip access-group 101 in
show access-lists
```

## Verification

- ICMP traffic blocked successfully.
- ACL counters increased during testing.
- Other traffic allowed.

## Key Concepts

- Extended ACL
- ICMP Filtering
- ACL Placement

## Conclusion

Successfully controlled network traffic using an Extended ACL.