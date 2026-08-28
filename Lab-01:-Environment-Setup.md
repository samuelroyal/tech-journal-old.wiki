# Lab description

Configure a pfSense firewall to properly allow DNS resolving, ICMP, and HTTP/HTTPS traffic from a client connected to the LAN.

# Important information

- pfSense version: 2.7.2-RELEASE (based on FreeBSD 14.0-CURRENT)
- Windows version: Windows Server 2022 Build 20348.fe_release.210507-1500 (based on Windows 10 21H2)

- https://docs.netgate.com/pfsense/en/latest/troubleshooting/connectivity.html
- https://docs.netgate.com/pfsense/en/latest/troubleshooting/dns.html

# Issues encountered

- Initial issue: DNS resolver was not working properly
- Thought process: I googled what ports were allowed by pfSense firewalls by default and it said that no ports are allowed by default. Using this information I created rules for the firewall to allow traffic through on ports 53 and 853 (DNS over TLS)
- Troubleshooting/identifying issue: I used the windows event viewer and enabled DNS Client Event logging to see what was going wrong. Upon inspection it looks like DNS traffic couldn't be resolved through 10.0.5.2:53
<img width="1283" height="923" alt="Screenshot_20260827_100833" src="https://github.com/user-attachments/assets/8ecffc80-6295-4a66-b1d6-5c90329d0167" />
- Solution: Create a firewall rule to allow traffic on ports 853 and 53 (pfSense web panel -> Firewalls -> Rules -> LAN -> Add)

# Conclusion

This was an enjoyable lab and I am excited to see how we use this environment to further expand our networks.

