<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Parts-List">&lt;&lt; Previous: Parts List</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">Physical Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>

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
 	<li>After a couple of minutes, look for the Raspberry Pi on your network
<ul>
 	<li>The easiest method is to log into your WiFi router or Hotspot and look at the 'Clients' list.</li>
 	<li>For Windows, you may use <a href="https://www.advanced-ip-scanner.com/">Advanced IP Scanner</a> software for free and look for 'Raspberry Pi Foundation' in the 'Manufacturer' field after a scan completes.</li>
 	<li>For Mac OS, you can initially use the name <code>raspberrypi.local</code> instead of the IP.</li>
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
 	<li>On Linux or Mac, launch 'Terminal', then type: <code>ssh IP</code> and press 'Enter'
<ul>
 	<li>Where 'IP' is the ip from step 13 or the hostname <code>raspberrypi.local</code></li>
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
        <li>If you used <code>raspberrypi.local</code> to connect to the Pi, now is the time to find the actual assigned IP address.  To do so, type:<br />
<code>ip a s wlan0</code><br />
Press 'Enter' and look for the <code>inet</code> line to identify the address<br />
( example: <code>inet 192.168.1.5/24...</code> The IP is 192.168.1.5 )</li>
 	<li>Update the Raspbian OS using the following commands:<br />
<code>sudo apt update &amp;&amp; sudo apt -y upgrade</code></li>
 	<li>Install EV4RV by copying/pasting each line below and pressing 'Enter' after each line:<br />
<pre><code>wget https://github.com/linuxkidd/ev4rv/raw/master/Install_EV4RV_base.sh
chmod 755 Install_EV4RV_base.sh
./Install_EV4RV_base.sh</code></pre><br />
<i>Note:</i> This step will take a while and may produce warnings from time to time.  Please be patient.</li>
 	<li>Once complete, wait about 3 minutes, then point your web browser to the Pi's IP address determined by step 13 (or 14).<br />
<strong>Example:</strong> http://192.168.1.5</li>
</ol>
<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Parts-List">&lt;&lt; Previous: Parts List</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">Physical Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>