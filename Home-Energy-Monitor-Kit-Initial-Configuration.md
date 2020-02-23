<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">&lt;&lt; Previous: HEM: Physical Install</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">OpenEVSE: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>
In order for the software on the Raspberry Pi to have access to the current readings for your coach, you must configure the <a href="https://circuitsetup.us/index.php/product/split-single-phase-real-time-whole-house-energy-meter-kit-programmed-esp32-2-cts-abs-box/">CircuitSetup Split Single Phase Real Time Whole House Energy Monitor Kit</a> to connect to your existing WiFi and provide it with the Raspberry Pi's IP address and MQTT topic.  If that sounds like Greek, no worries, we'll give you step by step instructions.

<h2>First Setup</h2>
On first boot, ESP should broadcast a WiFI network called <code>emonESP_XXX</code>. Connect to this WiFi network and the system should forward you to the log-in page. If this does not happen navigate to <code>http://192.168.4.1</code>

<i>Note: If connecting from an mobile device, you may be asked if you want to stay connected since the network does not have internet access.  Ensure you opt to stay connected, otherwise the rest of the config will not be possible.</i>

<h3>Section 1. WiFi Connection</h3>
<ol>
<li>Select your WiFi network from list of available networks</li>
<li>Enter WiFi Passkey then click <code>Connect</code><br />
<img src="/linuxkidd/ev4rv/raw/master/images/EmonESP/wifi-scan.png" alt="Wifi setup"></li>

<li>emonESP should now connect to local wifi network and return local IP address.</li>
<li>Browse to local IP address by clicking the hyperlink (assuming your computer is on the same WiFi network) On future boots EmonESP will automatically connect to this network.</li>
</ol>

<i>Note: on some networks it's possible to browse to the EmonESP using hostname [http://emonesp](http://emonesp) or on windows [http://emonesp.local](http://emonesp.local)</i>

<strong>If re-connection fails (e.g. network cannot be found) the EmonESP will automatically revert back to WiFi AP mode after a short while to allow a new network to be re-configued if required. Re-connection to existing network will be attempted every 5min.</strong>

<img src="/linuxkidd/ev4rv/raw/master/images/EmonESP/wifi.png" alt="Wifi setup"/>


<h3>Section 3. MQTT</h3>
<ol>
<li>Enter Raspberry Pi IP address in the <code>MQTT Server</code> field.</li>
<li>In the <code>MQTT Base-topic*:</code> field, enter <code>powermon</code><br />
<img src="/linuxkidd/ev4rv/raw/master/images/EmonESP/mqtt.png" alt="MQTT Setup"/></li>
<li>Click <code>Connect</code> or <code>Save</code> button</li>
<li>After a few seconds <code>Connected: No</code> should change to <code>Connected: Yes</code> if connection is successful. Re-connection will be attempted every 10s.</li>
</ol>

<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">&lt;&lt; Previous: HEM: Physical Install</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">OpenEVSE: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>