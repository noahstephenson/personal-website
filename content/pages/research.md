Title: Research
Slug: research

<div class="case-study">

<div class="case-study-header">
<span class="case-number">01</span>
<div>
<h2>GRALE Reference Architecture</h2>
<p class="case-meta">2026 to 2027 &middot; SysML &middot; MagicDraw/Cameo &middot; Interface Control Documents &middot; Archaius and USMA capstone</p>
</div>
</div>

<p>GRALE is a bolt-on module for small drones, and a bolt-on only works if its interface to the host aircraft is clearly defined. I started on that interface as a summer intern at Archaius and now lead a capstone team carrying it forward.</p>

<ul>
<li>Modeled the flight controller interface to GRALE in SysML</li>
<li>Wrote the interface control documents for that interface, tying the model to the documentation</li>
<li>Lead a capstone team extending the work to a complete SysML reference architecture for GRALE</li>
</ul>

</div>

<div class="case-study">

<div class="case-study-header">
<span class="case-number">02</span>
<div>
<h2>Tiered Multi-Factor Authentication System</h2>
<p class="case-meta">2026 &middot; SysML &middot; MagicDraw/Cameo &middot; Raspberry Pi &middot; Node-RED &middot; Django &middot; With Matthew Wolfe &middot; <a href="https://github.com/noahstephenson/MFA-System" target="_blank" rel="noopener">GitHub &rarr;</a></p>
</div>
</div>

<p class="case-section-label">Problem</p>

<p>Most authentication systems are built on the assumption that the network will be there when you need it. Some environments don&rsquo;t allow that. They have to work fully connected, partially degraded, or completely offline. The question was whether those conditions call for different architectures, and whether all three can still meet the same Zero Trust requirements.</p>

<p class="case-section-label">Approach</p>

<ul>
<li>Built a tiered RFID, PIN, and fingerprint authentication prototype on a Raspberry Pi, with Node-RED collecting factors and Django deciding access</li>
<li>Developed a three-phase method that holds model and prototype in bidirectional refinement and derives tier-specific architectures from one requirement set</li>
<li>Released the implementation and experiment harness at a fixed commit for reproducibility</li>
</ul>

<p class="case-section-label">Findings</p>

<ul>
<li>Measured adversary containment across twenty protected resources: where two tiers authorize the same scope, a factor required by only one tier protects nothing</li>
<li>Presented and published at IEEE MILCOM 2026</li>
</ul>

</div>

<div class="case-study">

<div class="case-study-header">
<span class="case-number">03</span>
<div>
<h2>Aerospace Communications Architecture Studies</h2>
<p class="case-meta">2026 &middot; Three sole-author papers accepted at the 2027 IEEE Aerospace Conference</p>
</div>
</div>

<ul>
<li><strong>Multirotor communications relay.</strong> Derived the service envelope of a multirotor relay, with range bounded by the link budget and loiter time by a hover power model calibrated against published flight data. <a href="https://github.com/noahstephenson/low-cost-relay-uas" target="_blank" rel="noopener">GitHub &rarr;</a></li>
<li><strong>UAV mesh relay selection.</strong> Simulated four relay selection policies in a six-node UAV mesh over 30 paired seeds; adaptive selection wins when obstructions persist and falls to one fifth of static delivery when they flip quickly. <a href="https://github.com/noahstephenson/uav-relay-mesh-network" target="_blank" rel="noopener">GitHub &rarr;</a></li>
<li><strong>LEO imagery delivery.</strong> Traced notional Army mission needs to the interfaces between a commercial LEO imagery service and a tactical terminal, then compared seven delivery alternatives in a contact simulation. <a href="https://github.com/noahstephenson/leo-edge-architecture" target="_blank" rel="noopener">GitHub &rarr;</a></li>
</ul>

</div>

<div class="case-study">

<div class="case-study-header">
<span class="case-number">04</span>
<div>
<h2>Drone-Based Battery Recharging System</h2>
<p class="case-meta">2026 &middot; MBSE &middot; SysML &middot; With Vikram Mittal</p>
</div>
</div>

<p>A drone that flies to a forward unit, lands, and recharges soldier batteries. We compared four architectures with a value model and selected a fuel-cell fixed-wing VTOL estimated at 34 kg, 90 km/h cruise, a 100 km mission radius, and 6 kWh delivered. It is a conceptual design, not a built or tested aircraft.</p>

</div>

<div class="case-study">

<div class="case-study-header">
<span class="case-number">05</span>
<div>
<h2>Lean Six Sigma Study, Cadet Uniform Factory</h2>
<p class="case-meta">November 2026 to present &middot; Sponsored by Army Sustainment Command</p>
</div>
</div>

<p>A study to eliminate non-value-added time by moving the factory&rsquo;s bundle ticket and manhour tracking into the CLOTH App (Palantir Foundry), with QR or RFID capture at each production step. The sponsor estimates the redesign would eliminate annual licensing fees and save supervisors about 10 hours per week.</p>

</div>

<h2>Publications</h2>

<ul class="pub-list">
<li><strong>Model-Based Rapid Prototyping of Tiered MFA for Cyber-Physical Systems in Contested Environments</strong><br>With Matthew Wolfe &middot; IEEE MILCOM 2026 &middot; Presented and published</li>
<li><strong>System Architecture and Mission Feasibility of a Multirotor Communications Relay</strong><br>2027 IEEE Aerospace Conference &middot; Accepted</li>
<li><strong>Obstruction Persistence and Switching Cost in UAV Mesh Relay Selection</strong><br>2027 IEEE Aerospace Conference &middot; Accepted</li>
<li><strong>LEO Imagery Delivery to the Tactical Edge</strong><br>2027 IEEE Aerospace Conference &middot; Accepted</li>
<li><strong>Model-Based Systems Engineering Design of a Drone-Based Battery Recharging System for Dismounted Soldiers</strong><br>With Vikram Mittal (first author) &middot; Drones and Autonomous Vehicles &middot; Accepted, pending publication</li>
<li><strong>When GPS Is Jammed, Who Keeps Aviation Connected?</strong><br>IEEE Technology and Society Magazine &middot; Opinion article &middot; In minor revision</li>
<li><strong>Measuring Downstream Procurement After Public R&amp;D Awards: Prior Procurement History, Event Timing, and Classification Uncertainty in Army SBIR/STTR</strong><br>Research Evaluation &middot; Under review</li>
</ul>

<h2>Presentations</h2>

<ul>
<li>IEEE MILCOM 2026, paper presentation &middot; October 2026</li>
<li>NE INCOSE Fall Workshop, Worcester Polytechnic Institute, poster &middot; November 2026</li>
<li>Army Research Technical Exchange, poster &middot; September 2026</li>
</ul>
