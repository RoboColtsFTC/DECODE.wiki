<svg width="600" height="350" viewBox="0 0 550 350" xmlns="http://www.w3.org/2000/svg">
<defs>
<style>
.trajectory-path {
fill: none;
stroke: #007bff;
stroke-width: 2.5;
stroke-dasharray: 6, 4;
}
.vector-arrow {
fill: none;
stroke: #dc3545;
stroke-width: 2;
}
.arrowhead {
fill: #dc3545;
}
.guideline {
fill: none;
stroke: #6c757d;
stroke-width: 1.5;
stroke-dasharray: 3, 3;
}
.axis-line {
stroke: #343a40;
stroke-width: 1.5;
}
.label-text, .variable-text {
font-family: 'Inter', sans-serif;
font-weight: 600;
fill: #212529;
}
.label-text {
font-size: 16px;
}
.variable-text {
font-family: 'Inter', serif;
font-style: italic;
font-size: 22px;
font-weight: 700;
fill: #198754;
}
.goal-shape {
fill: #dc3545;
stroke: #a71d2a;
stroke-width: 2;
}
</style>
<marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5"
markerWidth="6" markerHeight="6"
orient="auto-start-reverse">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#343a40" />
</marker>
</defs>

<!-- Axes -->
<line class="axis-line" x1="20" y1="300" x2="480" y2="300" marker-end="url(#arrow)"></line>
<line class="axis-line" x1="40" y1="320" x2="40" y2="20" marker-end="url(#arrow)"></line>
<text class="label-text" x="250" y="320" text-anchor="middle">x</text>
<text class="label-text" x="20" y="170" text-anchor="middle">y</text>

<!-- Trajectory Path -->
<path id="trajectory" class="trajectory-path" d="M 50 290 Q 245 80 440 175"></path>

<!-- FTC Robot (Launch Point) -->
<g>
    <rect x="25" y="290" width="50" height="20" rx="2" fill="#6c757d" stroke="#343a40" stroke-width="1"></rect>
    <circle cx="35" cy="310" r="6" fill="#343a40"></circle>
    <circle cx="65" cy="310" r="6" fill="#343a40"></circle>
</g>
<text class="label-text" x="20" y="332">FTC Robot</text>

<!-- FTC DECODE Goal -->
<g>
    <polygon class="goal-shape" points="400,250 400,190 440,150 480,190 480,250"/>
    <rect class="goal-shape" x="430" y="135" width="20" height="15"/>
</g>
<text class="label-text" x="385" y="130">DECODE Goal</text>

<!-- Initial Velocity Vector -->
<line class="vector-arrow" x1="50" y1="290" x2="115" y2="250"></line>
<polygon class="arrowhead" points="115,250 105,245 110,255"></polygon>
<text class="variable-text" x="120" y="245">v₀</text>

<!-- Launch Angle (θ) -->
<path class="guideline" d="M 70 290 A 20 20, 0, 0, 1, 87 278"></path>
<text class="variable-text" x="95" y="280">θ</text>
<line class="guideline" x1="50" y1="290" x2="150" y2="290"></line>

<!-- Horizontal Distance (d) -->
<line class="guideline" x1="50" y1="325" x2="440" y2="325"></line>
<line class="guideline" x1="50" y1="320" x2="50" y2="330"></line>
<line class="guideline" x1="440" y1="320" x2="440" y2="330"></line>
<text class="variable-text" text-anchor="middle" x="245" y="345">d</text>
<line class="guideline" x1="440" y1="325" x2="440" y2="250"></line>

<!-- Vertical Height (h) -->
<line class="guideline" x1="490" y1="290" x2="490" y2="175"></line>
<line class="guideline" x1="485" y1="290" x2="495" y2="290"></line>
<line class="guideline" x1="485" y1="175" x2="495" y2="175"></line>
<text class="variable-text" x="510" y="238" >h</text>
</svg>