<<<<<<< HEAD
# Cisco Network Security Lab

This lab demonstrates implementation of foundational Cisco network security controls in an enterprise environment using Cisco IOS devices.

The project focuses on:
- AAA authentication
- ACL implementation
- Port security
- SSH hardening
- Layer 2 security
- Traffic filtering
- Security troubleshooting

## Skills
- Cisco IOS Security
- AAA Authentication
- SSH Hardening
- ACL Configuration
- Layer 2 Security
- Port Security
- Security Troubleshooting

## Technologies
- Cisco IOS
- EVE-NG
- SSH
- ACLs
- Port Security
- Dynamic ARP Inspection


## Topology
<img width="1373" height="728" alt="image" src="https://github.com/user-attachments/assets/8024bf13-1022-4194-873a-36119c16c796" />


## Verification


### SSH login
<img width="1027" height="818" alt="image" src="https://github.com/user-attachments/assets/4e174a9f-6011-4c64-a852-7e150aa42bd4" />

### ACL denies
### Port-security violations
### **Dynamic ARP Inspection**
```
! Configure DAI on switch
ip arp inspection vlan 10
ip arp inspection validate src-mac dst-mac ip
interface FastEthernet0/1
ip arp inspection trust
```

### Successful traffic filtering

## Security Features
- Local AAA Authentication
- SSH Remote Access
### **Secure VTY Lines**
```
! Configure ACL for VTY lines
access-list 5 permit host 192.168.10.100
line vty 0 4
access-class 5 in
exec-timeout 10 0
```

- Standard ACLs
- Extended ACLs
- Named ACLs
- Port Security
- Dynamic ARP Inspection
- VTY Access Restrictions

## Troubleshooting
The lab includes common issue simulations and remediation procedures for:
- AAA failures
```
debug aaa authentication
show aaa local user lockout
```
- ACL misconfigurations
```
show access-lists ! Check hits
show ip interface ! Verify application
debug ip packet [ACL#] ! Carefully use debug
```
- Port-security violations
```
show port-security
show errdisable recovery
interface [interface]
shutdown
no shutdown
```
- SSH connectivity problemsgi
=======
# cisco-network-security-lab

## **Lab Cleanup Commands**
```
! Remove ACLs
no access-list [number]
no ip access-group [number] [in/out]

! Disable port security
interface [interface]
no switchport port-security

! Reset AAA
no aaa new-model

! Save configuration
copy running-config startup-config
```

## **Learning Outcomes**

✅ **AAA Implementation:** Configured local authentication for console and VTY lines

✅ **ACL Mastery:** Created standard, extended, and named ACLs with proper placement

✅ **Port Security:** Implemented switch port protection with violation actions

✅ **Verification Skills:** Used show/debug commands to validate configurations

✅ **Troubleshooting:** Developed methodology for security feature issues

