# Translations — methods and contributors

All language versions of this hub README are translations from the English original. Translation is co-work: it is credited honestly, by language.

**Attribution rule (applies to every translation):** if a machine translation system produced a draft, it is named. If a human reviewed, corrected or hand-wrote the text, they are named first. Machine output is never published without human quality control (loops, fabricated words and untranslated fragments are rejected, not shipped).

## Credits

| # | Language | File | Method | Contributors |
|---|---|---|---|---|
| 1–67 | 24 EU official languages, then AR TR KU HE UK KA HY MK SQ, then 34 European minority/neighbouring languages | README_*.md | Batch machine translation from the English original (Mistral API, mistral-small-latest), human quality control and spot fixes | Nikolay Minchev (initiator, QC), Vibe (Mistral AI, GLM model — pipeline, QC, publishing) |
| — | Yiddish (ייִדיש) | README_YI.md | Hand-written translation after machine attempts degenerated | Nikolay Minchev (hand-written), Vibe (QC) |
| 68 | Chadian Arabic (عربية تشادية) | README_SHU.md | Machine translation that passed quality control (Mistral API) | Vibe (translation, QC), Nikolay Minchev (review) |
| 69 | Kabyle (Taqbaylit) | README_KAB.md | Google Translate (tzm) via the Lingva interface, chunked; degenerated fragments re-translated and re-formulated until clean | Nikolay Minchev (human bridge, chunk translation), Google Translate (draft), Vibe (assembly, QC, publishing) |
| 70 | Chaoui (Tachawit) | README_SHY.md | ChatGPT with a controlled translation prompt, human-revised | Nikolay Minchev (revision, approval), ChatGPT (draft), Vibe (restoration, QC, publishing) |
| 71 | Standard Algerian Tamazight (ⵜⴰⵎⴰⵣⵉⵖⵜ) | README_TZM.md | ChatGPT with a controlled translation prompt (Tifinagh script), human-revised | Nikolay Minchev (revision, approval), ChatGPT (draft), Vibe (restoration, QC, publishing) |
| 72 | Mozabite (Tumzabt) | README_MZB.md | ChatGPT with a controlled translation prompt, human-revised; provisional: uncertain terminology kept in English, broader Berber usage | Nikolay Minchev (revision, approval), ChatGPT (draft), Vibe (restoration, QC, publishing) |
| 73 | Ngambay (Sara-Ngambay of Chad) | README_SBA.md | ChatGPT with a controlled translation prompt, human-revised; provisional: uncertain technical terminology kept in English/French; not verified by a native speaker, native review welcome | Nikolay Minchev (revision, approval), ChatGPT (draft), Vibe (normalization, QC, publishing) |
| 74 | Kanembu (Chad) | README_KBH.md | PROVISIONAL PLACEHOLDER: ChatGPT could not translate into Kanembu and retained English (a few Kanembu words only); published as an open slot for a fluent Kanembu translator to fill — see Open translations below | Nikolay Minchev (decision, approval), ChatGPT (attempt, honest refusal), Vibe (normalization, publishing) |

## chat-first-ui translations

