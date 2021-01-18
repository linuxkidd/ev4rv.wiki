<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">&lt;&lt; Previous: OpenEVSE: Configuration</a></td>
  </tr>
</table>
</div>

Congratulations on making it this far!  Believe it or not, you're pretty well done.  Now, it's time to check that everything is talking as expected and learn how to handle ongoing configuration of the EV4RV Software so you don't trip your pedestal breaker.

<ol>
<li>In your web browser, navigate to the Raspberry Pi IP address.<br />
<strong>Example:</strong> http://192.168.1.5</li>
<li>After a moment, you should see a screen similar to this:<br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Main_Screen.jpg" alt="EV4RV Screenshot"></li>
<li>Let's go through each section one at a time:
<hr /><img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Coach_Power.jpg" alt="EV4RV Coach Power"/><br />
This screen shows the Last time an update was received for the Coach Power measurement, along with all values received.
<hr /><img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-OpenEVSE_Config.jpg" alt="EV4RV OpenEVSE Config"/><br />
This is the configuration for your EVSE Power Limiting:
<ul>
<li><strong>Shore Power breaker</strong> - This is the size of your Power Pedestal Breaker.</li>
<li><strong>Shore Voltage</strong> - This is either 120v or 240v. Typically, a 50 amp RV plug is 240v and smaller RV plugs ( 30, 20, 15 ) are 120v.  This choice determines how the RV Max Current is calculated ( either max of either line, or additive ).</li>
<li><strong>Trip Margin</strong> - This is the margin left-over to prevent overheating the breaker or tripping the breaker during sudden RV load increases.  Note that breakers are only rated for 80% of their stated load under continuous high current usage.  This means you should leave this value at 10 or more for a 50 amp shore power breaker.</li>
</ul>
This area also shows the RV Maximum Current in use, the proposed EVSE Limit, and the EVSE's response, Pilot signal, and how much current your EV is pulling (EVSE Current).<br />
<strong>Note:</strong>
<ul>
<li>The <code>RV Max Current</code>, <code>EVSE Limit</code>, and <code>EVSE Response</code> value will update every second.</li>
<li>However, the <code>EVSE Current</code> and <code>EVSE Pilot</code> values will only update once per minute.</li>
<li>Thus, they will lag behind the <code>EVSE Limit</code> being displayed.</li>
<li> Don't be alarmed by this behavior.  The <code>EVSE Response</code> should closely follow the <code>EVSE Limit</code> and should be used to confirm successful setting.</li>
</ul>
<hr /><img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Stats.jpg" alt="EV4RV Stats"/><br />
Reported here is the Charge Rate of your EVSE in Miles per Hour, how much energy has been added in kW and Miles.  The reset button clears the 'Added' section.
</li>
</ol>
<h2>Is that it?</h2>
<strong>Almost...</strong><br />
There are three more screens accessed via the menu.  To open the menu, click or touch the 3 horizontal bars at the top left.<br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Menu.jpg" alt="EV4RV Menu"/>
<hr />
<strong>On the 'Graphs' page... <br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Current_History.jpg" alt="EV4RV Current History"/><br />
This page allows you to see the current history for the past 30 minutes.  This includes the Current usage for Leg 1, Leg 2 of your RV as well as current usage of your OpenEVSE.  This will be useful to screenshot should you need to convince an RV Park electrician that you really weren't drawing too much current when a weak breaker trips.
<hr />
<strong>On the 'System' page, you'll find:</strong><br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-System.jpg" alt="EV4RV System"/><br />
This page allows configuring the efficiency of your EV, checking for and applying updates as well as rebooting or shutting down the EV4RV system.  The EV efficiency setting is critical for the charge 'Miles per Hour' estimation to be accurate.
<hr />
<strong>And the 'Logs' page contains:</strong><br />
<img src="/linuxkidd/ev4rv/raw/master/images/EV4RV/EV4RV-Logs.jpg" alt="EV4RV Logs"/><br />
Here you'll find notices of instances where the CircuitSetup Energy Monitor may have disconnected.  
<strong>NOTE:</strong>
<ul>
<li>If the EV4RV software doesn't receive an update from the Coach Energy Monitor device for 30 seconds, it will disable the OpenEVSE so that your vehicle stops charging and prevents tripping the power pedestal breaker.</li>
<li>Once readings return, EV4RV will automatically re-enabled charging on the OpenEVSE.</li>
</ul>

<div width=100% align=center>
<table>
  <tr>
    <td align="left"><a href="/linuxkidd/ev4rv/wiki/OpenEVSE-Initial-Configuration">&lt;&lt; Previous: OpenEVSE: Configuration</a></td>
  </tr>
</table>
</div>