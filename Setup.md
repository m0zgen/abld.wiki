# How to setup OpenBLD.net DNS

## Intro

You can the easiest setup OpenBLD.net DNS on different platforms, browsers and devices - Google Chrome, Mozilla Firefox, Microsoft Edge, Brave, ...another modern browsers.

## Quick Links / Steps

* ADA (Browsers): `https://ada.openbld.net/dns-query`
* ADA (Android): `ada.openbld.net`
* RIC (Browsers): `https://ric.openbld.net/dns-query`
* RIC (Android): `ric.openbld.net`
* RIC (iOS): see below OpenBLD.net DNS in iOS / MacOS

## Supported Platforms

* Browsers
  * Google Chrome, Mozilla Firefox, Microsoft Edge, Brave, ...another modern browsers
* Mobile devices
* Android, iOS
* OS/Distros
  * Linux, macOS, Windows
* Different routers
* Any device that can be configured for DNS 😎

## Configuring

**OpenBLD on Google Chrome**

1. Click on the three-dot menu in your browser window (Settings Menu)
2. Select Settings
3. Scroll down to Privacy and security > Security
4. Scroll down and enable the Use secure DNS switch
5. Select from dropdown menu Customised in Use secure DNS section
6. Set address `https://ada.openbld.net/dns-query`

**OpenBLD on Mozilla Firefox**

1. Click the menu button
2. Select Settings
3. In the General menu, scroll down to access Network Settings
4. Click on the Settings button.
5. Click Enable DNS over HTTPS and select Custom in dropdown menu
6. Set address `https://ada.openbld.net/dns-query`

**OpenBLD on Brave**

1. Click the menu button in your browser window
2. Navigate to Settings
3. On the left side of the menu, scroll down and click Additional settings
4. Navigate to Privacy and security > Security
5. Select from dropdown menu Customised in Use secure DNS section
6. Set address `https://ada.openbld.net/dns-query`

**OpenBLD on Edge**

1. Go to `edge://settings/privacy`
2. Scroll down to the Security section
3. Make sure the Use secure DNS option is enabled
4. Select Choose a service provider > `https://ada.openbld.net/dns-query`

## Mobile devices

**BLD on Android**

1. Open Settings. In the Search settings enter DNS. In search result find **Private DNS**
2. Open **Private DNS** settings and select **Private DNS provider hostname **
3. Add `ada.openbld.net` and save

![Install OpenBLD DNS to Android](https://lab.sys-adm.in/images/wiki/how-to-install-openbld-in-android-en.jpeg)

After setting, try to open any site in the browser. If any site opened and opened without ads, then everything is set up correctly.

**OpenBLD on iOS / MacOS**

1. Download ADA iOS/macOS profile from [lab.sys-adm.in](https://lab.sys-adm.in/confs/ios/OpenBLD-Adaptive-Profile.mobileconfig)
2. Find downloaded profile in Files > Tap to downloaded file (you will see message: Profile Downloaded Profiles the profile is Settings.app if you want to install it)
3. Open Settings > search Profile > Tap to VPN & Device Management
4. Install profile


![Install OpenBLD DNS to Apple iOS](https://lab.sys-adm.in/images/wiki/how-to-install-openbld-in-io-apple-macos.jpeg)

**OS / Distros**

1. Open Start menu, select gear icon
2. On the Settings windows click to Network & Internet
3. Click to Ethernet > Network
4. Click to edit IP settings
5. Change DNS settings:
    * Preferred DNS `46.151.29.15`
    * Alternate DNS `88.210.11.120`

**macOS**

1. Open System Preferences
2. Open Network
3. Select you network > Advanced
4. Open DNS tab
5. Add servers:
    * DNS `46.151.29.15`
    * DNS `88.210.11.120`

**Linux**

1. Open Network settings
2. Select your interface in the Network Manager window
3. In the network interface window add DNS servers: `46.151.29.15` `88.210.11.120`


## Routers

You can use OpenBLD as DNS server for DHCP clients or preferred DNS server in the router DNS settings.
You can receive IP addresses list from `nslookup`.

If your router support DoH/DoT, you can use OpenBLD addresses from list:
```bash
https://ada.openbld.net/dns-query
```

::c-head1
# Additional Instructions
::
::c-list
* How to [setup](https://help.keenetic.com/hc/ru/articles/360007687159-%D0%9F%D1%80%D0%BE%D0%BA%D1%81%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%8B-DNS-over-TLS-%D0%B8-DNS-over-HTTPS-%D0%B4%D0%BB%D1%8F-%D1%88%D0%B8%D1%84%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-DNS-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2) Keenetic
* How [setup](https://jcutrer.com/howto/networking/mikrotik/mikrotik-dns-over-https) on Mikrotik
    * In this article on step 2 specified broken link, possible fix:
    * `/tool fetch url=https://curl.se/ca/cacert.pem`
    * `/certificate import file-name=cacert.pem passphrase="your password"`
* How to [Enable DNS over HTTPS](https://www.howtogeek.com/765940/how-to-enable-dns-over-https-on-windows-11/) on Windows 11

## Important

Very rarely, but sometimes the IP addresses obtained from `nslookup` can change.
If any address is planned to be changed or removed from the balance, this will be definitely reported in
official Telegram channel of the author of the project [Sys-Admin & InfoSec Channel](https://t.me/sysadm_in_channel)
