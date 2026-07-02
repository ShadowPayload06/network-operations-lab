# Lab 005 - NAT/PAT (Network Address Translation)

**Difficulty:** ⭐⭐ Intermediate  
**Category:** Network Services

## Objective
Configure PAT to allow multiple private hosts to access an external network using a single public IP address.

## Key Commands

```bash
ip nat inside
ip nat outside
ip nat inside source list 1 interface g0/1 overload
show ip nat translations
show ip nat statistics
```

## Verification

- NAT translations created successfully.
- Multiple hosts shared one public IP.
- External connectivity verified.

## Key Concepts

- NAT
- PAT (Overload)
- Inside/Outside Interface
- Address Translation

## Conclusion

Successfully configured PAT and verified Internet access using a single public IPv4 address.