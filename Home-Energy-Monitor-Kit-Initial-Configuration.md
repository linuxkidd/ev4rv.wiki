<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">&lt;&lt; Previous: HEM: Physical Install</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">OpenEVSE: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>
In order for the software on the Raspberry Pi to have access to the current readings for your coach, you must configure the current monitor to connect to your existing WiFi and provide it with the Raspberry Pi's IP address and MQTT topic.  If that sounds like Greek, no worries, we'll give you step by step instructions.  If you're using the <a href="#circuitsetup">CircuitSetup device</a>, keep reading.  If you're using the <a href="#shellyem">ShellyEM</a>, click <a href="#shellyem">here</a> to jump to that section of the document.

<a name="circuitsetup"></a>
<h2>CircuitSetup Initial Configuration</h2>
On first boot, CircuitSetup device should broadcast a WiFI network called <code>emonESP_XXXXXX</code>. Connect to this WiFi network and the system should forward you to the log-in page. If this does not happen navigate to <code>http://192.168.4.1</code>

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

<a name="shellyem"></a>
<h2>ShellyEM Initial Configuration</h2>
On first boot, the ShellyEM will broadcast a WiFi network called <code>shellyem-XXXXXX</code>.  Connect to this WiFi network and the system should forward you to the log-in page.  If this does not happen, navigate to <code>http://192.168.33.1</code>

<i>Note1: If connecting from an mobile device, you may be asked if you want to stay connected since the network does not have internet access.  Ensure you opt to stay connected, otherwise the rest of the config will not be possible.</i>

<i>Note2: Shelly does have a mobile app to help get things connected.  However, part of the setup requires disabling the Shelly Cloud integration, so using the app and creating an account is not needed.</i>

<h3>WiFi Connection</h3>
<ol>
<li>Click the <code>Internet & Security</code> button at the lower part of the screen.</li>
<li>Expand the <code>WIFI MODE - CLIENT</code> section</li>
<li>Check the <code>Connect the Shelly device to an existing WiFi Network</code> check-box.</li>
<li>Type your <strong>existing</strong> network's WiFi Name into the <code>WiFi Name</code> field</li>
<li>Click the eye icon to the right end of the <code>WiFi Password</code> field (the one with the lock symbol on the left).  This will allow you to see the password as you type it in.</li>
<li>Type your <strong>existing</strong> network's WiFi Password into the <code>WiFi Password</code> field (the one with the lock symbol)</li>
<li>Click the <code>SAVE</code> button -- You'll now be disconnected as the ShellyEM connects to your existing WiFi network.<br />
<img width="585px" src="/linuxkidd/ev4rv/raw/master/images/ShellyEM/03-ShellyEM_WiFi.png"/></li>
</ol>

After a minute or so, look for the ShellyEM on your network.
<ul>
 	<li>The easiest method is to log into your WiFi router or Hotspot and look at the 'Clients' list.</li>
 	<li>For <a href="https://angryip.org/download/#linux">Linux</a>, <a href="https://angryip.org/download/#mac">Mac OS</a>, or <a href="https://angryip.org/download/#windows">Windows</a>, you may also use <a href="https://angryip.org/download/">AngryIP Scanner</a> software for free. Before you scan:
 	<ul><li>From the menu, click <code>Tools</code> -> <code>Fetchers</code>
 	    <li>Select <code>MAC Vendor</code> under <code>Available fetchers</code>
 	    <li>Then click the left arrow button between the two sections to move it under the <code>Selected fetchers</code>
 	    <li>Then click <code>OK</code> and begin the scan by clicking the green <code>Start</code> button.
 	    <li>After the scan completes, look for <code>Espressif</code> in the <code>MAC Vendor</code> column.</li>
    </ul></li>
</ul>

<h3>Set the Current Transformer Type</h3>
<ol>
<li>Click the <code>Settings</code> button at the lower portion of the screen.</li>
<li>Expand the <code>CURRENT TRANSFORMER TYPE</code> section</li>
<li>Ensure <code>50 A</code> is selected for both Channel 1 and 2.<br />
<img width="585px" src="/linuxkidd/ev4rv/raw/master/images/ShellyEM/05-ShellyEM_CurrentTransformerType.png"/></li>
</ol>

<h3>Firmware Update</h3>
<ol>
<li>Click the <code>Settings</code> button at the lower portion of the screen.</li>
<li>Expand the <code>FIRMWARE UPDATE</code> section</li>
<li>If you see a notice stating a new firmware is available, click the <code>UPDATE FIRMWARE</code> button<br />
<img width="585px" src="/linuxkidd/ev4rv/raw/master/images/ShellyEM/06-ShellyEM_Firmware.png"/></li>
<li>Confirm the update by clicking the <code>Yes</code> button at the top of the screen.<br />
<img width="585px" src="/linuxkidd/ev4rv/raw/master/images/ShellyEM/07-ShellyEM_FirmwareConfirm.png"/></li>
<li>After a few minutes, reconnect to your ShellyEM in the browser to continue setup below.</li>
</ol>
<h3>MQTT</h3>
<ol>
<li>Click the <code>Internet & Security</code> button at the lower portion of the screen.</li>
<li>Expand the <code>ADVANCED - DEVELOPER SETTINGS</code> section.</li>
<li>Check the <code>Enable action execution via MQTT</code> check-box.</li>
<li>In the <code>Server:</code> field, enter the IP address of the Raspberry Pi, followed by <code>:1883</code> (no spaces)</li>
<li>Click the <code>SAVE</code> button<br />
<img width="585px" src="/linuxkidd/ev4rv/raw/master/images/ShellyEM/09-ShellyEM_InternetAdvancedMQTT.png"/></li>
</ol>

<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Physical-Installation">&lt;&lt; Previous: HEM: Physical Install</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">OpenEVSE: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>