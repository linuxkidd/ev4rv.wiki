<h3>Installation Procedure (from image - the easy way)</h3>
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
 	<li>Installation image from --link coming soon--</li>
</ul>
</li>
 	<li>Install and Launch Etcher by running the downloaded etcher file</li>
 	<li>In Etcher, select the ev4rv zip file to flash</li>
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
 	<li>First, create a file named 'ssh'.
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
 	<li>For Mac OS, you can initially use the name <code>raspberrypi.local</code> instead of the IP. Once connected, you can confirm the IP address by typing <code>ip a s wlan0</code> and looking for the <code>inet</code> line to identify the address
( example: <code>inet 192.168.1.5/24...</code> The IP is 192.168.1.5 )</li>
</ul>
</li>
 	<li>In your web browser, enter the IP address found from the previous step in the address bar.<br />
<strong>Example:</strong> http://192.168.1.5</li>
</ol>