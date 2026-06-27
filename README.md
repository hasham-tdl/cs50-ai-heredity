# Heredity — Bayesian Network for Genetic Inference

**Compute the probability that each person in a family carries a given gene and expresses its associated trait, using a Bayesian network over inheritance and mutation.**

## The Problem

Given a family tree with partial observations (some people's trait expression is known, some is unknown), infer the probability distribution over how many copies of a gene each person has. Gene counts depend on parents' genes and a mutation probability; trait expression depends on gene count.

## What It Does

Models gene inheritance as a Bayesian network:
- **No parents**: gene count drawn from prior probabilities (2 copies: 1%, 1 copy: 3%, 0 copies: 96%)
- **With parents**: each parent passes a gene with probability `0.5` per copy they carry; a mutation flips the inheritance with probability `0.01`
- **Trait**: probability of expressing the trait given gene count (2 copies → 65%, 1 copy → 56%, 0 copies → 1%)

Iterates over all possible gene assignments across the family, computes joint probabilities for each, and normalizes to get marginal distributions per person.

```
Harry:
  Gene:
    2: 0.0092
    1: 0.4557
    0: 0.5351
  Trait:
    True: 0.2665
    False: 0.7335
```

## My Role

Solo — implemented `joint_probability` (product of all per-person probabilities given an assignment), `update` (accumulate into running totals), and `normalize` (divide each distribution by its sum).

## Tech Stack

`Python` · `itertools.powerset` · Bayesian inference

## The Hard Part

Computing the probability that a child inherits exactly one copy: this requires summing over which parent passed the gene — (parent A passes, parent B doesn't) + (parent A doesn't, parent B passes). Each "passes" probability is `copies/2 * (1 - mutation) + (1 - copies/2) * mutation`. Getting the mutation accounting right (a gene can mutate into existence, or mutate away) was the critical detail.

## How to Run

```bash
python heredity.py data/family0.csv
python heredity.py data/family1.csv
python heredity.py data/family2.csv
```

## What I Learned

The joint probability of an entire family assignment factors into independent per-person terms only because the Bayesian network has the right conditional independence structure. Breaking the joint into a product of local factors is what makes inference tractable.

---

*CS50 AI with Python — Week 2: Uncertainty*
