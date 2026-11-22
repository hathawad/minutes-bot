# OCPC Next Steps: November 22, 2026

## 1. Publish the 11-15-2026 minutes (do on the M5)

- [x] Pull minutes-bot on the M5.
- [x] Make a clean copy of `2026-11-15/minutes/Diaconate Meeting Minutes - 11-15-2026 (draft).md`: drop the "Draft" banner at the top and the "Review notes for Doug" section at the bottom.
- [x] Jim Tunnessen confirmed present (Doug, 2026-11-22).
- [x] Find the minutes folder in personal Google Drive: "2026 Deacon Meeting Minutes" (https://drive.google.com/drive/folders/1qR5oTxuvSHrfaWimoEnW2DPXwGDdZoA8).
- [x] Published 2026-11-22 via Chrome: https://docs.google.com/document/d/1kAuiuVw_s5CHEZqdzrjWr0eJiFDyCcfofprjfzOvEi0/edit (0.5" side / 0.25" top-bottom margins). The uploaded .docx source also sits in the folder. Original plan: publish as a Google Doc into that folder (`/gdrive` with `--folder <id>` if M5 has credentials, otherwise upload a .docx via Chrome). Add the folder ID to the `/gdrive` skill's folder list.
- [x] Sent to Adam Gaschott and Mike Tuñez for review (2026-11-22, from doughathaway@gmail.com).

## 2. Next meeting: approvals carried over

The 11-15 meeting had no quorum (12 of 29; need 15), so nothing was approved.

- [ ] Put approval of the **October 18** minutes on the next agenda (deferred on 11-15).
- [ ] Put approval of the **November 15** minutes on the same agenda.

## 3. Open items to listen for at the next meeting

- Christmas concert recap (December 5): parking, shifts, walk-up tickets, golf carts.
- Spanish-language congregation: invited to the concerts? Planning for the spring picnic.
- Mercy Ministry: formal process for outside requests (with the evangelism committee).
- Carryover from 10-18 not discussed on 11-15: resource directory copies, usher name tags, parking lot nail sweep, Budget Committee additions, CarePortal Christmas gift cards, hurricane-list house calls.
- Event tent rental for the spring picnic.

## 4. Tooling

- [ ] Review and merge [hathawad/plaud#1](https://github.com/hathawad/plaud/pull/1) (`/pull-meeting` skill). It worked live on 11-15 (six chunks).
- [ ] Before the next meeting: `plaud login` on whichever laptop records (the token expires every 1 to 2 weeks), and turn on auto-transcribe in the Plaud app so chunks land without a manual step.
- [ ] Optional: `ingest-transcripts.sh` recreates an empty `transcripts/plaud/` folder on every run; harmless, but could skip it when there's no Plaud device.
