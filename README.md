# Digital Logic Circuit — Cost-Driven Gate Selection

A three-input combinational logic circuit, minimised with K-maps and then implemented using the **cheapest available IC combination** rather than the most obvious one. Five realisation strategies were costed against real local IC prices; the selected design costs 1.85 JD against 3.50 JD for the worst case — a 47% saving on component cost for identical logic.

Course: ME 320 — Fundamentals of Electronics and Digital Logic, JUST.

![Circuit under test](media/circuit-test.jpg)

## The problem

Three inputs (A, B, C) drive three outputs (G1, G2, R):

| A | B | C | G1 | G2 | R |
|---|---|---|----|----|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 |

## Minimisation

K-map reduction gives:

```
G1 = A + (B · C)
G2 = A · B
R  = A · (C + B̄)
```

## Cost-driven realisation

The same Boolean expressions can be built from different gate families. Each family costs a different amount per IC package, and each realisation needs a different mix of packages — so the cheapest circuit is not necessarily the one with the fewest gates.

All five options were costed against local IC prices:

| Realisation | NOT | AND | NAND | OR | NOR | Packages | Cost (JD) |
|---|---|---|---|---|---|---|---|
| All AND | 1 | 2 | 0 | 0 | 0 | 3 | 1.95 |
| **AND & NAND** | **1** | **1** | **1** | **0** | **0** | **3** | **1.85** |
| All OR | 2 | 0 | 0 | 2 | 0 | 4 | 3.50 |
| OR & NOR | 1 | 0 | 0 | 1 | 1 | 3 | 2.75 |
| Mixed | 1 | 1 | 0 | 1 | 0 | 3 | 2.35 |

IC unit prices: NOT 0.75 · AND 0.60 · NAND 0.50 · OR 1.00 · NOR 1.00 JD

**Selected: AND & NAND at 1.85 JD.** Note that three of the five options need the same package count — package count alone would not have distinguished them. Only costing each family individually surfaces the cheapest build.

ICs used: Quad AND 7408 · Quad NAND 7400 · Hex NOT 7404

## Hardware implementation

The optimised circuit was built on breadboard and tested against the truth table: each input combination set on the switches, each output verified on its LED.

https://github.com/hudhayfah2003/digital-logic-cost-optimization/raw/main/media/circuit-demo.mp4

Measured behaviour matched the theoretical design across all eight input states.

## Files

- `report/ME320-digital-final-report.pdf` — full report: truth table, K-maps, realisation cases, cost analysis, circuit diagram
- `media/circuit-demo.mp4` — the circuit under test

## Team and contribution

This was a three-person course project (ME 320, Fall 2023/2024).

My contribution: problem formulation, logic minimisation, the IC cost-comparison analysis across the five realisation strategies, and the physical breadboard implementation and testing.

---

**Author:** Huthaifa Foudeh — Mechanical Engineering, JUST
