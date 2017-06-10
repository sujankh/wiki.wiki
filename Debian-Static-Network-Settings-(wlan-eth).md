`iface eth0 inet static`
      `address 192.168.0.25        #<--- Static IP`
      `netmask 255.255.255.0`
      `network 192.168.0.0`
      `broadcast 192.168.0.255`
      `gateway 192.168.0.1`

`allow-hotplug wlan0`
`iface wlan0 inet static`
    `wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf`
      `address 192.168.0.26    #<--- The static IP you want to use`
      `netmask 255.255.255.0`
      `network 192.168.0.0`
      `broadcast 192.168.0.255`
      `wpa-ssid "<Wireless SSID Name>"`
      `wpa-psk "<Password in Plain Text"`
