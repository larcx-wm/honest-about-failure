# Honest about failure

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Edit a world model so it stops imagining success and shows crashes and drops when the actions should cause them.

## Has anyone done it?
Only inside big companies. Yes, it is being done in research and inside big companies: AgiBot openly releases a robot world model trained on failed as well as successful runs, and people at NVIDIA, Alibaba's Amap and Meituan have co-written published fixes, but no company was found selling the repair.

## What is still missing
No repair is shown to be complete: CureWM still leaves 30-43% of failures looking like successes, and WorldFailBench finds substantial gaps in how seven world models show failures. No seller was found, either of the repair or of ready-made failure recordings. The size and direction of the error are disputed: a study of 419 real trials found almost all errors were real successes shown as failures. One Robot's and Fern's opened pages do not mention this bias, so whether they fix it privately is unknown.

## The simplest thing people would do instead
Fine-tune the world model on recorded or simulated failures, or test crashes in a physics simulator.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
