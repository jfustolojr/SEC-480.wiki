# This project was completed in partnership with Quentin DeGiorgio (a.k.a co-founder of BabaBooey Ltd.)
# Collect all the passwords in provision.ps1 and any others you want into a short password list.
  1) SCP over the ps1 file
     * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc1.png)
  2) Run ps1 file
     * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc2.png)

# Login to wks1 as a member of the Workstation Admin's group.  Logout
![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc4.png)

# Invoke a reverse meterpreter shell as Administrator on wks1
![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc5.png)

# See if you can dump hashes that include the cached credentials of the workstation admin.  Crack them using your short password list.
1) Hash dumped
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc6.png)
2) Hash cracked
*  ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc7.png)

# See if you can recon users and groups in the domain.  net user and LDAP queries work well.
1) Recon Users
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc8.png)
2) Recon Groups
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc9.png)

# Login to FS01 as a server admin.  Logout
![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc16.png)

# Login to FS01 as a domain admin.  Logout
![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc15.png)

# FS01 is vulnerable to a couple CVSS 9.x and better remote vulnerabilities.
1) Eternal Blue Exploit
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc20.png)
2) Transfer Mimikatz to Windows
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc12.png)
3) Exploit
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc11.png)


# See if you can dump hashes and crack any that have not been cracked before
1) Dump Hash
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc10.png)
2) Crack Hash
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc14.png)

# Do you have enough to login to the DC as domain admin
1) Yes, we just cracked the domain admin password
* ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc17.png)

# Can you dump all the domain controller's hashes?
1) Yes it is possible even from a non-DC system, such as FS01
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc21.png)
  * ![](https://github.com/QuentinD901/SEC-480/blob/main/screenshots/sc22.png)
