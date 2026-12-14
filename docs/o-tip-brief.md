# Automated O-terminated Cu tips: brief for expert talks

**End goal:** an unattended routine that turns a blunt Cu tip into a sharp, symmetric, single-O-terminated tip on Cu(110) with CuOx stripes.

This is our own problem, not the challenge we enter ([plan.md](plan.md)).
The people at the hackathon can still answer the questions below.

The routine is planned in rusty-tip, in [o-tip-pickup.md](https://github.com/kronberger-droid/rusty-tip/blob/main/docs/plans/o-tip-pickup.md) and [image-checks.md](https://github.com/kronberger-droid/rusty-tip/blob/main/docs/plans/image-checks.md).
The diagram and table here are a copy from 2026-12-14, so that this page can be read on its own.

## The routine

Green: exists in rusty-tip.
Amber: building blocks exist, not wired.
Red: does not exist yet.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Conditioning

    Conditioning: Conditioning<br/>Δf sharp + stable
    Conditioning --> FindRows: sharp
    Conditioning --> Cleanup: budget spent,<br/>error

    FindRows: FindRows<br/>overview scan,<br/>find bands
    FindRows --> Dip: band found
    FindRows --> FindRows: none,<br/>move to new area

    Dip: Dip<br/>Tip Shaper into a row
    Dip --> Image: Δf shift<br/>out of range
    Dip --> Dip: Δf shift<br/>in range & dip deeper

    Image: Image<br/>move off dip point,<br/>rescan frame
    Image --> Classify: mean Δf in range
    Image --> Conditioning: mean Δf out of range
    Image --> Image: no CuOx row,<br/>rescan

    Classify: Classify<br/>termination + symmetry
    Classify --> Fingerprint: O-terminated
    Classify --> Dip: metal

    Fingerprint: Fingerprint
    Fingerprint --> [*]: real run,<br/>good fingerprint
    Fingerprint --> Conditioning: real run,<br/>bad fingerprint
    Fingerprint --> [*]: test run,<br/>fingerprint saved

    Cleanup: Cleanup
    Cleanup --> [*]

    classDef done fill:#d4edda,stroke:#2e7d32
    classDef partial fill:#fff3cd,stroke:#b8860b
    classDef missing fill:#f8d7da,stroke:#b71c1c
    class Conditioning,Cleanup done
    class FindRows,Dip,Image partial
    class Classify,Fingerprint missing
```

| Step | Exists | Missing |
|---|---|---|
| Conditioning | full routine, Δf only | |
| FindRows | `scan_frame_data_grab`, `CuoxRowDetector` (offline only) | pixel → tip position, choice of dip point |
| Dip | `tip_shaper` / `TipShape` action | a pickup preset (depth, bias, timing) |
| Image | scan handles | a scan-and-analyze step in a routine |
| Classify | termination: the signal is known, Cu tip images the bands featureless, O tip as a checkerboard; shape is left to the fingerprint | a score or model that says whether a fingerprint is worth taking |
| Fingerprint | nothing | what the fingerprint is, a reference, a threshold |

Classify only decides whether a fingerprint is worth taking.
The fingerprint decides whether the tip is good, and its verdict becomes the label of the image.
What counts as a good fingerprint is for the experts to say.

## Questions for AFM experts

These are the decisions that do not come from code.
The answers pick the options in [image-checks.md](https://github.com/kronberger-droid/rusty-tip/blob/main/docs/plans/image-checks.md).

**The pickup**

1. Dip into the added row or next to it?
   How deep, at what bias, how fast?
   Is there a recipe you trust, and how often does it work?
2. Does the dip reshape the apex anyway?
   If so, is conditioning first worth the time, or only a rough pre-sharpening?
3. What goes wrong typically: nothing picked up, a Cu cluster, several O, a tip crash?
   How do you recognise each?

**Recognising the O termination**

4. Which channel and mode show it most reliably: STM current, Δf in constant height, or a Δf(z) spectrum over a known site?
5. Is the contrast change on the oxide rows (featureless to checkerboard) a safe criterion on its own, or does a changed metal tip give false positives?
6. Is there a Δf or current step at the moment of pickup worth logging?

**What a good tip is**

7. What do you check by eye before you accept an O tip?
   Which features tell you double, tilted, blunt?
8. Is one reference image of a good tip enough, or do good tips vary so much that we need several?
9. Is there a quick force-spectroscopy test (e.g. Δf(z) over Cu and over O) that separates good from bad more clearly than an image?

**Data and labels**

10. Are there archived frames (`.sxm`) from past CuOx tip preparations, ideally with a note of what the tip was?
    That would be the first training set.
11. Would you label frames in the hackathon, and with which labels?
    A proposal: termination *Cu / O / other / changed*; shape *good / double / blunt / tilted / cluster / unstable*.
12. How long may one check take?
    This sets the frame size and whether a line-wise early decision matters.

