<h3>Parts List:</h3>
<ol>
 	<li><strong>An existing WiFi network in your RV!</strong>
        <ul><li>This part is critical.  The devices used for this project talk over WiFi.  This could be an always-on Hotspot from a Cellular Carrier or anything more elaborate.</li>
            <li>This <strong>CAN NOT</strong> be campground WiFi.  You must use a separate network internal to your RV for this to work properly.</li>
        </ul>
 	</li>
 	<li><a href="https://circuitsetup.us/index.php/product/split-single-phase-real-time-whole-house-energy-meter-kit-programmed-esp32-2-cts-abs-box/">CircuitSetup Split Single Phase Real Time Whole House Energy Monitor Kit</a>
<ul>
 	<li>Be sure to include the '9v AC Transformer' -- Note that this is AC, not DC powered.</li>
 	<li>This device allows for monitoring of the RV's power usage.</li>
 	<li>Are there other options? Oh ya... but this is the easiest to use for most people and is what the software and processes below are based on.</li>
</ul>
</li>
 	<li><a href="https://store.openevse.com/products/advanced-station">OpenEVSE Advanced Charging Station</a>
<ul>
 	<li>You must have the 'Advanced' version so that it has integrated WiFi.</li>
 	<li>Beyond that, feel free to choose whichever option you're most comfortable with, from fully assembled, to just a kit ready for you to put together on your own.</li>
 	<li>Could you do this with a different device? Yes, but it requires a lot more work and isn't nearly as flexible. We've selected this EVSE ( Electric Vehicle Supply Equipment ) as a best of breed for this project.</li>
</ul>
</li>
 	<li>A Raspberry Pi
<ul>
 	<li><a href="https://amzn.to/363Blk5">Raspberry Pi Zero W Starter Kit</a>
<ul>
 	<li>The Pi Zero is sufficient to basic functionality, but isn't well suited for full <a href="https://github.com/emoncms/emoncms">local logging via EmonCMS</a>, however you can still use a paid account on the <a href="https://emoncms.org/">EmonCMS.org</a> site.</li>
</ul>
</li>
 	<li><a href="https://amzn.to/2G4Dtxq">Raspberry Pi 4 Starter Kit</a>
<ul>
 	<li>The Pi 4 has plenty of power to basic functionality as well as local logging via EmonCMS.  Note that installation and configuration of EmonCMS is <a href="https://github.com/emoncms/emoncms">well documented via this link</a>.</li>
</ul>
</li>
 	<li>Technically, any computer that you want to keep on all the time, that can run an <a href="http://mqtt.org/">MQTT</a> server and <a href="https://nodered.org/">NodeRED</a> will work just fine. And if you knew what those services were before clicking their respective links, you can likely skip the Raspberry Pi and use whatever computer you like.</li>
</ul>
</li>
</ol>