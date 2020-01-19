<ol>
 	<li>The House Energy Monitor device monitors the current used by the coach.</li>
 	<li>It provides these readings to the Raspberry Pi</li>
 	<li>The software running on the Raspberry Pi receives notice of the current use change and recalculates the amount that's left over for the EV to charge with.</li>
 	<li>The software publishes the new EV charge limit for the OpenEVSE to use.</li>
 	<li>The OpenEVSE unit sends the new EV charge limit to your EV.</li>
</ol>