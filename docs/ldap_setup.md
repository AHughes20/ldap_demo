# Setup-Steps

This document is a guide that covers installation and initial setup of **OpenLDAP**.

### 1. Install, enable, and start OpenLDAP

   - **Optional** Reconfigure package
This will walk you thru the install steps and you can specify base dn here
```
sudo dpkg-reconfigure slapd
```

### 2. Create base DN entry
This base DN defines the root of the directory tree. DN = Distinguished Name. dc = domain component
You can create a new base dn, use the default which is dc=nodomain, or reconfigure the package with dpkg

   - Create base.ldif

### 3. Create OU
This organizational unit holds the users, groups, perms, etc of the Base DN
 
### 4. Create Users

### 5. Verify Directory
   - ```
     ldapsearch -x -b 'dc=example,dc=com'
```
