<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Parts-List">&lt;&lt; Previous: Parts List</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">Physical Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>

<h3>Data usage warning</h3>
The installation of EV4RV requires several downloads, including flashing software, the base OS, all OS updates, underlying software and finally, the small amount of code that is specific to EV4RV.  All in, somewhere in the neighborhood of 500mb or more may be possible.  Be cautious of the download limits on your hotspot or other internet access method.<br />
<br />
Further, some of the steps may take quite a while to complete as the download could take a considerable amount of time on slower internet links.  Please be patient.

<h4>David's Software Installation Walk through</h4>
<a href='https://www.youtube.com/watch?v=3flAuTf0OTA'><img src='https://img.youtube.com/vi/3flAuTf0OTA/0.jpg' alt='Davids Software Installation Walk through video thumbnail'></a>
<br />

<h3>Software Installation Procedure</h3>
<ol>
 	<li>Insert the microSD card into your computer
<ul>
 	<li>You may need either a USB adapter, or a microSD to SD adapter depending on if your computer has a built in SD card reader.</li>
 	<li>If Windows asks to format the card, just ignore it and close the dialog.</li>
</ul>
</li>
 	<li>Download the following:
<ul>
 	<li>Etcher from <a href="https://www.balena.io/etcher/">Balena</a></li>
 	<li>Raspbian Lite from <a href="https://www.raspberrypi.org/downloads/raspbian/">Raspbian Download</a><br /><i>Note:</i> Currently, the Raspbian version is 'Buster', thus the download is titiled 'Raspbian Buster Lite', but this will change over time.
<ul>
 	<li>Use the 'Download ZIP' link</li>
</ul>
</li>
 	<li>If using Windows, also download <a href="https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe">Putty.exe</a></li>
</ul>
</li>
 	<li>Install and Launch Etcher by running the downloaded etcher file</li>
 	<li>In Etcher, select the raspbian-lite zip file to flash</li>
 	<li>Ensure your microSD card is selected</li>
 	<li>Click 'Flash!' in Etcher
<ul>
 	<li>Monitor and wait for the flash to complete.</li>
</ul>
</li>
 	<li>Remove the microSD card, then re-insert it</li>
 	<li>If using Windows, it may prompt you to format part of the SD card, ignore it and close the format dialog.</li>
 	<li>Create two files on the 'boot' partition of the SD card:
<ol style="list-style-type: lower-alpha;">
 	<li>First, create an empty file named 'ssh'.  This enables us to connect into the Raspberry Pi over the network instead of using a monitor and keyboard.<br />
<strong>Note:</strong> On Windows, the easiest way to accomplish this is to open 'notepad', then click 'File' -&gt; 'Save as', browse to the 'boot' partition and in the 'Filename' area, type "ssh" (including the double quotes), otherwise, the file will end up having a .txt extension if you do not use the double-quotes.</li>
 	<li>Second, create a file named <code>wpa_supplicant.conf</code> on the 'boot' partition of the SD card.
<ul>
 	<li>Place the following contents into the wpa_supplicant.conf file:
<pre>ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
network={
  ssid="Name of your WiFi"
  psk="Password for your WiFi"
}</pre>
</li>
 	<li>Ensure you provide the correct WiFi network name and password in the 'ssid' and 'psk' fields respectively.</li>
 	<li>The WiFi network name and password must match exactly, otherwise the Raspberry Pi will not join the network.</li>
 	<li>Once the file is saved, close the editor</li>
</ul>
</li>
</ol>
</li>
 	<li>Safely remove the microSD card from your computer</li>
 	<li>Insert the microSD card into the Raspberry Pi</li>
 	<li>Power up the Raspberry Pi</li>
 	<li>After a couple of minutes, look for the Raspberry Pi on your network and <strong>write down the IP address</strong>
<ul>
 	<li>The easiest method is to log into your WiFi router or Hotspot and look at the 'Clients' list.</li>
 	<li>For <a href="https://angryip.org/download/#linux">Linux</a>, <a href="https://angryip.org/download/#mac">Mac OS</a>, or <a href="https://angryip.org/download/#windows">Windows</a>, you may also use <a href="https://angryip.org/download/">AngryIP Scanner</a> software for free. Before you scan:
 	<ul><li>From the menu, click <code>Tools</code> -> <code>Fetchers</code>
 	    <li>Select <code>MAC Vendor</code> under <code>Available fetchers</code>
 	    <li>Then click the left arrow button between the two sections to move it under the <code>Selected fetchers</code>
 	    <li>Then click <code>OK</code> and begin the scan by clicking the green <code>Start</code> button.
 	    <li>After the scan completes, look for <code>Raspberry Pi Foundation</code> in the <code>MAC Vendor</code> column.</li>
        </ul></li>
