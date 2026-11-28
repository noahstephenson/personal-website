Title: Projects
Slug: projects

<div class="project-card" id="lifeline">

<h3>Project Lifeline: UAS Mission Assurance Simulation</h3>

<p>The mission assurance layer for a simulated medical supply delivery: when mission software should change its recommendation, and what evidence it needs before reporting a completed delivery. Scenarios run in a deterministic Python model and in PX4 and Gazebo software-in-the-loop, with an Open MCT dashboard for replaying decisions. A 99-run boundary sensitivity study caught floating-point equality errors on the first pass; they were corrected and retested.</p>

<figure class="case-figure"><img src="{static}/images/lifeline-demo.gif" alt="Replay of Lifeline scenario T-01 in the Open MCT dashboard" loading="lazy"><figcaption>Scenario T-01 replayed in the Open MCT dashboard.</figcaption></figure>

<p><strong>Tools:</strong> <span class="tools-tag">Python</span> <span class="tools-tag">PX4</span> <span class="tools-tag">Gazebo</span> <span class="tools-tag">MAVSDK</span> <span class="tools-tag">Open MCT</span></p>

<p><a href="https://github.com/noahstephenson/lifeline-uas-assurance" target="_blank" rel="noopener">GitHub &rarr;</a></p>

</div>

<div class="project-card" id="spacecraft">

<h3>Fractionated Spacecraft Architecture Tradespace</h3>

<p>When is it worth splitting a spacecraft&rsquo;s functions across several vehicles? Across 37 monolithic and distributed architectures for an Earth-observation mission, simple fractionation fell below the monolithic baseline, while targeted redundancy raised availability from 0.8514 to as high as 0.9959 at higher mass and cost.</p>

<figure class="case-figure"><a href="{static}/images/spacecraft-cost-vs-resilience.png"><img src="{static}/images/spacecraft-cost-vs-resilience.png" alt="Normalized cost against mission availability for 37 spacecraft architectures, Pareto-efficient designs highlighted" loading="lazy"></a><figcaption>Normalized cost against availability; Pareto-efficient designs highlighted.</figcaption></figure>

<p><strong>Tools:</strong> <span class="tools-tag">Python</span> <span class="tools-tag">Tradespace Analysis</span></p>

<p><a href="https://github.com/noahstephenson/fractionated-spacecraft-tradespace" target="_blank" rel="noopener">GitHub &rarr;</a></p>

</div>

<div class="project-card" id="trading">

<h3>Paper Trading Web App</h3>

<p>A full-stack paper trading platform built in 2026 with Django and Postgres, deployed on Render. Includes a trade rationale journal, cash balance tracking, an AI trading coach built on the Anthropic API, and a trade reflection workflow designed to make you articulate why you made a trade before and after you make it.</p>

<p><strong>Tools:</strong> <span class="tools-tag">Django</span> <span class="tools-tag">Postgres</span> <span class="tools-tag">Python</span> <span class="tools-tag">Anthropic API</span></p>

<p><a href="https://trading.noahjstephenson.com" target="_blank" rel="noopener">Live app &rarr;</a> &middot; <a href="https://github.com/noahstephenson/Paper-Trading-App" target="_blank" rel="noopener">GitHub &rarr;</a></p>

</div>

<div class="project-card" id="smart-magazine">

<h3>Smart M4 Magazine</h3>

<p><strong>Problem:</strong> Soldiers lack real-time ammunition awareness in operational environments, creating a critical gap in squad-level situational awareness.</p>

<p><strong>Approach:</strong> Developed a full MBSE architecture from operational requirements through functional decomposition and interface definition. Designed integration path with ATAK and IVAS platforms.</p>

<p><strong>Tools:</strong> <span class="tools-tag">SysML</span> <span class="tools-tag">MagicDraw / Cameo</span> <span class="tools-tag">MBSE</span></p>

<p><strong>Outcome:</strong> System architecture delivering real-time ammo awareness at squad level. Defined data flows from sensor to display across the ATAK/IVAS integration boundary.</p>

</div>
