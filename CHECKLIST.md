# Open work – fs-module-lot

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Leaf for drawn lots, words and settings with floors · Yes, no and open answers; forms and words for the vote page; settings floors checked on store
- [ ] 21.12. Maximum candidates for a lot draw · Capped at the number of candidates; chance is not offered for ties
- [ ] 21.12. CH-4: lot record, commands and security · fs-module-lot, kind Lot: record in typed tables, commands pledge, contribute, seal, reveal, run, refuse, verify; sender from the connection; AI seats refused; secrets never in the shared store (security)
- [ ] 21.12. CH-5: lot leaf, forms and sentences · fs-module-lot: leaf "lot drawn", forms and sentences the person sees, settings keys with floors; source is data of the decision kind, fixed at creation (default beacon, an offline group sets contributions), no fall-back: offline with beacon the lot waits
- [ ] 21.12. Chance-source objects (lot ordering): repos fs-lib-chance, fs-lib-drand and fs-module-lot created; probe CH-0 for drand verify on Windows still open; use the drand crate 0.6.0 comparison · open (started) (moved here from fs-lib-chance, 25.12.)
- [ ] 21.12. CH-0 research for the chance source · drand-verify 0.6.2 builds for Linux, Windows and wasm32, quicknet vector and licences green; open: Windows target, secret store and HTTP fetch; compare the drand crate 0.6.0 before CH-3; the build helper breaks wasm32 links (BUILD_NO_LLD=1 workaround) (started) (moved here from the leftover branch cards-in-r2b of fs-lib-chance, 25.12.)
- [ ] 21.12. CH-1: value types, trait ChanceSource (security) · fs-lib-chance: value types, the single place of all hash encodings, trait ChanceSource, registry sources(), pure verify (security) (moved here from fs-lib-chance, 25.12.)
- [ ] 21.12. CH-2: source objects contributions and organiser · fs-lib-chance: source objects contributions and organiser (local, offline) (security) (moved here from fs-lib-chance, 25.12.)
- [ ] 21.12. CH-3: source object beacon from drand · fs-lib-drand: source object beacon (adapter around drand-verify): round from the close time, check against the pinned chain, port RoundFetch (security) (moved here from fs-lib-drand, 25.12.)
