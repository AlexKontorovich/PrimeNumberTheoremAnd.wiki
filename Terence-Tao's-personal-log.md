Terence Tao's log on the [Integrated Explicit Analytic Number Theory network project](https://www.ipam.ucla.edu/news-research/special-projects/integrated-explicit-analytic-number-theory-network/), which is being hosted within the PNT+ project.  (This log is inspired by a [similar log for the Equational Theories Project](https://github.com/teorth/equational_theories/wiki/Terence-Tao's-personal-log).)

# Day 2 (Jan 16, 2026)

This project has been in development for several weeks, but was finally "officially launched" yesterday with [my blog post announcement](https://terrytao.wordpress.com/2026/01/15/the-integrated-explicit-analytic-number-theory-network/).  If I had been a bit more organized, I would have started this log earlier to document the early stages of the project.  Those stages can still be reconstructed from the discussion on the [Lean Zulip channel](https://leanprover.zulipchat.com/#narrow/channel/423402-PrimeNumberTheorem.2B), but going forward I will try to make a more organized recounting of events here.

Initially, the project started by focusing on two relatively easy "tertiary" subprojects:

- The [LCM project](https://alexkontorovich.github.io/PrimeNumberTheoremAnd/blueprint/tertiary-chapter.html#a0000000041), to show that $\mathrm{LCM}(1,\dots,n)$ is not a highly abundant number for sufficiently large $n$, and specifically for $n \geq 89683^2$.
- The [Erdos 392 project](https://alexkontorovich.github.io/PrimeNumberTheoremAnd/blueprint/tertiary-chapter.html#a0000000042), which aims to formalize a full solution to [Erdos problem #392](https://www.erdosproblems.com/392), which asserts that $n!$ can be factored into $n/2 - n/2\log n + o(n/\log n)$ pieces.

Thanks to a flood of contributions, both human and AI-generated, both projects are close to completion.  The final LCM theorem is proven, conditional on one explicit prime number theorem of Dusart (which we would eventually plan to formalize, but this has not yet even been started), and one technical multiplicative number theory calculation that has been claimed but not yet completed.  
