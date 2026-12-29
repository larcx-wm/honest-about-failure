# What was found: Honest about failure

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Only inside big companies.

## Signs anyone wants it
Research demand is strong: MiraBench (https://arxiv.org/abs/2605.29360), WorldTruth (https://arxiv.org/abs/2612.11851) and WorldFailBench (https://arxiv.org/abs/2610.33565) all measure this fault. One Robot sells world models for finding where robot policies fail (https://www.onerobot.io/), which depends on failures being shown. No buyer asking for the repair itself was found. The direction of the error is also disputed: a study of 419 real trials found almost all errors were real successes shown as failures (https://arxiv.org/abs/2612.26425).

## Who might pay
Companies selling world-model testing for robots, such as One Robot, Fern or Runway, and driving teams. They would more likely copy the published recipe than buy it.

## What the second check changed
The first answer is right that nobody sells this, and its four 'same' papers check out from their abstracts. It is wrong on its first missing part, that every working repair is fine-tuning on failures. StressDream (Carnegie Mellon and NVIDIA) pushes an unchanged world model towards plausible failures while it runs. DreamTrue and HF-WM train with a score for physical plausibility instead of recorded failure videos. The status moves from papers_only to only_in_house because AgiBot's GE-Sim 2.0 is a released company model trained on both outcomes, and several fixes have company authors.

## Closest matches
- [StressDream](https://arxiv.org/abs/2606.00267) (paper, same): Steers existing driving and robot-arm video world models towards plausible bad outcomes described in text, such as task failures, by adjusting the starting noise and not retraining the world model; the paper says it catches more failures than random generation but takes about 30 minutes per steered clip in its driving setup.
- [DreamTrue](https://arxiv.org/abs/2610.12468) (paper, same): From authors at the Chinese Academy of Sciences and Alibaba's Amap: changes recorded robot actions, generates the likely results and trains on a learned defect score, without collecting new failed runs; human-judged interaction defects fell from 48.12% to 6.25%.
- [HF-WM (Beyond Successful Robot Demonstrations)](https://arxiv.org/abs/2610.13522) (paper, same): Teaches a robot world model how failures look by disturbing successful actions and rewarding physically plausible results, with no matching failure videos needed.
- [AgiBot GE-Sim 2.0](https://github.com/AgibotTech/GE-Sim-V2) (in house, near): AgiBot's robot world model, with code and weights released under Apache-2.0 and updated in October 2026; its paper (arXiv 2605.27491) says the training data covers successful and failed runs, and the code page shows a weaker robot policy missing a grasp and dropping an object.
- [ProWorld](https://arxiv.org/abs/2610.15294) (paper, same): Adds simulated failed interactions to training so that missed grasps no longer turn into successful lifts, and reports a 0.95 correlation with real success rates; one author did the work as an intern at Meituan.
- [NVIDIA FailureGen](https://arxiv.org/abs/2611.22367) (paper, near): Tunes a Cosmos world model on successful and failed real runs, then uses it to make new failure videos; the aim is training failure detectors, not repairing the world model.
- [CureWM (World Models Dream of Success)](https://arxiv.org/abs/2610.09134) (paper, same): Takes released robot world models, changes the actions in successful recordings, runs them to see what really fails, and fine-tunes on the results; success-like predictions on failures drop from 80% to 30-43% in simulation and from 90% to 33% on a real arm, with public code.
- [WorldReforge (Beyond the Happy Path)](https://arxiv.org/abs/2611.33925) (paper, same): Teaches robot world models what happens when a grasp goes wrong, using 62,000 simulated trajectories of pushes, slips and failed pickups; it cuts object-motion error by 28.2%, and the abstract says code, data and models are available.
- [AD-R1 (Impartial World Model)](https://arxiv.org/abs/2511.20325) (paper, same): Names the same happy-ending bias in driving world models, trains it out with made-up but plausible collisions and off-road events, then uses the corrected model as a critic to make a driving model safer.
- [FACT (Failure-Aware Causal Training)](https://arxiv.org/abs/2608.10232) (paper, same): Trains a combined world-and-action robot model on failed attempts as well as successes, and reports fewer falsely successful futures when the actions are bad.
- [Wayve GAIA-3](https://wayve.ai/thinking/gaia-3/) (in house, near): Wayve's driving world model re-drives a real recording with a changed car path so that it ends in a collision, for safety testing; the page describes staged collisions, not a fix for happy-ending bias.
- [Causal Physics Steering in Video World Models](https://arxiv.org/abs/2605.24322) (paper, loose): Changes a video model's judgement of what is physically plausible by adding a direction to its internal signals at run time, with no retraining; it changes judgements on a test set, not generated robot failures.

## Turned out not to match
- The claim that every working repair is fine-tuning on failures is wrong: StressDream steers at run time, and DreamTrue and HF-WM use reward scores without paired failure videos.
- Wayve GAIA-3 is not evidence of this repair; the first answer itself says the page only describes staged collisions.
- Causal Physics Steering changes a model's plausibility judgements, not generated failures, by the first answer's own description. Its page was not reopened.

## World model companies whose pages mention it
- [Embo](https://embo.com/dream) (does it in house): It says Cortex generates near misses, failures and rare 'what if' outcomes when the actions call for them, because practising in imagination needs good and bad actions told apart; this is a claimed ability of its own model, shown in videos without scores, not an edit offered for other people's models.
- [Inverse Matrix Technology (Physis)](https://physis.inc/) (does it in house): In its June 2026 news item it claims Physis-v0.1 predicts clearly different results for actions near the line between success and failure and avoids over-hopeful grasps; no figures are given in the text read.
- [Daxiao Robotics (大晓机器人, ACE Robotics)](https://kairos-agi.github.io/kairos32_website) (does it in house): It trained its action-driven world model with rewards to reproduce failures as well as successes, and reports first place among eight models at predicting how, when and under what conditions robot attempts fail.
- [Wayve](https://wayve.ai/thinking/gaia-4/) (does it in house): It says an unconstrained GAIA can imagine a forgiving future where the oncoming car simply is not there, so it trained the model to keep other road users as recorded; the earlier GAIA-3 page shows collisions generated when the car's path should cause them.
- [PsiBot (灵初智能)](https://www.psibot.ai/en/from-human-skill-to-robotic-mastery-en/) (does it in house): Those failed attempts are there so that the world model can show what happens when an action goes wrong, which a model trained only on successes cannot; this is done by training, not by editing a finished model.

## LLM companies it came from
decuff, Abliteration.ai
