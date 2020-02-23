<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Initial-Configuration">&lt;&lt; Previous: HEM: Configuration</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Final-Setup-and-Ongoing-Maintenance">Final Setup :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>
In order for the software on the Raspberry Pi to control the current limit for your EV, you must configure the <a href="https://store.openevse.com/products/advanced-station">OpenEVSE Advanced Charging Station</a> to connect to your existing WiFi and provide it with the Raspberry Pi's IP address and MQTT topic.  If that sounds like Latin, no worries, we'll give you step by step instructions.

<h2>First Setup</h2>
On first boot, OpenEVSE should broadcast a WiFI network called <code>OpenEVSE_XXX</code>. Connect to this WiFi network and the system should forward you to the log-in page. If this does not happen navigate to <code>http://192.168.4.1</code>

<i>Note: If connecting from an mobile device, you may be asked if you want to stay connected since the network does not have internet access.  Ensure you opt to stay connected, otherwise the rest of the config will not be possible.</i>


<h3>Setup WiFi</h3>
<ol>
<li>Log into the OpenEVSE Web interface:<br />
<strong>Default Username:</strong> <code>admin</code><br />
<strong>Password:</strong> <code>openevse</code></li>
<li>Select your WiFi network from list of available networks</li>
<li>Enter WiFi Passkey then click <code>Connect</code><br />
<img src="/linuxkidd/ev4rv/raw/master/images/OpenEVSE/wifi-scan.png" alt="Wifi setup"></li>

<li>OpenEVSE should now connect to local wifi network and return local IP address.</li>
<li>Browse to local IP address by clicking the hyperlink (assuming your computer is on the same WiFi network) On future boots OpenEVSE will automatically connect to this network.</li>
</ol>

<i>Note: on some networks it's possible to browse to the OpenEVSE using hostname [http://openevse](http://openevse) or on windows [http://openevse.local](http://openevse.local)</i>

<strong>If re-connection fails (e.g. network cannot be found) the OpenEVSE will automatically revert back to WiFi AP mode after a short while to allow a new network to be re-configued if required. Re-connection to existing network will be attempted every 5min.</strong>


<h3>Setup MQTT</h3>
<ol>
<li>Click on the <code>Services</code> tab in the OpenEVSE web interface</li>
<li>Check the `Enable MQTT` checkbox</li>
<li>Enter Raspberry Pi IP address in the <code>Host*:</code> field.</li>
<li>In the <code>Base-topic*:</code> field, enter <code>openevse</code><br />
<img src="/linuxkidd/ev4rv/raw/master/images/OpenEVSE/mqtt.png" alt="MQTT Setup"/></li>
<li>Click the <code>Connect</code> or <code>Save</code> button</li>
<li>After a few seconds <code>Connected: No</code> should change to <code>Connected: Yes</code> if connection is successful. Re-connection will be attempted every 10s.</li>
</ol>

<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Initial-Configuration">&lt;&lt; Previous: HEM: Configuration</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Final-Setup-and-Ongoing-Maintenance">Final Setup :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>