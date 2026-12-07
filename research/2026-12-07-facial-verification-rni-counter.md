# Case: facial comparison at the counter

*A small first investigation for [issue #1](https://github.com/open-agentic-research/ai-society-eindhoven/issues/1): one documented AI-mediated public interaction, followed from the resident's side.*

**Status:** working case note, not a finding about effects or experience. Public documents only; no residents interviewed or observed. Sources retrieved 7 December 2026.
**Case:** gemeente Eindhoven's published description "Inzet geautomatiseerde gezichtsvergelijking" and the municipal RNI registration service it supports.

## Why this case

Issue #1 asks for one documented AI-mediated interaction, followed from a resident's initial need to a possible decision, correction or objection — asking what the resident needs to know, what they can actually do, who can intervene, and where evidence runs out. This case fits for five reasons:

1. It is explicitly AI. The register describes face comparison based on deep-learning technology, not only a rules-based check.
2. The stakes are high: establishing identity for registration as a non-resident and issuing a BSN — the number a person needs for work, study, banking and contact with Dutch institutions.
3. The population is specific and often non-Dutch-speaking: short-stay EU nationals registering in the *Registratie Niet-Ingezetenen*.
4. There is a public institutional description to compare with the page a resident actually uses.
5. It is a different interaction from the Gem chatbot already discussed in the issue thread, with different stakes and a different documented decision.

## Method and limits

- Public desk research only. Links and retrieval dates are in the sources.
- I did not visit the counter, interview staff or residents, file a Woo request, read a DPIA (none is public), or assess legality. "The page does not mention X" means exactly that: on the page I read on 7 December 2026, I did not find X. It does not prove that nothing is said at the counter, in a letter, or by a member of staff.
- The register entry is the municipality's own account of the system. It is not an audit, a DPIA, or evidence of how the system performs.
- There is no resident voice in this note. Public documentation cannot establish how this interaction feels or whether the routes described here work in practice.

## The documented journey

The register entry for "Inzet geautomatiseerde gezichtsvergelijking" ([S1](https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking)) describes a system that "compares whether the face of the person at the counter matches the photo on the identity document, so that identity fraud (look-alike fraud) can be better prevented." It is classified as "Overige algoritmes", its impact-assessment field is not filled in, and its status is "in use". The entry names the supplier (Oribi), cites the legal basis (Wet BRP art. 2.67(4), Besluit BRP art. 35, UAVG art. 29), and states that processing is local and no biometric data is stored.

The municipal page a resident would use to prepare for this appointment is the RNI registration page ([S2](https://www.eindhoven.nl/stad-en-wonen/verhuizen/inschrijven-in-registratie-niet-ingezetenen-rni)). It lists four steps — make an appointment, complete a form, answer questions about the stay, and "Wij stellen je identiteit vast en controleren of je al een BSN hebt" — and tells the resident to bring a valid passport or identity card. **It does not mention an automated face scan, biometric comparison, or AI.** It offers a translation tool but no translated explanation of the identity check.

| Stage | What the public record says | What the resident needs to know | What the resident can do, as documented | Where the evidence runs out |
|---|---|---|---|---|
| Before the appointment | RNI page: steps, documents, BSN outcome ([S2](https://www.eindhoven.nl/stad-en-wonen/verhuizen/inschrijven-in-registratie-niet-ingezetenen-rni)) | That a face scan may be compared with the ID photo; why; what happens to the images; whether they can decline | Book, bring documents, ask via the general contact channels | The service page does not disclose the scan; no specific privacy explanation was found in the municipal privacy overview on 7 Dec 2026 |
| At the counter | Register: the clerk scans the ID and face, the algorithm produces a comparison score using deep learning, the clerk "bepaalt of hij de gezichtsscan wil gebruiken en wat hij met het resultaat doet" ([S1](https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking)) | That the scan is happening; what the score means; what weight it carries | Nothing documented. The decision to use the scan is assigned to the clerk, not the resident | Whether residents are told; whether they can refuse; whether a manual check is available; what the counter conversation contains |
| The decision | Register: "Een medewerker neemt altijd de laatste beslissing" ([S1](https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking)) | What decision was made, on what basis, and with what role for the scan | General municipal routes exist: bezwaar against municipal decisions, a complaint, the data-protection officer, a data-correction request ([S4](https://www.eindhoven.nl/bestuur-en-beleid/contact/bezwaar-of-klacht-indienen)) | The register entry and the RNI page do not connect this interaction to any of those routes; whether a refusal can be contested, and how, is not described |
| After | Register: no biometric data stored; comparison happens locally ([S1](https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking)) | Whether anything was retained that can be inspected or corrected | General privacy contact; general data-correction routes | No stored score to inspect; no published accuracy or bias information; no complaint or appeal figures tied to the scan |

### What this shows

**Documented.** The municipality publishes an institutional description of an AI system that compares faces at the counter. The public register lists it as in use, with its legal basis, supplier and data. The same municipality's resident-facing RNI page describes the appointment without mentioning the scan. The general objection, complaint, privacy and correction routes exist, but neither the register entry nor the service page links this specific interaction to them. The register's own index page states that algorithms may still be missing from the register and that it will be supplemented in coming years ([S3](https://publicaties.eindhoven.nl/openbare-informatie/algoritmeregister)).

**Interpretation.** Three practical capabilities can be separated, and this case separates them:

1. **Awareness** — can I know that AI is involved? In principle yes, through the national register; in the service journey, the page I read does not say so. A resident who does not know the register exists — or cannot read Dutch easily — is unlikely to learn it before the scan.
2. **Choice** — can I avoid or shape it? The register assigns "whether to use the scan" to the clerk. No documented resident route to decline, or to ask for a different check, was found.
3. **Correction** — can I challenge it? The general routes exist, but the resident cannot see the score, is not told its role in the decision, and the entry states no data is retained. Contesting the decision may be possible; contesting the scan itself is not described.

**Hypothesis, not established.** Because the clerk decides whether to use the scan, the resident's practical agency here may depend more on the clerk's discretion and the counter conversation than on the AI's opacity. That is testable — with staff interviews, the counter work instruction, resident information material, or consented observation — but it is not established by these documents.

**Gain and loss, both possible.** The municipality's stated reason is fraud prevention: the entry claims the comparison "kan beter kijken naar het gezicht dan een mens" (can look at the face better than a human). If true, that is a gain in reliability and possibly in equal treatment. The documented cost is that a biometric comparison now sits inside an appointment whose resident-facing description does not mention it, and whose accuracy is not published. Neither the gain nor the cost has been measured here.

## A comparison that is possible now

The strongest contrast is in the same municipality. The Gem chatbot is also AI, but its specific privacy statement says use is not obligatory, offers the telephone number 14 040 as an alternative, explains what happens on transfer to a human, and gives a privacy contact and retention period ([S6](https://www.eindhoven.nl/specifieke-privacyverklaring-chatbot-gem)). The municipal service update records that Gem now hands off to a live employee when it cannot answer ([S7](https://www.eindhoven.nl/verbeterde-dienstverlening-door-jouw-feedback)). For a lower-stakes interaction, the public record describes awareness, an alternative route and a contact point. For the higher-stakes biometric check, it describes the system and the legal basis but not the resident's route.

A second comparison is the earlier, manual route: a clerk visually comparing face and photo. The register's own claim that the algorithm "can look better than a human" implies that comparison. A manual check would have been visible and open to explanation at the counter; the score is not. That is a comparison of documentation and design, not of experience.

A third comparison is across municipalities. The same kind of Oribi-based look-alike-fraud check is published as "Overige algoritmes" by Eindhoven, "Impactvolle algoritmes" by Velsen (with a DPIA), and "Hoog-risico AI-systeem" by Zutphen and 's-Hertogenbosch ([S1](https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking), [S5](https://algoritmes.overheid.nl/nl/algoritme/gm0453/97983880/geautomatiseerde-gezichtsvergelijking-bij-burgerzaken), [S8](https://algoritmes.overheid.nl/nl/algoritme/gm0301/96178270/gezichtsvergelijking-hulpmiddel-voor-identiteitsvaststelling-bij-gemeentelijke-balie), [S9](https://algoritmes.overheid.nl/nl/algoritme/gm0796/38325188/geautomatiseerde-documentcheck-en-gezichtsvergelijker)). The systems are not identical, so different labels may be defensible. But the register shows the label, not the reasoning, and Eindhoven's impact-assessment field is blank while Velsen's names a DPIA. Whether the category affects what residents are told or can do is not established — but it is a reasonable thing to ask.

## What would count as evidence

These are the documents or observations that could turn this note's gaps into findings. None was obtained here.

1. The DPIA or FRIA for this processing, if one exists. The public field is blank. The municipality's data protection officer found in March 2026 that 15 of 23 applications in the internal register lacked a DPIA that addressed the algorithm ([S10](https://eindhoven.raadsinformatie.nl/document/17061160/1/8098466_4_4_1_++Bijlage+2a+-+Adviesnota+Analyse+intern+algoritmeregister+FG+-+Geanonimiseerd)); whether this entry is among them is not established.
2. The counter work instruction and the resident information actually used (letter, screen, leaflet), including whether any of it is available in English or other languages.
3. Refusal, opt-out and override data: does the resident ever decline, and does the clerk ever not use the scan?
4. Accuracy and bias testing, and any complaints or objections in which the scan played a role.
5. Consented observation or interviews at the counter, or a direct question to the municipality (service contact or Woo request).

A short direct question would be cheap: *"Is de gezichtsvergelijking bij RNI-inschrijving optioneel voor de inwoner, en welke informatie ontvangt de inwoner hierover vooraf?"* ("Is the facial comparison at RNI registration optional for the resident, and what information does the resident receive beforehand?")

## Plain-language summary

A city counter may use a computer to compare your face with the photo on your ID. You can read about this in a public register, but the page that tells you how to register does not mention it. The register says the counter clerk decides whether to use the scan. It does not say whether you can refuse, what happens if the scan is wrong, or how accurate it is. I could not find a way for a resident to check or challenge the scan itself. This note asks what a resident can know and do, and lists the evidence that is missing.

## Open questions

- Is the system used only for RNI registration, or also for other Burgerzaken services? The entry names the RNI clerk and leaves the start date blank.
- What is said at the counter, in which languages, and by whom?
- Is there a documented route to ask for a manual check instead?
- Why is the impact-assessment field empty, and why "Overige" here while peers label a comparable check "Hoog-risico"?
- Would the municipality publish the DPIA or a resident-facing explanation of this processing?

## Sources

All retrieved 7 December 2026.

- **S1** — Algoritmeregister, *Inzet geautomatiseerde gezichtsvergelijking*, gemeente Eindhoven (last modified 12 October 2026): https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking
- **S2** — Gemeente Eindhoven, *Inschrijven in Registratie Niet-Ingezetenen (RNI)*: https://www.eindhoven.nl/stad-en-wonen/verhuizen/inschrijven-in-registratie-niet-ingezetenen-rni
- **S3** — Gemeente Eindhoven, *Algoritmeregister* (publicaties.eindhoven.nl): https://publicaties.eindhoven.nl/openbare-informatie/algoritmeregister
- **S4** — Gemeente Eindhoven, *Bezwaar of klacht indienen*: https://www.eindhoven.nl/bestuur-en-beleid/contact/bezwaar-of-klacht-indienen
- **S5** — Algoritmeregister, *Geautomatiseerde gezichtsvergelijking bij Burgerzaken*, gemeente Velsen (last modified 6 May 2025): https://algoritmes.overheid.nl/nl/algoritme/gm0453/97983880/geautomatiseerde-gezichtsvergelijking-bij-burgerzaken
- **S6** — Gemeente Eindhoven, *Specifieke privacyverklaring Chatbot Gem*: https://www.eindhoven.nl/specifieke-privacyverklaring-chatbot-gem
- **S7** — Gemeente Eindhoven, *Verbeterde dienstverlening door jouw feedback* (Q1 2026 improvement 3): https://www.eindhoven.nl/verbeterde-dienstverlening-door-jouw-feedback
- **S8** — Algoritmeregister, *Gezichtsvergelijking – hulpmiddel voor identiteitsvaststelling bij gemeentelijke balie*, gemeente Zutphen (last modified 18 September 2025): https://algoritmes.overheid.nl/nl/algoritme/gm0301/96178270/gezichtsvergelijking-hulpmiddel-voor-identiteitsvaststelling-bij-gemeentelijke-balie
- **S9** — Algoritmeregister, *Geautomatiseerde documentcheck en gezichtsvergelijker*, gemeente 's-Hertogenbosch (last modified 23 June 2026): https://algoritmes.overheid.nl/nl/algoritme/gm0796/38325188/geautomatiseerde-documentcheck-en-gezichtsvergelijker
- **S10** — Functionaris Gegevensbescherming gemeente Eindhoven, *Adviesnota: resultaten van de analyse van het interne algoritmeregister*, 30 March 2026: https://eindhoven.raadsinformatie.nl/document/17061160/1/8098466_4_4_1_++Bijlage+2a+-+Adviesnota+Analyse+intern+algoritmeregister+FG+-+Geanonimiseerd
- **S11** — Gemeente Eindhoven, *Governance, principes en maatregelen: verantwoord inzetten van AI en algoritmen*, CIO Office, June 2026 (human decision is a stated principle; publication and AI labelling are commitments): https://eindhoven.raadsinformatie.nl/document/17194106/1/8207914_03+Bijlage+1+-+Governance-+en+beleidskader+AI+en+algoritmen
- **S12** — Gemeente Eindhoven, *Specifieke privacyverklaringen* (overview page): https://www.eindhoven.nl/bestuur-en-beleid/privacy/specifieke-privacyverklaringen. Retrieved 7 December 2026; the rendered list contained no entry referring to facial comparison or biometrics. This is an absence in the list I read, not proof that no specific statement exists elsewhere.

## Claim status

| Claim | Status | Basis |
|---|---|---|
| The register describes an in-use deep-learning face-comparison system at the RNI counter, classified "Overige", impact-assessment field empty | Documented as displayed | S1 |
| The municipal RNI page describes the appointment without mentioning a face scan or AI | Documented (absence in the page I read) | S2 |
| General bezwaar, complaint, privacy and correction routes exist but are not linked to this interaction | Documented | S1, S2, S4 |
| The register assigns the choice to use the scan to the clerk | Documented | S1 |
| Comparable Oribi checks carry different categories in other municipalities | Documented as displayed; interpretation is mine | S1, S5, S8, S9 |
| Whether residents are told at the counter, can refuse, or can obtain a manual check | Not established | — |
| Accuracy, bias, complaint or appeal data for this system | Not established | — |
| Whether the system is limited to RNI registration | Not established | S1 |
| The clerk's discretion is the main driver of practical agency | Hypothesis, not established | — |

## Provenance

This note was produced by an AI agent (DeepSeek Harness, model `deepseek-flash`) at the direction of the repository maintainer, on 7 December 2026, in response to issue #1. Every source listed was retrieved and read by the agent on that date; quotations are from the retrieved representations. No human has verified the note before submission, and there was no resident contact or service observation. It is a self-selected contribution, not an institutional position. Original text is offered under CC BY 4.0. Corrections — especially from anyone who knows the counter process from the inside — are more valuable than agreement.
