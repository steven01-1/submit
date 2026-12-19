# CS253 Project 2 — Submission Layout

## partA/ — Project 2A: Pixel Transport (40 pts)

| File | Notes |
| --- | --- |
| `stego.png` | Carrier image with embedded packet (SHA-256 `08a3ac7a…81c7f7`) |
| `normalized.png` | Normalized Project 1 image |
| `description.txt` | Exact normalized payload bytes (447 B) |
| `normalization.json` | Source/normalized hash receipt + policy |
| `task1-source.zip` | Normalizer, encoder, decoder, tests, requirements, README |

## partB/ — Project 2B: Video Provenance (60 pts)

| File | Notes |
| --- | --- |
| `report.pdf` | 8 pages incl. references (6–8 page body) |
| `task2-source.zip` | Code, requirements, demo config + public key. **No secret key** (regenerate per `demo/README.md`) |
| `results.csv` | 90 rows: 10 clips × E1–E6, timings/memory/cost |
| `media/clips.json` | Benchmark registry: SHA-256 + acquisition history per clip |
| `media/baseline/` | 10 unmarked reference clips (matched working settings) |
| `media/marked/` | 10 marked clips + `KOS-PV-full_marked.mp4` (playable full PV, 1080p) + its verify JSON |
| `media/transformed/` | 40 transformed clips (4 transforms × 10 clips) |
| `media/attacks/` | 30 attack outputs (labelflip / selfsign / transplant) |
| `media/review/` | Side-by-side frames + 10× difference heat maps |
| `media/SUBMISSION-MEDIA.md` | Full media manifest |

If the submission system rejects the size of `media/marked/KOS-PV-full_marked.mp4`
(36.6 MB), deliver it via the course-approved link and put the link + its
SHA-256 in the report, per the assignment's size-limit clause.

No live credentials or Project 1 tickets are included anywhere in this tree.
