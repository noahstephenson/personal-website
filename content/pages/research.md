Title: Research
Slug: research

<p class="research-intro">Research and engineering studies from 2026. Most of it uses model-based systems engineering to pin down what a defense system has to guarantee, then tests that against a prototype or a simulation.</p>

<nav class="jump-links" aria-label="On this page">
<a href="#archaius">Archaius</a>
<a href="#mfa">Tiered MFA</a>
<a href="#aerospace">Aerospace studies</a>
<a href="#drone-recharging">Drone recharging</a>
<a href="#lean-six-sigma">Lean Six Sigma</a>
<a href="#publications">Publications</a>
</nav>

<div class="case-study" id="archaius">

<div class="case-study-header">
<span class="case-number">01</span>
<div>
<h2>Reference Architecture Modeling, Archaius</h2>
<p class="case-meta">2026 to 2027 &middot; SysML &middot; MagicDraw/Cameo &middot; Interface Control Documents</p>
</div>
</div>

<p>As a summer intern at Archaius, a defense technology company, I modeled a product interface in SysML and wrote the interface control documents that carry it. I now lead a capstone team extending that work to a complete reference architecture.</p>

</div>

<div class="case-study" id="mfa">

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

<figure class="case-figure">
<a href="{static}/papers/stephenson-mfa-poster-ne-incose-2026.pdf"><img src="{static}/images/mfa-poster-ne-incose-2026.jpg" alt="Poster: Model-Based Rapid Prototyping of Tiered Multi-Factor Authentication for Cyber-Physical Systems" loading="lazy"></a>
<figcaption>Poster presented at the NE INCOSE Fall Workshop, November 2026. Select it for the full PDF.</figcaption>
</figure>

</div>

<div class="case-study" id="aerospace">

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

<figure class="case-figure">
<a href="{static}/images/relay-physical-architecture.svg"><img src="{static}/images/relay-physical-architecture.svg" alt="Physical architecture of the multirotor communications relay: payload and carrier subsystem groups" loading="lazy"></a>
<figcaption>Physical architecture of the multirotor relay, generated from the model records in the project repository.</figcaption>
</figure>


</div>

<div class="case-study" id="drone-recharging">

<div class="case-study-header">
<span class="case-number">04</span>
<div>
<h2>Drone-Based Battery Recharging System</h2>
<p class="case-meta">2026 &middot; MBSE &middot; SysML &middot; With Vikram Mittal</p>
</div>
</div>

<p>A drone that flies to a forward unit, lands, and recharges soldier batteries. Dr. Mittal and I compared four architectures with a value model and selected a fuel-cell fixed-wing VTOL estimated at 34 kg, 90 km/h cruise, a 100 km mission radius, and 6 kWh delivered. It is a conceptual design, not a built or tested aircraft.</p>

</div>

<div class="case-study" id="lean-six-sigma">

<div class="case-study-header">
<span class="case-number">05</span>
<div>
<h2>Lean Six Sigma Study, Cadet Uniform Factory</h2>
<p class="case-meta">November 2026 to present &middot; Sponsored by Army Sustainment Command</p>
</div>
</div>

<p>A study to eliminate non-value-added time by moving the factory&rsquo;s bundle ticket and manhour tracking into the CLOTH App (Palantir Foundry), with QR or RFID capture at each production step. The sponsor estimates the redesign would eliminate annual licensing fees and save supervisors about 10 hours per week.</p>

</div>

<h2 class="list-heading" id="publications">Publications</h2>

