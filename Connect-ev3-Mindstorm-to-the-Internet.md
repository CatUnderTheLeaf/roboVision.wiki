# via USB

1. On your host computer, with the EV3 connected via USB, open up the network application indicator. You should already see an entry for LEGO Group EV3+ev3dev. Click Edit Connections… to open nm-connection-manager. If you are using a different desktop environment that does not have this menu, you can run nm-connection-editor from a terminal instead.

2. In the Network Connections dialog, click the Add… button.

3. Make sure Ethernet is selected  and then click Create… .

4. Enter a Connection Name and select the Device MAC Address of your EV3 from the list. The name can be anything you like. The MAC address will always start with 12:16:53, so choose that one.

5. Be sure to delete the network interface name (e.g. bnep0 or enp0s20f0u4c2) in Device, leaving only the MAC address. Otherwise, the connection may not work if you plug the EV3 into a different USB port later.

> If the MAC address starts with 32:16:53 instead of 12:16:53, this means it is using the wrong USB configuration (technically speaking it is trying to use RNDIS instead of CDC, which kind of works but is not as good). Unplug your USB cable and plug it back in.

6. Then click on the IPv4 Settings tab and change the Method to Shared to other computers. Click Save when you are done.

7. There may be a message that the network is connected. Don’t believe it. We still have to tell the EV3 to connect. You can close the Network Connections dialog. We are done with it.

8. Now, we need to assign an IP address to our EV3. In brickman, go to Wireless and Networks and select All Network Connections, then select the Wired connection with the USB icon.

9. Then select Connect.

10. The Status should change to Connecting and then Online or Connected to indicate that you are in fact connected to the Internet. You can also check the Connect automatically box so that this connection will come up automatically in the future.

--------
# via Bluetooth

1. The default Bluetooth and network settings in Ubuntu do not have support for this, so first you need to install `blueman` on your host computer.
```
sudo apt-get install blueman
```
2. Run the Blueman Bluetooth Manager.

3. On the View menu, select Local Services….

4. Go to Network. Check Network Access Point (NAP) and dnsmasq. Change the IP address to 10.42.0.1 (this matches the old default from Ubuntu 14.04). For PAN support choose NetworkManager. DUN-support does not matter, we are not using it. Then click Apply and Close.

5. On the EV3, first verify that Bluetooth is powered on. In brickman, open the Wireless and Networks menu and select Bluetooth. Make sure the Powered checkbox is checked. The Bluetooth icon next to the battery in the status bar also indicates that Bluetooth is powered on.

6. Back on your host computer, Click Search to search for your EV3. Once it appears, click the pair icon to pair it. You will be asked to confirm on both the EV3 and the host computer. Finally, after you have paired, click the trust icon to allow the EV3 to automatically connect.

7.  If your EV3 is already paired, you will need to remove it and pair it again so that it will see the new network service.

8. You should now have a Network Connection button. Select it to open the network connection settings. (You can also find the connection in Wireless and Networks > All Network Connections.)

9.  The Connect button pictured above is used to connect other Bluetooth services. It will not connect the network connection. We need to use Connect on the Network Connection screen below instead.

10. Select Connect here. You can also check the box for Connect automatically. This way you don’t have to connect manually after you reboot.

11. State should change to Online or Connected to indicate that the EV3 has an Internet connection.

# SSH errors if both methods are used

if both methods are used there will be ssh errors, while blueman from bluetooth configuration makes the pan1 bridge interface which collides with the ev3dev interface, so dnsmasq is not coming up. Removing the pan1 interface (which reappears on reboot) or assigning a different ip address to the ev3dev interface, everything works smoothly!

![Image](https://github.com/user-attachments/assets/0aacd8e3-6852-41a1-a7cd-c6e20929b4d2)