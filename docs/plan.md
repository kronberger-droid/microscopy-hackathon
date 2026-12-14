# Plan

## Why this challenge

The hackathon prescribes its challenges, so the O-terminated tip cannot be the topic itself.
Challenge 3.10 asks a question that routine needs answered too: did the tip change compared with a moment ago?

- In the challenge, the reference is the earlier part of the same scan.
- After a dip into a CuOx row, the reference is the pre-dip frame.
  Feed its lines first, then the post-dip lines, and the dip is a change at a known line.
  No change means still metal, so dip again.

Labelled scans are nearly free here and scarce there, so this is the place to try things.

## What we want to know afterwards

| Question | How to answer it here | What it decides for the O tip |
|---|---|---|
| How many scans does the model need? | train on 50, 150, 500 and 5000 simulated scans | a first idea of how many dips to collect, and how long hand-made metrics have to do |
| Does attention beat a causal convolution? | swap only the part after the line encoder | which model gets the pre-dip and post-dip lines |
| Does it work on a surface it has not seen? | leave one surface type out of training | whether comparing with a reference makes it independent of the surface |
| Does simulated training help on real tips? | test on the hand-labelled H:Si tip changes of spm-transformer-rs | whether a CuOx simulation is worth building |
| How many lines until it is sure? | the challenge score | whether the rescan after a dip can stop early |

The challenge does not ask for the third and fourth, and they are worth the most to us.

What will not carry over: the trained weights, anything about O against Cu, and any claim about real tips.
The pixels here are 1 or 5 nm, the tip is purely geometric, and the O contrast is electronic and at atomic scale.

## What the model needs

Starting point: `CausalLineEncoder` in spm-transformer-rs, with a prediction after every line.

1. **Line encoder at full width.**
   A 2 nm tip is 2 pixels wide at 1 nm per pixel, so shrinking the line from 1024 to 128 pixels would erase the signal.
2. **Heights in nm, pixel size as an input, trace and retrace as two channels.**
   Scaling every line to unit variance, as the H:Si pipeline does, hides the tip radius.
3. **Outputs per line:** has the tip changed, which kind, and the tip radius.
4. **Training on simulated onsets** in place of splices.
   The supplied scans stay for the threshold and for validation.
5. **A bridge to Python**, since the scoring calls a Python detector line by line and the model is Rust.

The surface reconstruction can start from the erosion code of the challenge baseline.

## Order of work

Proposed, not agreed yet.

1. Run the challenge baseline and reproduce its validation numbers.
2. Generate simulated scans and compare them with the supplied ones.
3. Test the line encoder alone: can it tell a 2 nm tip from a 10 nm tip within a few lines?
   If not, no sequence model on top will help, and this has to be solved first.
4. Train the causal transformer and the causal convolution on the same scans.
5. Run the learning curve and the left-out surface.
6. Set the threshold, score on validation, submit the blind test.

## Open questions

- When is the hackathon, and how much has to be done there rather than before?
- Is training on our own simulated scans allowed? Ask Mohtadin Hashemi.
- Where does the blind-test package come from, and by when is the submission due?
- Does the code live here with spm-transformer-rs as a dependency, or on a branch there?
- Who else is on the team?
