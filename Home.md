# BLD Project Servi Service

BLD service is a public and secure prevention service.

# Encrypt DNS traffic with DoH

With DoH, DNS queries and responses are encrypted and sent via the HTTP or HTTP/2 protocols. DoH ensures that attackers can't forge or alter DNS traffic. DoH uses port 443, which is the standard HTTPS traffic port, to wrap the DNS query in an HTTPS request. DNS queries and responses are camouflaged within other HTTPS traffic, since it all comes and goes from the same port.

## Configure Browsers on PC

### BLD on Google Chrome 

1. Click on the three-dot menu in your browser window (Settings Menu)
2. Select Settings
3. Scroll down to **Privacy and security** > **Security**
4. Scroll down and enable the **Use secure DNS** switch
5. Select from dropdown menu **Customised**
6. Set address `https://bld.sys-adm.in:8443/dns-query`

### BLD on Mozilla Firefox

1. Click the menu button
2. Select Settings
3. In the **General** menu, scroll down to access **Network Settings**
4. Click on the **Settings** button.
5. Click **Enable DNS over HTTPS** and select **Custom** in dropdown menu
6. Set address `https://bld.sys-adm.in:8443/dns-query`
