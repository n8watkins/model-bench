# model-bench

A small benchmark set made from my own work: web apps, browser games and native Windows apps in Rust.
It answers one question: which Claude model, at which effort level, should I use for which job?

The tasks come from real work in my repos, and each one is picked because it should be hard for a strong model.
I re-run the set when a new model comes out.

## Status

Choosing the tasks.
Nothing has been run on a model yet.

## How it works

- Each benchmark is a folder with a frozen starting point, the exact prompt and a scorer.
- Code does the scoring wherever it can: hidden tests, builds and measurements.
- Design and game feel are scored by me with a written rubric, blind, without knowing which model made what.
- Every model gets the same task in a clean copy, with the same tools and permissions, at least three times, because one run proves little.
- Every run has a hard limit on time and on money.
- Every run records pass or fail, score, time, tokens, cost, model, effort and tool version.
- Before a task counts, a known good solution has to pass it and an empty attempt has to fail it.
- If every model passes a task, it gets harder or it gets dropped.
  If all of them fail, I check the task before I blame the models.

## What is not in this repo

The hidden tests, the scorers and the answer keys are kept out of here on purpose.
This repo is public, and a later model could learn the answers from it.

Most tasks come from public repos where the real fix is in the git history or online.
So every starting point has its history stripped, and a run cannot reach the web.

## Results

None yet.
They will be shown per task with the spread between runs, not as one overall score, and a difference that is too small to mean anything will be called that.