<ul class="pub-list">
<li><span class="pub-title">Model-Based Rapid Prototyping of Tiered MFA for Cyber-Physical Systems in Contested Environments</span><span class="pub-venue">N. Stephenson and M. Wolfe &middot; IEEE MILCOM 2026</span><span class="pub-meta"><span class="status">Presented and published</span><span class="pub-links"><a href="{static}/papers/stephenson-wolfe-milcom-2026.pdf">PDF</a> <a href="{static}/papers/stephenson-milcom-2026-slides.pdf">Slides</a> <a href="https://github.com/noahstephenson/MFA-System" target="_blank" rel="noopener">Code</a></span></span><details class="abstract"><summary>Abstract</summary><p>A SysML model governed the rapid prototyping of this tiered multi-factor authentication capability, and this paper reports what building against it surfaced. A tier is an operating mode of an authentication capability, defined by its required factors together with the scope it authorizes, the conditions it applies under, and what it records. What separates them is authorization scope, operating precondition, and accountability, so a tier is a joint constraint over several design points rather than a factor set. Where two tiers share authorization scope, the factor that only one of them requires protects nothing: an adversary holding a cloned badge and a known PIN reached all twenty protected resources by asserting the tier that does not require a fingerprint, the same twenty a legitimate Tier 1 subject reached. Requiring a minimum tier per resource contains the adversary, but no resource whose minimum sits above Tier 3 can also be reachable under degraded access. The model holds accountability fixed under degradation; the prototype did not, and all three tiers left approved access decisions unrecorded when the audit path failed mid-request. The operating tier is an input to the capability rather than something it selects, and nothing checks the asserted tier against the condition that prompted it. The experiment harness and its results are in a public repository. The prototype provides evidence of a potential implementation, not formal security validation.</p></details></li>
<li><span class="pub-title">System Architecture and Mission Feasibility of a Multirotor Communications Relay</span><span class="pub-venue">N. Stephenson &middot; 2027 IEEE Aerospace Conference</span><span class="pub-meta"><span class="status">Accepted</span><span class="pub-links"><a href="{static}/papers/stephenson-aeroconf-2027-relay.pdf">Accepted manuscript</a> <a href="https://github.com/noahstephenson/low-cost-relay-uas" target="_blank" rel="noopener">Code</a></span></span><details class="abstract"><summary>Abstract</summary><p>An airborne relay can restore a radio path across an obstruction, but the aircraft must carry and power the payload long enough to provide useful service. This paper examines which placement and dwell targets warrant further development for a notional multirotor relay. The architecture assigns mission traffic to the payload and aircraft command, electrical power, and mechanical support to the carrier. That allocation defines two screens: a link check on both relay hops and a carrier check that closes the battery, mass, and hover-power loop. At 10 km separation and 120 m relay height, the reference 30-minute case closes at 4.77 kg with a 0.50 m rotor, while the 45-minute case exceeds both size limits. Moving the relay toward the ground endpoint raises the weaker-hop margin by about 1 dB without changing modeled hover demand, which makes it a provisional candidate for site assessment. Published hover data constrain one power coefficient. Fitting it to each test point alone moves the rotor-size boundary from 33 to 49 minutes, and pairing the least favorable point with a 15 percent hover-power allowance places that boundary near 28 minutes. The 30-minute target is therefore a candidate that installed hover-power measurements must confirm. Site-specific link measurements and a payload-fault check address the other risks to that decision. The assessment covers outbound traffic during hover. The contribution is a traceable path, organized by the NASA system design processes, from each failed screen to the design decision and interface test it calls for.</p></details></li>
<li><span class="pub-title">Obstruction Persistence and Switching Cost in UAV Mesh Relay Selection</span><span class="pub-venue">N. Stephenson &middot; 2027 IEEE Aerospace Conference</span><span class="pub-meta"><span class="status">Accepted</span><span class="pub-links"><a href="https://github.com/noahstephenson/uav-relay-mesh-network" target="_blank" rel="noopener">Code</a></span></span></li>
<li><span class="pub-title">LEO Imagery Delivery to the Tactical Edge</span><span class="pub-venue">N. Stephenson &middot; 2027 IEEE Aerospace Conference</span><span class="pub-meta"><span class="status">Accepted</span><span class="pub-links"><a href="https://github.com/noahstephenson/leo-edge-architecture" target="_blank" rel="noopener">Code</a></span></span></li>
<li><span class="pub-title">Model-Based Systems Engineering Design of a Drone-Based Battery Recharging System for Dismounted Soldiers</span><span class="pub-venue">V. Mittal and N. Stephenson &middot; Drones and Autonomous Vehicles</span><span class="pub-meta"><span class="status">Accepted, pending publication</span></span></li>
</ul>

<p class="pub-note">PDFs are author versions for personal and academic use. &copy; 2026 IEEE. Personal use of this material is permitted; permission from IEEE must be obtained for all other uses.</p>

<h2 class="list-heading">Presentations</h2>

<ul class="pub-list">
<li><span class="pub-title">IEEE MILCOM 2026</span><span class="pub-venue">Paper presentation &middot; October 2026</span><span class="pub-meta"><span class="pub-links"><a href="{static}/papers/stephenson-milcom-2026-slides.pdf">Slides</a></span></span></li>
<li><span class="pub-title">NE INCOSE Fall Workshop, Worcester Polytechnic Institute</span><span class="pub-venue">Poster &middot; November 2026</span><span class="pub-meta"><span class="pub-links"><a href="{static}/papers/stephenson-mfa-poster-ne-incose-2026.pdf">Poster PDF</a></span></span></li>
<li><span class="pub-title">Army Research Technical Exchange</span><span class="pub-venue">Poster &middot; September 2026</span></li>
</ul>