</ul>
</li>
 	<li>SSH to the Raspberry Pi
<ul>
 	<li>On Windows, launch 'Putty', and enter the IP address from step 13, and click 'Connect'<br />
<strong>NOTE:</strong> You will be presented with a warning dialog similar to:
<pre><code>The server's host key is not cached in the registry. You
have no guarantee that the server is the computer you
think it is.
The server's ssh-ed25519 key fingerprint is:
ssh-ed25519 256 15:8a:1c:23:9f:7a:91:49:ea:55:3a:70:a7:01:4e:1f
If you trust this host, hit Yes to add the key to
PuTTY's cache and carry on connecting.
If you want to carry on connecting just once, without
adding the key to the cache, hit No.
If you do not trust this host, hit Cancel to abandon the
connection.
</code></pre>
Click 'Yes' to continue.</li>
 	<li>On Linux or Mac, launch 'Terminal', then type: <code>ssh pi@IP</code> and press 'Enter'
<ul>
 	<li>Where 'IP' is the ip from step 13 or the hostname <code>raspberrypi.local</code>.<br />
<strong>Example:</strong> <code>ssh pi@192.168.1.5</code></li>
</ul>
<strong>NOTE:</strong> You will be presented with a warning similar to:
<pre><code>The authenticity of host '192.168.1.5' can't be established.
ECDSA key fingerprint is SHA256:JUY+7Gasdf4aIoiLK8asdfasd4535ga.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
</code></pre>
Type: <code>yes</code> and press 'Enter'
</li>
 	<li>Use the Username: pi</li>
 	<li>Use the Password: raspberry</li>
</ul>
</li>
        <li>You should now be at a command prompt, like:<br />
<pre><code>Linux raspberrypi 4.19.75+ #1270 Tue Sep 24 18:38:54 BST 2019 armv6l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

SSH is enabled and the default password for the 'pi' user has not been changed.
This is a security risk - please login as the 'pi' user and type 'passwd' to set a new password.

pi@raspberrypi:~ $</code></pre>
        <li>If you used <code>raspberrypi.local</code> to connect to the Pi, now is the time to find the actual assigned IP address and <strong>write it down</strong>.  To do so, type:<br />
<code>ip a s wlan0</code><br />
Press 'Enter' and look for the <code>inet</code> line to identify the address<br />
<strong>Example:</strong>
<pre><code>pi@raspberrypi:~ $ ip a s wlan0
2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether b8:27:eb:ff:ff:ff brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.5/24 brd 192.168.1.255 scope global dynamic noprefixroute wlan0
       valid_lft 1414sec preferred_lft 1234sec
    inet6 fe80::5652:5c8d:743b:c292/64 scope link 
       valid_lft forever preferred_lft forever</code></pre>
</code></pre>
The IP is <code>192.168.1.5</code></li>
 	<li>Update the Raspbian OS using the following commands:<br />
<code>sudo apt update &amp;&amp; sudo apt -y upgrade</code></li>
 	<li>Install EV4RV by copying/pasting each line below and pressing 'Enter' after each line:<br />
<pre><code>wget https://github.com/linuxkidd/ev4rv/raw/master/Install_EV4RV_base.sh
chmod 755 Install_EV4RV_base.sh
./Install_EV4RV_base.sh</code></pre>
<i>Note:</i> This step will take a while and may produce warnings from time to time.  Please be patient.</li>
 	<li>Once complete, wait about 3 minutes, then point your web browser to the Pi's IP address determined by step 13 (or 14).<br />
<strong>Example:</strong> http://192.168.1.5</li>
<li>If all went well, after a moment, your browser should display the EV4RV screen, like this!<br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Main_Screen.jpg" alt="EV4RV Screenshot"></li>
</ol>
<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Parts-List">&lt;&lt; Previous: Parts List</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">Physical Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>