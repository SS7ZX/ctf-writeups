# Example Web Challenge

**Challenge:** simple parameter-based auth bypass  
**Approach:** inspect requests with Burp, found parameter 'is_admin' settable  
**Exploit:** set is_admin=1 and access /admin  
