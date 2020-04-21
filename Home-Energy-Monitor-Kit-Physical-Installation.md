<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Software-Installation">&lt;&lt; Previous: Software Installation</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Initial-Configuration">HEM: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>

As detailed in the <a href="/linuxkidd/ev4rv/wiki/Parts-List">Parts List</a>, you'll need a <strong>either</strong> <a href="https://circuitsetup.us/index.php/product/split-single-phase-real-time-whole-house-energy-meter-kit-programmed-esp32-2-cts-abs-box/">CircuitSetup Split Single Phase Real Time Whole House Energy Monitor Kit</a> <strong>or</strong> a <a href="https://shopusa.shelly.cloud/shelly-em-50a-clamp-wifi-smart-home-automation#201">ShellyEM Energy Monitor</a>.  These kits is relatively easy to install but care must be taken since all of your RV's power flows through the installation area.

<ol>
<li>Pick your installation location.  Possible options:
<ul>
<li>The RV Breaker panel: This is a fairly convenient location with easy access to the incoming power wires.<br />
<img src="/linuxkidd/ev4rv/raw/master/images/Locations/Breaker_Panel_thumbnail.jpg" alt="Breaker Box"/></li>
<li>The output of your Auto Transfer Switch: Another convenient location.<br />
<strong>NOTE:</strong> This location is only useful if the EV power is split off <i>before</i> the ATS.  Otherwise, you'll be measuring the combined EV and Coach current which is not functional for this solution.
<img src="/linuxkidd/ev4rv/raw/master/images/Locations/ATS_thumbnail.jpg" alt="Auto Transfer Switch output"/></li>
<li>The output of your newly installed Load Center: If you go with the stealth install, you can put the current clamps on the output of the RV output double pole breaker.
<img src="/linuxkidd/ev4rv/raw/master/images/Locations/Load_Center_thumbnail.jpg" alt="Load Center RV Output"/></li>
</ul>
<li>Disable any Automatic Generator Start system you may have on your RV.</li>
<li><strong>Turn off</strong> your RV's shore power breaker at the pedestal.</li>
<li><strong>Unplug</strong> your RV's power cord from the pedestal.</li>
<li>Remove the access panel for your desired installation location</li>
<li>Snap the current clamps around the <strong>RED</strong> and <strong>BLACK</strong> wires -- NOT the White, Green or bare copper wires.<br />
<strong>NOTE:</strong> The current clamps have current flow markings on them.  Ensure the arrow points TO the RV Side and away from the power source for one leg ( Red or Black ), and away from the RV / Toward the power source for the other leg ( Black or Red ).</li>
<li>Route the current clamp wires out of the enclosure in a way that prevents them from being crimped or cut when you close the panel back up.</li>
<li>Connect the current clamps into the CircuitSetup or ShellyEM.
<ul>
<li>For the CircuitSetup,the current clamps connect via a 1/8" headphone jacks on the side of the main box.</li>
<li>For the ShellyEM, the current clamps connect via screw terminals labeled P1+/- and P2+/-.  Be sure the leads for one coil stay on the same numbered terminals ( aka, both to P1 ... or both to P2 ).</li>
</ul></li>
<li>Power the current monitoring device:
<ul>
<li>For the CircuitSetup, plug the 9vac Power Adapter into an outlet and connect the Power Adapter to the power input of the CircuitSetup main box.</li>
<li>For the ShellyEM, use zip cord ( low power 2 wire extension cord works well ) or some other power wires, connecting the white (Neutral) wire to the 'N' terminal, and either the black or red (Line) wire to the 'L' terminal.</li>
</ul>
</li>
<li>Mount the current monitor as you see fit. ( Double-sided tape, velcro, etc )<br />
<strong>Note:</strong> Since these devices connect via WiFi, you will need to mount them external to the power panel if it's metal.</li>
<li>Re-install the access panel onto the enclosure.</li>
<li>Plug the RV Power cord back into the power pedestal.</li>
<li>Turn on the RV Power breaker at the power pedestal.</li>
</ol>

<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/Software-Installation">&lt;&lt; Previous: Software Installation</a></td>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Home-Energy-Monitor-Kit-Initial-Configuration">HEM: Configuration :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>