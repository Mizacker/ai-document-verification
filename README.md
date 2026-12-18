# AI Document Verification

**Claude reads a proof-of-address document, scores how sure it is, and auto-verifies clear matches. Everything else goes to a person.**

![Status](https://img.shields.io/badge/status-live,_public_launch_Dec_2026-2ea44f)
![Claude](https://img.shields.io/badge/Claude-vision-D97757?logo=anthropic&logoColor=white)
![Make.com](https://img.shields.io/badge/Make.com-router-6D00CC?logo=make&logoColor=white)

Built for [Neighborhood Value Plus](https://neighborhoodvalueplus.com), where membership depends on the neighborhood a person lives in.

## At a glance

| Verified automatically | Sent to a person | Time per check |
|---|---|---|
| **99.7%** | **0.3%** | **4 to 10 seconds** |

*Measured on test sign-ups before the public launch in December 2026.*

## The problem

Neighborhood Value Plus services are for people who live in a given neighborhood, so new members upload a proof of address, such as a utility bill. Checking every document by hand is slow, and it delays people who are plainly eligible.

## The solution

1. A new member uploads a proof-of-address document during sign-up.
2. Claude reads it and returns structured JSON: name, address, document type, a **confidence** rating, a short **reason**, and whether it **matches** what the member entered.
3. A router picks the next step:
   - **Verified:** a clear, high-confidence match is approved right away.
   - **Manual review:** anything unclear, low-confidence or not matching goes to a person on the Neighborhood Value Plus team.

## Architecture

```mermaid
flowchart LR
    A["Member uploads<br/>proof of address"] --> B["Make.com scenario"]
    B --> C["Claude vision reads<br/>the document"]
    C --> D["JSON: name, address,<br/>type, confidence, reason, match"]
    D --> E{"Router"}
    E -->|match and high confidence| F["Verified"]
    E -->|anything else| G["Manual review<br/>by a person"]
    F --> H["Member record and<br/>verification log updated together"]
    G --> H
```

## Engineering decisions

| Decision | Why |
|---|---|
| Structured JSON with fixed fields | Make.com can route on the result without guessing. |
| Confidence score plus a written reason | Reviewers see why a document was flagged, so manual review goes faster. |
| AI can approve, but never reject | A person makes every hard call, so no one is turned away by a model. |
| Member record and log written together | Fixed an early bug where the two could disagree. |

## Privacy

Documents and extracted details stay inside Neighborhood Value Plus systems. This repository holds no real documents, names or addresses.

## Next steps

- Measure the auto-verify rate and the share of AI approvals a person would have overturned.
- Publish a test set of sample (fake) documents with expected results.

## What's in this repository

- `README.md`: this case study
