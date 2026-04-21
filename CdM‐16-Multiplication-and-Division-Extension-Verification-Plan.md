<html>
<body>
<!--StartFragment--><!-- obsidian -->
<h2 data-heading="1. Objectives &#x26; Scope">1. Objectives &#x26; Scope</h2>

Parameter | Description
-- | --
Operands | Two 16-bit input registers
Result | 32-bit output stored across a register pair: rl (low 16 bits), rh (high 16 bits)
Division Mapping | rl=rq = Quotient, rh=remr = Remainder
Modes | Unsigned (u), Signed (s, 2's complement)
Out of Scope | Floating-point, SIMD, cache/memory hierarchy, external interrupts


<hr>
<h2 data-heading="6. Artifacts">6. Artifacts</h2>
<ul>
<li><code>CdM-16_Test_Plan.md</code> (this document)</li>
<li><code>mul_div_test.csv</code> – Input/expected output pairs</li>
<li><code>cdm16m.circ</code> – Verified circuit file</li>
</ul><!--EndFragment-->
</body>
</html>