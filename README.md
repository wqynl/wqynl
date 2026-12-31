# Hi, I'm wqynl

I build free, calculator-heavy tools for students and pet owners. Everything runs in the browser — no accounts, no tracking beyond basic analytics, no paywalls.

## What I'm working on

**[FinalSolver](https://finalsolver.com)** — grade and GPA calculators for US high school and college students. 280 pages, including official grading scales for 129 universities, each one checked against the school's own registrar or catalog page.

**[grade-calculators](https://github.com/wqynl/grade-calculators)** — the math engine behind FinalSolver, open-sourced. 30 pure functions covering final-exam scoring, weighted gradebooks, cumulative GPA, and letter/scale conversion. Zero dependencies, MIT.

**[PawRation](https://pawration.com)** — feeding calculators and breed guides for dog owners, built on a database of 1,675 commercial diets.

**[pet-feeding-math](https://github.com/wqynl/pet-feeding-math)** — the feeding engine behind PawRation, open-sourced. WSAVA energy math for dogs and cats with the edge cases handled (size-dependent adult and senior thresholds, puppies stay puppies, weight loss from ideal weight), plus crate sizing. 29 pure functions, 74 tests, MIT.

## How I build

- Static sites on Cloudflare, static data in TypeScript files — no servers to run or patch
- Every formula has known-answer tests before it ships
- School and product data gets verified against primary sources, with the check date printed on the page

## Get in touch

Found a wrong number on one of my sites? That's the most useful thing you can tell me — email hello@finalsolver.com and I'll fix it.
