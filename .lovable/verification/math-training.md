# Source and verification
Source: GitHub faisalshalahi305-gif/project-8d1fd440-ada2-4db3-aac8-3685a87ce785, main revision 07e2a0aa1e165107ca46c5574489d253bc8a7ccb.

The source app and design were copied; repository metadata, source credentials and generated migration/type files were not copied over the destination project. Lovable Cloud owns this instance's generated configuration and schema. Bundled 187 rules and ten original exam ranges were restored. No historical private attempts, favorites or identities were present in the repository.

## Checks
- Original bun run test: reproduced 39/40 passing; rule 141 generated a truncated `√(` mathematical island.
- Final bun run test: 49/49 passing across 8 files, original tests unchanged except added regression cases in math test files.
- Stress check: 100 generated questions per rule (18,700), all question/expression/option/solution islands parse; no fraction fallback found.
- Playwright: actual generated root with Arabic prose, saved answer, completed result, original solution and favorite.
- Playwright: six real questions from rules 70,83,96,103,120,160; fractions, comparisons, powers and nested roots verified on quiz and results at 1280x1800 and 390x844.
- Playwright: all content routes (home, rules, custom, exam, quiz, results, history, favorites), no page overflow or KaTeX errors in checked screens.
- Screenshot review caught conditional comparison deleting س and ص from its condition; fixed and rechecked with regression coverage.
- Playwright: exam settings save and reload; second anonymous session cannot read first session's attempt.
- Database: 187 rules, numbers 1 through 187. Four temporary test attempts removed and test settings restored. Favorites removed through the app.
- Latest platform build: build OK. Database advisor warnings are anonymous session policies intentionally retained from the source; owner-scoped RLS remains enforced.

## Limits
Only preview behavior was exercised; not yet published. Exhaustive visual correctness for every randomly generated possible question is not claimed. Historical private records require an export from the original project.
