I always access Raspberry remotely, this is the so called [headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md) Raspberry configuration.
In this page there are all steps that I use to remotely connect to a Raspberry.
In case you're using the Raspberry locally, plugging a keyboard and an HDMI monitor, you can simply skip this page.
***
To use your Raspberry from a remote terminal you need to:
1. _discover the Raspberry IP address_
2. _install a terminal software to remotely connect your laptop to the Raspberry_
3. _install an ftp software to easily transfer files between your laptop and the Raspberry_
***
## 1. Discover the Raspberry IP address_
You need to find the address of your Raspberry, either in local or geographical network. 
If Raspberry is in a geographical network you'll need a DDNS service, and you'll get the IP from your DDNS service provider. 
If the Raspberry is within your local network, meaning that you and the Raspberry are both connected (wired or wireless) to the same router, you can obtain the IP accessing your router status:
* From your browser connect to router, usually http://192.168.0.1
Example: landing page of the Cisco EPC3925 
![image: EPC3925 home page](https://tunenet.dk/images/billeder/internet/epc3925/08_before-login-3925.png)
* click on _Lan Setup_ and click on _Connected Devices Summary_
<br>![image: connected devices](https://tunenet.dk/images/billeder/internet/epc3925/17_3925-connected-devices-summary.PNG)
* take note of the IP of your raspberry from the list of connected IPs
![image list of connected devices](https://tunenet.dk/images/billeder/internet/epc3925/18_3925-connected-devices-summary-c.PNG)

## 2. Install a remote terminal software to connect your laptop to the Raspberry
I use the lightweight _putty_, that you can download [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
Now insert the IP Address of your Raspberry in the field "Host name or IP Address", verify that port is 22(SSH) and change the character size to make it readable, from Window/Appearance. <br>
![image putty ](https://www.putty.org/Putty.png)

## 3. install an ftp software to easily transfer files between your laptop and the Raspberry
To transfer files to and from the Raspbery as easy as a drag and drop, I use win scp that you can download [here](https://winscp.net/eng/download.php).
Insert the IP Address of your Raspberry in the field "Host name", insert the Raspberry user "pi" in the field username, and when asked insert your password. Default pwd is "raspberry", suggest you modify it asap following raspberry documentation [here](https://www.raspberrypi.org/documentation/linux/usage/users.md)

Congratulations !
You now:
- can discover the IP of your Raspberry
- learnt how to remotely connect to your Raspberry 
- have installed a remote terminal and an ftp 

