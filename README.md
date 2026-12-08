# Gurpreet Kukkar

MS Computer Science at USC, graduating December 2026. I work mostly in Python and C, on databases, concurrency, and performance. Looking for full-time software engineering roles starting in 2027. Based in Los Angeles, open to relocating anywhere in the US.

## Projects

**[Parallel Monte Carlo Option Pricing](https://github.com/GurpreetKukkar15/parallel-mc-option-pricing)** (C, OpenMP)
Monte Carlo pricer for European options, checked against the Black-Scholes formula. The random number generator is seeded per block of paths, so the output is bit-identical no matter how many threads run it; a 216-case test proves that. On a full 64-core CARC node it runs 60.25x faster than the serial version. Error falls as 1/sqrt(N), measured slope -0.501 against the theoretical -0.5.

**[Transaction-Safe Real-Time Bidding Platform](https://github.com/GurpreetKukkar15/Transaction-safe-bidding-platform)** (Python, FastAPI, PostgreSQL)
An auction backend built to compare three concurrency strategies on the same code: an unsafe read-check-write baseline, pessimistic locking with SELECT FOR UPDATE, and optimistic version checks with retries. Over 2M bids in 20 trials, optimistic control did about 1.9K req/s against 1.2K for locking, and cut p95 latency from 30 ms to 24 ms. 63 tests, all invariants held in every trial.

**[Trojan Fork](https://github.com/GurpreetKukkar15)** (Python, FastAPI, JavaScript)
Built with two teammates at a hackathon. It plans a student's meals for the day from real dining hall menus and walkable restaurants. Allergy, diet, budget, and distance limits are hard filters in code, not suggestions to the model. We generated a 2,000-profile test dataset and verified it with a separate checker program (zero violations); the dataset is on Kaggle.

**[AlgoVault](https://github.com/GurpreetKukkar15/AlgoVault)**
A tracker for LeetCode practice with SM-2 spaced repetition, so problems come back for review at the right time. Live: algo-vault-pi.vercel.app

**[DocLens](https://github.com/GurpreetKukkar15/DocLens)**
Ask questions across several PDFs and get answers with page-level citations, plus a synthesis of themes across documents. Live: doc-lens.vercel.app

## In progress

**[concurrent-kv-store](https://github.com/GurpreetKukkar15/concurrent-kv-store)** (C)
A TCP server in C, my learning project for socket programming and concurrency. First milestone works: the server accepts a client and completes a handshake. The key-value store itself (GET/SET/DELETE over a hash table) is the next milestone, tracked in the repo's own TODO list.

## What I use

Python, C, SQL. FastAPI and PostgreSQL for backends. Docker, Git, Linux. OpenMP for parallel work. pytest for testing.

## Contact

LinkedIn: linkedin.com/in/gurpreetkukkar15
Email: Gurpreetkukkar715@gmail.com
