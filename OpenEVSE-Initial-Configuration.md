In order for the software on the Raspberry Pi to control the current limit for your EV, you must configure the <a href="https://store.openevse.com/products/advanced-station">OpenEVSE Advanced Charging Station</a> to connect to your existing WiFi and provide it with the Raspberry Pi's IP address and MQTT topic.  If that sounds like Latin, no worries, we'll give you step by step instructions.

<h2>First Setup</h2>
On first boot, OpenEVSE should broadcast a WiFI network called `OpenEVSE_XXX`. Connect to this WiFi network and the system should forward you to the log-in page. If this does not happen navigate to `http://192.168.4.1`

<i>Note: If connecting from an mobile device, you may be asked if you want to stay connected since the network does not have internet access.  Ensure you opt to stay connected, otherwise the rest of the config will not be possible.</i>


<h3>Setup WiFi</h3>
<ol>
<li>Log into the OpenEVSE Web interface:<br />
<strong>Default Username:</strong> admin<br />
<strong>Password:</strong> openevse</li>
<li>Select your WiFi network from list of available networks</li>
<li>Enter WiFi Passkey then click `Connect`<br />
<img src="/linuxkidd/ev4rv/raw/master/images/openevse_wifi-scan.png" alt="Wifi setup"></li>

<li>OpenEVSE should now connect to local wifi network and return local IP address.</li>
<li>Browse to local IP address by clicking the hyperlink (assuming your computer is on the same WiFi network) On future boots EmonESP will automatically connect to this network.</li>
</ol>

<i>Note: on some networks it's possible to browse to the EmonESP using hostname [http://emonesp](http://emonesp) or on windows [http://emonesp.local](http://emonesp.local)</i>

<strong>If re-connection fails (e.g. network cannot be found) the EmonESP will automatically revert back to WiFi AP mode after a short while to allow a new network to be re-configued if required. Re-connection to existing network will be attempted every 5min.</strong>


<h3>Setup MQTT</h3>
<img src="/linuxkidd/ev4rv/raw/master/images/openevse_mqtt.png" alt="MQTT Setup"/>
<ol>
<li>Click on the `Services` tab in the OpenEVSE web interface</li>
<li>Check the `Enable MQTT` checkbox</li>
<li>Enter Raspberry Pi IP address in the `Host*:` field.</li>
<li>In the `Base-topic*:` field, enter `openevse`</li>
<li>Click the `Connect` or `Save` button</li>
<li>After a few seconds `Connected: No` should change to `Connected: Yes` if connection is successful. Re-connection will be attempted every 10s.</li>
</ol>