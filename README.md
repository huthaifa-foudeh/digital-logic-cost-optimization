# Cookie Vending Machine Controller — Cost-Driven Gate Selection

A combinational logic controller for a coin-operated vending machine, minimised with K-maps and then implemented using the **cheapest available IC combination** rather than the most obvious one.

Five realisation strategies were costed against real local IC prices. The selected design costs **1.85 JD against 3.50 JD for the worst case** — a 47% saving on component cost for logic that behaves identically.

Course: ME 320 — Fundamentals of Electronics and Digital Logic, JUST.

![Circuit under test](media/circuit-test.jpg)

## The problem

A vending machine sells cookies at 0.75 JD each and accepts three coin denominations: 0.25, 0.50 and 1.00 JD. Three switches represent which coins have been inserted.

The machine must drive three indicators:

- Two **green** LEDs showing how many cookies the customer can buy (maximum two)
- One **red** LED signalling that change is owed

If the inserted total does not reach 0.75 JD, nothing lights: no cookie, no change.

### Variables

| Signal | Meaning |
|---|---|
| A | 1.00 JD inserted |
| B | 0.50 JD inserted |
| C | 0.25 JD inserted |
| G1 | First green LED — one cookie |
| G2 | Second green LED — two cookies |
| R | Red LED — change owed |

### Truth table

| A | B | C | Total (JD) | G1 | G2 | R |
|---|---|---|---|----|----|---|
| 0 | 0 | 0 | 0.00 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0.25 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0.50 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0.75 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1.00 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1.25 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1.50 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1.75 | 1 | 1 | 1 |

Note the two exact-payment rows: 0.75 JD buys one cookie with nothing owed back, and 1.50 JD buys two — the only inputs where a cookie is dispensed and the red LED stays off.

## Minimisation

K-map reduction of each output gives:

```
G1 = A + (B · C)
G2 = A · B
R  = A · (C + B̄)
```

## Cost-driven realisation

The same Boolean expressions can be built from different gate families, and each family costs a different amount per IC package. Because a package holds several gates, the cheapest circuit is not necessarily the one using the fewest gates — it is the one needing the cheapest *mix of packages*.

All five options were costed against local IC prices:

| Realisation | NOT | AND | NAND | OR | NOR | Packages | Cost (JD) |
|---|---|---|---|---|---|---|---|
| All AND | 1 | 2 | 0 | 0 | 0 | 3 | 1.95 |
| **AND & NAND** | **1** | **1** | **1** | **0** | **0** | **3** | **1.85** |
| All OR | 2 | 0 | 0 | 2 | 0 | 4 | 3.50 |
| OR & NOR | 1 | 0 | 0 | 1 | 1 | 3 | 2.75 |
| Mixed | 1 | 1 | 0 | 1 | 0 | 3 | 2.35 |

IC unit prices: NOT 0.75 · AND 0.60 · NAND 0.50 · OR 1.00 · NOR 1.00 JD

**Selected: AND & NAND at 1.85 JD.**

The useful result here is that **three of the five options need the same package count**. Counting packages alone would not have separated them — 1.85, 2.35 and 2.75 JD all sit at three packages. Only costing each gate family individually surfaces the cheapest build, and the gap between the best and worst option is nearly double.

ICs used: Quad AND 7408 · Quad NAND 7400 · Hex NOT 7404

## Hardware implementation

The optimised circuit was built on breadboard and tested against the truth table: each coin combination set on the input switches, each output verified on its LED.

https://github.com/huthaifa-foudeh/digital-logic-cost-optimization/raw/main/media/circuit-demo.mp4

Measured behaviour matched the theoretical design across all eight input states.

## Files

- `report/ME320-digital-final-report.pdf` — full report: problem statement, quasi-logic derivation, truth table, K-maps, realisation cases, cost analysis, circuit diagram
- `media/circuit-demo.mp4` — the circuit under test

## Team and contribution

This was a three-person course project (ME 320, Fall 2023/2024).

My contribution: logic derivation and K-map minimisation, the IC cost-comparison analysis across the five realisation strategies, and the physical breadboard implementation and testing.

---

**Author:** Huthaifa Foudeh — Mechanical Engineering, JUST
