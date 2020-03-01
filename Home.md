<h3>Introduction</h3>
On October 13th of 2015, we embarked on a new adventure.  That, you see.. is the day we picked up our first Tesla electric vehicle!  A 2015 Tesla Model S 90D.  But, we are a bit atypical in that we also travel the country full time in a motor coach.  Initially, we thought we could charge the Tesla off of the RV-30 amp plug while we power the coach off of the 50 amp connection.  This ultimately did not work out so well.

There were a few issues with the 30 + 50 amp plug use.
<ul>
 	<li>Many RV parks are not wired to support the use of both the 30 and 50 amp connections at the same time.
<ul>
 	<li>You see, the wire size needed to supply 80 amps to the pedestal is quite expensive, and RV parks often require very long runs to supply the sites.  Since RV park designers and engineers don't see have an expectation that both will be used, they tend to run smaller gauge wire to save installation costs for something that no one thinks is necessary in the first place.</li>
</ul>
</li>
 	<li>Many RV parks allocate a portion of the lot rental fee to cover expected electrical usage.
<ul>
 	<li>There's no expectation that both the 30 and 50 amp plugs would be used, so the fee portion charged to cover electricity consumption doesn't include enough to cover this dual plug use.  In order for the RV parks to stick around for us to use, we have to ensure they can remain profitable.  While this may be a small amount compared to other costs, every little bit adds up and we shouldn't take advantage.</li>
</ul>
</li>
</ul>
So, what to do?  Could you safely power the coach AND charge your EV from the same 50 amp plug?  Let's talk this through.
<dl>
 	<dt>Can you safely power the coach AND charge your EV from the same 50 amp plug?</dt>
 	<dd>Yes! But you need to have some things setup first, otherwise you'll trip the breaker pretty quickly.</dd>
 	<dt>With these big coaches, is there enough power left over to charge an EV?</dt>
 	<dd>Yes! It's quite surprising how often even the biggest RVs use only a small fraction of the available power. There's plenty left over to charge up an EV!</dd>
 	<dt>How do you keep the breaker from tripping when the load changes?</dt>
 	<dd>That's where a bit of hardware and a bit of software come in. Keep reading...</dd>
 	<dt>Which Electric Vehicles will this work for? Only a Tesla?</dt>
 	<dd>Actually, this setup will work with the parts listed below for any EV that has an ability to charge from a <a href="https://en.wikipedia.org/wiki/SAE_J1772" target="_blank">J1772 plug</a>. This includes practically every EV sold in the US. However, you should confirm your EV can use a <a href="https://en.wikipedia.org/wiki/SAE_J1772">J1772 plug</a> for charging <strong>BEFORE</strong> purchasing any equipment for this project.</dd>
 	<dt>What about EVs that need a <a href="https://en.wikipedia.org/wiki/Type_2_connector" target="_blank">Type 2 Mennekes</a> plug?</dt>
 	<dd>The shop for the EVSE we use (OpenEVSE) does list a <a href="https://store.openevse.com/products/advanced-series-32a-iec-type-2-kit-bundle" target="_blank">Mennekes Kit bundle</a>. It does not include the input power cord, nor do they seem to offer one fully assembled. However, if you're comfortable putting the kit together, it <i>should</i> work. Since we have no experience with Type 2 Mennekes vehicles, we simply cannot guarantee comparability.</dd>
</dl>

<h3>Theory of Operation</h3>
<ol>
 	<li>The House Energy Monitor device monitors the current used by the coach.</li>
 	<li>It provides these readings to the Raspberry Pi via your existing WiFi network.</li>
 	<li>The software running on the Raspberry Pi receives notice of the current use change and recalculates the amount that's left over for the EV to charge with.</li>
 	<li>The software publishes the new EV charge limit via your existing WiFi network for the OpenEVSE to use.</li>
 	<li>The OpenEVSE unit sends the new EV charge limit to your EV.
</li>
</ol>
<strong>NOTE:</strong>
<ul>
<li>If the EV4RV software doesn't receive an update from the Coach Energy Monitor device for 30 seconds, it will disable the OpenEVSE so that your vehicle stops charging and prevents tripping the power pedestal breaker.</li>
<li>Once readings return, EV4RV will automatically re-enabled charging on the OpenEVSE.</li>
</ul>

You can use the <strong>Table of Contents</strong> at the right to see more details.

<h4>EV4RV Introduction Video</h4>
<a href='https://www.youtube.com/watch?v=IPyFwH-hJbo'><img src='https://img.youtube.com/vi/IPyFwH-hJbo/0.jpg'></a>

<div width=100% align=center>
<table>
  <tr>
    <td align="right"><a href="/linuxkidd/ev4rv/wiki/Parts-List">Parts List :Next &gt;&gt;</a></td>
  </tr>
</table>
</div>