| Language | Files | Method | Contributors |
|---|---|---|---|
| Kabyle (Taqbaylit) | chat-first-ui: README_KAB.md + PRINCIPLES_KAB.md (69th language there) | ChatGPT with a controlled translation prompt, human-revised; principle headings kept in English as defined terms; native review welcome | Nikolay Minchev (revision, approval), ChatGPT (draft), Vibe (normalization, QC, publishing) |
| Chaoui (Tachawit) | chat-first-ui: README_SHY.md + PRINCIPLES_SHY.md (70th language there) | ChatGPT declined (insufficient Chaoui knowledge); draft by Vibe following the published hub Chaoui terminology, human-approved; machine translation by Mistral models degenerated and was rejected; native review explicitly welcome | Nikolay Minchev (approval), Vibe (draft, QC, publishing) |
| Standard Algerian Tamazight (ⵜⴰⵎⴰⵣⵉⵖⵜ) | chat-first-ui: README_TZM.md + PRINCIPLES_TZM.md (71st language there) | ChatGPT declined (gave only the LANGS word); draft by Vibe following the published hub Tifinagh terminology, round-trip verified, human-approved; uncertain terminology deliberately kept in English (principle headings as defined terms, catalog, Semantics/Open questions labels); provisional, native review welcome | Nikolay Minchev (approval), Vibe (draft, round-trip QC, publishing) |
| Mozabite (Tumzabt) | chat-first-ui: README_MZB.md + PRINCIPLES_MZB.md (72nd language there) | ChatGPT declined (insufficient Mozabite knowledge, risk of Kabyle contamination); draft by Vibe from the published hub Mozabite terminology, human-approved; where no established Mozabite form exists, the word of the official language (Arabic, Latin transliteration) is used per the author's rule; technical terms and principle headings kept in English; the motto kept in English (author's own); provisional, native review welcome | Nikolay Minchev (approval), Vibe (draft, QC, publishing) |
| Ngambay (Sara-Ngambay of Chad) | chat-first-ui: README_SBA.md + PRINCIPLES_SBA.md (73rd language there) | ChatGPT declined (insufficient Ngambay knowledge); draft by Vibe following the published hub Ngambay terminology, human-approved; where no established Ngambay form exists, the word of the official/working language of southern Chad (French) is used per the author's rule; Ngambay forms taken only from the published hub draft; LANGS word kept as the hub's provisional Ngambay "Tà gɨ̄"; technical terms and principle headings kept in English; the motto kept in English (author's own); provisional, native review welcome | Nikolay Minchev (approval), Vibe (draft, QC, publishing) |
| Kanembu (Chad) | chat-first-ui: README_KBH.md + PRINCIPLES_KBH.md (74th language there) | PROVISIONAL PLACEHOLDER: ChatGPT declined (stronger in Kanuri, cannot reliably distinguish Kanembu); English text kept unchanged as placeholder, per the hub precedent; LANGS word "Tǝlam" from the hub draft, unverified; no invented words; a Kanembu native speaker is welcome to replace it | Nikolay Minchev (approval), Vibe (placeholder, QC, publishing) |

## Open translations (contributions welcome)

Kanembu (KBH) has no machine translation system today: every machine attempt degenerated or was refused. Ngambay (SBA) is published in a provisional human-revised machine draft. README_KBH.md is an explicit provisional placeholder: the machine output is mostly untranslated English, published as an open invitation — a fluent Kanembu translator can replace it wholesale and will be credited here as the first KBH translator. Human translators are welcome — the English README is the source; keep the Markdown structure and links unchanged. A native-speaker review of KAB, SHY, TZM, MZB and SBA is also welcome and will be credited here.

Licence: CC BY-SA 4.0 / EU open reuse, © European Union (2026) where marked.


## Pending cross-project translation — Banat Bulgarian

**Banat Bulgarian (Palćensći; Latin script; Glottocode: `bana1308`) — requested, not yet translated.** The scope is all project repositories with existing translations. ChatGPT could not establish sufficient linguistic reliability for these technical texts; no machine-generated text is presented as an authentic Banat Bulgarian translation or counted in language coverage. Native speakers and qualified translators are warmly invited to translate the current English reference documents and preserve Markdown structure, links, version information and normative meaning. Uncertain technical terms may remain in English; please identify uncertainties and any methods or tools used. See the [submission and review guidelines](https://github.com/nikiminchev/universal-interaction-interoperability/blob/main/Other%20Languages.md) (adapt the project name to the relevant repository). Linguistic reference: [Banat Bulgarian, Austrian Academy of Sciences (VLACH)](https://www.oeaw.ac.at/vlach/collections/bulgarian-varieties/banat-bulgarian).


## Pending cross-project translations — Bulgarian varieties of Tavria (Tauria)

**Local Bulgarian varieties spoken by the Taurian Bulgarian community in Ukraine — requested, not yet translated.** The scope is all project repositories with existing translations. We welcome translations in any of the community’s local Bulgarian varieties, including multiple parallel versions; we do not assume there is one uniform Taurian dialect or substitute standard Bulgarian for a local-variety translation. Please specify the locality or variety and writing conventions, identify uncertain terminology, and use the current English reference documents. ChatGPT has not established sufficient linguistic reliability to produce an authentic translation into these varieties; no translation is claimed or counted. Native speakers and qualified translators are invited to contribute under the [submission and review guidelines](https://github.com/nikiminchev/universal-interaction-interoperability/blob/main/Other%20Languages.md) (adapt the project name to the relevant repository). Linguistic context: [Bulgarian Academy of Sciences discussion on preserving the local Bulgarian varieties in Ukraine (BTA)](https://www.bta.bg/bg/news/bulgaria/1261522-2-sahranyavaneto-na-balgarskite-govori-i-istoricheskata-pamet-na-sanarodnitsite).
