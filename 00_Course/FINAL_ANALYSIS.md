# CMPUT 272 Final — Analysis (2026-12-12, Muse)

Final: Monday Dec 14, 2026, 1:00 PM start (plan for 1:00), 3 hours, 15 question pages, aids: none, no calculator, student ID. Room: verify on BearTracks.

## The blueprint is on the cover sheet (posted Dec 7)
Source: `05_Final_Exam/F26_final_coversheet.pdf`. Total **105 marks + 2 bonus**.

| Q | Topic | Marks |
|---|---|---|
| Bonus #0 | Bonus | 2 |
| #1 | Circuits and numbers | 3 |
| #2 | Logic | 6 |
| #3 | Logic | 6 |
| #4 | Logic | 12 |
| #5 | Divisibility | 10 |
| #6 | Induction | 8 |
| #7 | Induction | 10 |
| #8 | Sets | 10 |
| #9 | Functions | 10 |
| #10 | Relations | 10 |
| #11 | Counting | 10 |
| #12 | Counting | 10 |

Weights: Logic 24, Counting 20, Induction 18, Divisibility 10, Sets 10, Functions 10, Relations 10, Circuits/numbers 3. That is the whole course, one question per topic block — cumulative, as the policy page states ("everything discussed in the course").

## Professor statements that matter
1. Review file (`05_Final_Exam/review2026.pdf`, last review class): **"Something in this file will appear on your final."** The file works exactly five things:
   - Relations on binary strings (s G t iff #0s in s > #0s in t): not reflexive, not symmetric, antisymmetric, transitive. Plus symmetric vs antisymmetric definitions.
   - Induction divisibility: prove 6·7^n − 2·3^n is divisible by 4 for n ≥ 1.
   - Counting/probability: 6 employees, married couple, probability of nonadjacent seats = 2/3 (complement: 1 − 2·5!/6!).
   - Logic validity: formal proof with rules of inference (5 premises ⊢ u), and an invalid argument killed by counterexample (a→b, b→c ∴ a∨b fails at a=b=F).
   - Counting codes/permutations: multiplication principle (4·3·4·4=192), restricted digits (48), 10P4 = 5040.
   Expect at least one of these, likely near-verbatim, inside Logic / Induction / Relations / Counting.
2. Policy page: quizzes are "a couple of exact same questions" from the posted practice sets; practice page: "Quizzes will be selected from these questions." Tests/final: closed book, formula sheet provided and posted a week before. So seminar/quiz/worksheet difficulty is the right calibration — friends are correct on that — and Epp exercise style is the question style.
3. Dec 7 announcement: final cover + formula sheet posted. Formula sheet (`05_Final_Exam/F26_final_formulasheet.pdf`) gives only: logical equivalences (Epp 2.1), rules of inference, set identity laws (6.2.2), Boolean algebra properties (6.4.1), counting formulas C(n,r) and P(n,r). No probability, induction, or divisibility formulas — those methods must be in your head.

## What each question most likely looks like (from Test 1/Test 2 samples + Extra exercises)
- #1 Circuits and numbers (3): small. Logic circuit / binary / number systems (Epp 2.4–2.5). Grab-and-go marks.
- #2–#4 Logic (6+6+12): truth table / equivalence (XOR-style, Test 1 sample Q0), contrapositive/converse traps, predicate translation + quantifier negation, and the big one: formal validity proof with rule + line numbers, plus an invalid argument with counterexample (Extra Q1, review file). #4 at 12 marks is probably two arguments.
- #5 Divisibility (10): direct proof / counterexample with divisibility, quotient-remainder, gcd/mod arithmetic (Epp Ch 4, 8.4 material). State definitions, use "d | n means n = d·m".
- #6–#7 Induction (8+10): one sum/recurrence induction, one divisibility or strong induction (postage-stamps style, Test 2 sample Q1–4; review divisibility proof). Write P(n), base, IH, inductive step formally every time.
- #8 Sets (10): true/false with proof or counterexample, set identities / symmetric difference (Test 2 sample Q5). Formula sheet laws are given — cite them.
- #9 Functions (10): one-to-one / onto proofs or counterexamples, composition, inverse (Extra Q8, Q12, Q15; Test 2 sample Q11–12).
- #10 Relations (10): reflexive/symmetric/antisymmetric/transitive checks, equivalence relation + partition, partial order (Extra Q9–11, Q14, Q16–17; review binary-strings relation).
- #11–#12 Counting (10+10): multiplication principle, permutations/combinations, pigeonhole, probability as counting ratio (Extra Q18–22, Q27–29; review seats + codes). One is probably pure counting, one probability/pigeonhole.

## One-night triage (Sat night; sleep Sunday night)
1. Logic formal proofs + counterexamples (24 marks, review file gives two away).
2. Induction templates: sum, recurrence, divisibility (18 marks).
3. Counting + probability templates: adjacent/nonadjacent, codes, pigeonhole (20 marks).
4. Relations property checks + equivalence/partition (10) and Sets true/false (10) — fast, formula sheet helps.
5. Functions 1-1/onto (10), Divisibility direct proof (10), Circuits/numbers (3) last.
Drill from: review2026 first, then Extra-exercise, then Test 2 sample, then Test 1 sample. Timed, written, formal presentation.
