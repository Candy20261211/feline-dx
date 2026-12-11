# Feline Differential Diagnosis

A specialized AI agent (Track 1 — Specialized AI Agents) for **Agent Stack 48**.

Not "is the cat sick or healthy." It rules out **look-alike conditions** that present
with overlapping symptoms — because similar conditions often need *opposite* treatments,
and picking the wrong one makes the cat worse.

## The rule-out chains

| Presenting sign | Rule-out |
|---|---|
| Mouth ulcers, drooling, won't eat | Calicivirus **vs.** Stomatitis |
| Jaundice, lethargic, not eating | Hemotropic Mycoplasma **vs.** Triaditis |
| Sudden collapse, swollen belly, pale gums | Hepatic Amyloidosis **vs.** Hemoperitoneum |
| Swollen belly (ascites) | 3-way triage: bloody / exudate / transudate |
| White stool | Multi-cause rule-out (biliary, diet, EPI, parasites) |

## How it works

1. **Step 1** — pick the main presenting sign.
2. **Step 2** — answer one differential question (e.g. "jaundiced or not?").
3. The agent narrows to the most likely condition and gives next steps.

Each chain ends with an explicit, one-question branch — the same fork a clinician faces
when two conditions look alike. It is a decision aid, not a diagnosis engine.

## Run it

Open `index.html` in any browser. No build step, no dependencies, no backend.

## Disclaimer

**AI-assisted reference only — final diagnosis by a veterinarian.**
Look-alike conditions use different (even opposite) treatments; the wrong choice makes
it worse. Bring these clues to your vet.

## References

Differential points follow current feline practice guidelines:

- **AAHA / AAFP** — Feline Life Stage Guidelines
- **ISFM** — consensus guidelines (FIP, triaditis, FCV / stomatitis)
- **WSAVA** — vaccination guidelines
- **Feline internal-medicine references** — hepatic amyloidosis, hemotropic mycoplasma

---

**Lynx Team**
