<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/">&lt;&lt; Previous: Introduction</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Software-Installation">Software Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>

<h3>Parts List:</h3>
<h4>Computer oriented parts:</h4>
<ol>
 	<li><strong>An existing WiFi network in your RV!</strong>
        <ul><li>This part is critical.  The devices used for this project talk over WiFi.  This could be an always-on Hotspot from a Cellular Carrier or anything more elaborate.</li>
            <li>This <strong>CAN NOT</strong> be campground WiFi.  You must use a separate network internal to your RV for this to work properly.</li>
        </ul>
 	</li>
 	<li>A current monitor system capable of measuring up to 50 amps, split phase. This device allows for monitoring of the RV's power usage.<br />
There are two supported options at this time, both work very well but availability may dictate one vs the other.
 	<ul>
	 	<li><a href="https://circuitsetup.us/index.php/product/split-single-phase-real-time-whole-house-energy-meter-kit-programmed-esp32-2-cts-abs-box/">CircuitSetup Split Single Phase Real Time Whole House Energy Monitor Kit</a>
		<ul>
		 	<li>Be sure to include the '9v AC Transformer' -- Note that this is AC, not DC powered.</li>
		</ul>
		</li>
		<li><a href="https://shopusa.shelly.cloud/shelly-em-50a-clamp-wifi-smart-home-automation#201">Shelly EM with 2 x 50A Clamp</a>
		<ul>
			<li>Note this unit has an internal power supply, but you'll need to provide a connection for power -- An old exension cord works well for this.</li>
			<li>The white 'Neutral' wire should be connected to the N terminal, and the black 'Hot' wire should be connected to the L terminal.</li>
		</ul>
	</ul></li>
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
 	<li>The Pi Zero is sufficient for basic functionality, but isn't well suited for full <a href="https://github.com/emoncms/emoncms">local logging via EmonCMS</a>, however you can still use a paid account on the <a href="https://emoncms.org/">EmonCMS.org</a> site.</li>
</ul>
</li>
 	<li><a href="https://amzn.to/2G4Dtxq">Raspberry Pi 4 Starter Kit</a>
<ul>
 	<li>The Pi 4 has plenty of power for basic functionality as well as local logging via EmonCMS.  Note that installation and configuration of EmonCMS is <a href="https://github.com/openenergymonitor/EmonScripts/blob/master/install/readme.md">well documented via this link</a>.</li>
</ul>
</li>
 	<li>Technically, any computer that you want to keep on all the time, that can run an <a href="http://mqtt.org/">MQTT</a> server and <a href="https://nodered.org/">NodeRED</a> will work just fine. And if you knew what those services were before clicking their respective links, you can likely skip the Raspberry Pi and use whatever computer you like.</li>
</ul>
</li>
</ol>

<h4>Power related parts:</h4>
<ol>
<li>The OpenEVSE unit ( mentioned in the computer parts section above -- but it handles power, so mentioning it here too )</li>
<li>A way to safely split 50 amp power:
<ul>
<li>Option 1: The non-stealth, easy way:
<ul>
<li>A <a href='https://amzn.to/38DNRsS'>NEMA 14-50 splitter</a></li>
<li>A NEMA 14-50 Extension: <a href='https://amzn.to/2UWRsho'>15 ft</a> / <a href='https://amzn.to/38MQLLC'>30 ft</a> / <a href='https://amzn.to/2P2LLL7'>50 ft</a> -- your choice</li>
</ul>
</li>
<li>Option 2: The Stealth, but more complex way:
<ul>
<li><strong>Caution: Here be dragons!</strong><br />This type of wiring should only be performed by someone who's comfortable with handling high current electrical circuits.  If the most complex electrical thing you've done is replace a light bulb, you should stick with Option 1 or hire someone to do this part of the install.</li>
<li>A <a href='https://amzn.to/2ljGvaB'>Load center for splitting power</a></li>
<li>2 x <a href='https://amzn.to/2mzwPZt'>50 amp double pole breakers</a></li>
<li>Miscellaneous <a href='https://www.homedepot.com/p/Southwire-By-the-Foot-6-3-Stranded-Romex-SIMpull-CU-NM-B-W-G-Wire-63950099/204632777'>Wire</a>, <a href='https://www.homedepot.com/p/1-in-Non-Metallic-NM-Twin-Screw-Clamp-Connector-90513/100113541'>Clamp connectors</a>, <a href='https://www.homedepot.com/p/Halex-3-4-in-ACC-Non-Metallic-Strain-Relief-Cord-Connector-27697/202077092'>Strain relief</a> and a NEMA 14-50 Receptacle, Box and way to make it water-tight(ish).</li>
</ul>
</li>
</ul>
</li>
</ol>
<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/">&lt;&lt; Previous: Introduction</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Software-Installation">Software Installation :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>