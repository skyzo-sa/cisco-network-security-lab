## Problem
SSH not working

## Cause
RSA keys not generated

## Fix
crypto key generate rsa modulus 1024

## **Troubleshooting Tips**

1. **ACL Not Working?**

show access-lists ! Check hits
show ip interface ! Verify application
debug ip packet [ACL#] ! Carefully use debug

2. **Port Security Violation?**
    
show port-security
show errdisable recovery
interface [interface]
shutdown
no shutdown

3. **AAA Login Issues?**

debug aaa authentication
show aaa local user lockout


## **Lab Cleanup Commands**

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
    
