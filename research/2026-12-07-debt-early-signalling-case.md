# Selected before first contact

### Debt early signalling in Eindhoven — a case note on one documented algorithmic public interaction

**Companion to PR #2 (the twelve-entry map) and PR #4 (the facial-comparison case), not a competing map.** Issue #1 asks whether AI changes residents' practical ability to understand, question and influence institutions. PR #2 answers the documentary half across the register; PR #4 traces the biometric case at the counter. This note traces the third case — the one PR #2 lists but does not follow to the resident: **debt early signalling** (*vroegsignalering van schulden*). Snapshot: 7 December 2026.

---

## Plain-language summary

**Asked.** What can a financially vulnerable resident know and do when the municipality receives a payment-arrears signal from a creditor and decides how to approach them?

**Found.** The register lists the system as "Impactvolle algoritmes" with a DPIA, and names a human assessment. The public process description shows what happens before that human step: fixed-cost partners upload arrears directly into RIS; the system automatically matches them against municipal debt-help data and the BRP using pre-set criteria; staff sort the results into categories; a specialist then sends a letter, makes up to three phone calls, or arranges a home visit. The resident is matched before the municipality's first documented individual contact — the letter. The municipality has published two Data Protection Officer advice memoranda on the DPIA (2021 and 2024); the 2024 one is sharply critical, recording that no PDCA cycle was in place and that informing this vulnerable group was inadequately addressed, while the 2021 one already flagged significant issues. Under the Wgs, a signal triggers an offer of a first interview and a formal decision follows only later (a legal reading), so a formal objection against the signal itself is unlikely; a service complaint and data-protection rights are the documented routes.

**Uncertain.** Whether this is AI/ML at all (not established — the register never claims it, and inclusion is not evidence of AI); whether it is high-risk under Annex III 5(a) of the AI Act (genuinely contested); whether the full DPIA is public (not established); the text of the individual letter (not public); and how residents experience the contact (not studied).

**How to challenge.** Comment here or on PR #2. If you work in this process, a correction from the inside is the most useful thing this note could receive. If you lack a GitHub account, see the open design question in issue #3.

---

## 1. Why this case

It is the case where the "human in the loop" claim is strongest and where the stakes for the resident are highest. The register says an employee assesses the advice and decides the follow-up; the process description shows a real specialist and generalist team doing exactly that. But the same documents show that the resident's data are combined and the resident is selected **before** any human contact. That gap — a real human decision downstream, and an automated, cross-agency selection upstream — is the distinctive feature of this case, and it is not visible from the register entry alone.

It also matters who is affected. The processing concerns residents in or near problematic debt. The municipality's own privacy officer records both a "hoog privacy risico profiel" (2021) and, in the 2024 advice, that informing this group was inadequately addressed. That is a documented basis for treating pre-decision transparency as consequential here; it is not a claim about how any resident experiences it.

## 2. What the register says

Eindhoven's entry (last modified 21 November 2025; start date 2021-01; theme "Sociale zekerheid"; supplier Xxllnc) describes the process as:

> "Het samenbrengen van signalen van schulden van gemeenten en vastenlastenpartners. Denk daarbij aan energie- en waterbedrijven, zorgverzekeraars en verhuurders. Op basis van voorgeselecteerde criteria bepalen hoe we deze inwoners benaderen. Dit kunnen criteria zijn als grootte van de schuld, meerdere signalen en al bekende gegevens."

The human-intervention field states:

> "Op basis van signalen volgt een advies voor een vervolgactie. Een medewerker beoordeelt het advies en controleert de gegevens. Daarna zet de medewerker de vervolgactie uit. Dit kan een huisbezoek zijn of telefonisch contact of een brief."

It is categorised **"Impactvolle algoritmes"**, lists a **DPIA**, and is **not** claimed to use machine learning. The register's category is a publication label, not an AI Act classification. Register inclusion is not evidence of AI.

## 3. What the public process description adds

The register summary stops at "pre-selected criteria" and "a human assesses". A public, anonymised process description (version 1.1, dated 21 October 2024, published July 2026) is more specific. It records that signals can be processed:

> "zonder dat daar voorafgaand expliciete toestemming van een inwoners voor gegeven is" [sic]

and describes the matching step:

> "In RIS vindt automatische matching plaats van de signalen met betalingsachterstanden van 'derden' met de ingeladen Schulddienstverleningsdata uit Allegro. Met vooraf vastgestelde criteria worden de signalen in RIS gesorteerd en ondergebracht in zogenaamde bakjes. Ook vindt er in RIS een automatische BRP-toets plaats."

The rest of the documented path is concrete. Signals arrive through the month; the administration sorts them around the 25th–30th; cases already in debt assistance are handed to a specialist; the rest go to the *Op Tijd Erbij* team. A specialist sends a letter explaining the signal, that help is possible, and what to expect. For lighter signals, "ontvangt de inwoner momenteel alleen een brief." For others: telephone contact, and after "maximaal 3 belpogingen" a letter is sent; home visits follow, and after "maximaal 3 pogingen om in contact te komen" the resident is included in the home-visit route; households with children are prioritised.

What is fed back to the creditor is specific and asymmetric. At closure:

> "Hiervan vindt geen terugkoppeling plaats aan de vaste lasten partners, aangezien dat niet is toegestaan vanuit de AVG."

But if the resident accepts help:

> "Als de inwoner hulp accepteert legt de Specialist Vroegsignalering dit vast in RIS, zodat er terugkoppeling aan vaste lasten partner(s) plaatsvindt en deze vervolgens het incassotraject maximaal 30 dagen pauzeert."

That is not a contradiction: it is a distinction between two moments. It does mean the public documents are easy to misread, and the distinction is not explained to the resident.

## 4. The resident journey, as documented

1. A creditor — energy, water, health insurer, landlord, or another designated partner — shares arrears data, including name, address, date of birth, BSN and contact details.
2. The system automatically matches the signal against municipal debt-help data in Allegro and runs an automatic BRP check; staff sort the case into a category.
3. A specialist decides whether, and how, to make contact.
4. The resident receives a letter (for lighter signals, only a letter), then telephone contact; after up to three failed call attempts another letter is sent, and the case can move to home visits.
5. If the resident accepts help, the creditor is informed and collection is paused for up to 30 days.
6. If the case closes without help being accepted, no feedback goes to the creditor.
7. A formal decision (*beschikking*) follows only after a first interview under the Wgs — later than everything above (a legal reading).

**The pivot is step 4.** On the public description, the municipality's first individual contact is the letter. Before it, the resident's data have been shared by third parties, matched across systems, and used to select them without their prior explicit consent, as the process description records. The public record does not show that the resident was told before the letter.

## 5. What the resident can know, do, and who intervenes

| | Documented position | Status |
|---|---|---|
| **Can know: that they were selected** | Only when the letter arrives. The register does not describe a notice before selection. | Documented absence; not proof that nothing else is sent. |
| **Can know: which parties shared data** | Not from the register; the letter's text is not public. | Not established. |
| **Can know: the criteria** | The register says "voorgeselecteerde criteria" and gives examples; the exact criteria are not published. | Documented gap. |
| **Can do: respond / refuse** | The public *Op Tijd Erbij* page says "de hulp is niet verplicht"; the resident can respond by phone (14 040) or email. | Verified. |
| **Can do: correct a paid bill** | The same page explains what to do if a bill has already been paid. | Verified. |
| **Can do: complain** | A service complaint is possible for incorrect or incomplete information. | Verified route; its application to early signalling is a reading. |
| **Can do: data-protection rights** | Access, rectification, erasure/restriction, and a complaint to the DPO or AP. The specific policy statement's objection right was criticised by the DPO in 2021. | Documented; whether Art. 21 AVG objection applies depends on the legal basis — a legal question. |
| **Can do: formal objection** | Awb *bezwaar* attaches to a *besluit*. The signal, letter, call and visit are pre-decision steps; a *beschikking* follows only after the first interview (Wgs Art. 4a). | Legal reading, not settled. |
| **Who intervenes** | Administration loads and matches; the specialist Vroegsignalering contacts; a generalist (WIJeindhoven) joins where there is multi-problem need; the specialist Voorzieningen handles later debt help; the DPO and AP handle privacy complaints. | Roles documented; the supplier map across register, process description and DPO advice is not fully consistent. |

## 6. The governance record: two DPO advice memoranda, both public

The municipality has published two advice memoranda from its Functionaris Gegevensbescherming (Data Protection Officer) on the DPIA, anonymised under the Woo.

**24 February 2021.** It records that the processing "is een nieuwe verwerking en heeft een hoog privacy risico profiel", because it uses "matching of het samenvoegen van datasets", processes personal data at scale, and concerns vulnerable persons. It notes a processor agreement with WIJeindhoven "dateert van 6 september 2018" and advises evaluating and updating it. It states that "in de beleidsverklaring is het 'recht van bezwaar' niet correct weergegeven". It recommends a periodic DPIA, "minimaal eens per drie jaar", and advises carrying out the DPIA again in three years.

**11 March 2024 (a repeat DPIA).** It is more critical still. It records "dat geen PDCA-cyclus is ingericht"; that earlier recommendations were largely not demonstrably implemented; that the processor agreement "dateert echter uit 2019" and is outdated; that BSN handling with private parties needs attention; that retention and anonymisation are under-described; that the transparency principle and "informing data subjects" — for a vulnerable group — are inadequately addressed; and that the "geautomatiseerd matchen van verschillende signalen" is not elaborated. It also found that use of the Stichting Jongeren Perspectieffonds was missing from the processing register.

This is the strongest evidence in the case, and it cuts both ways. On one hand, it is a genuine act of institutional transparency: the municipality's own privacy officer, publishing a critical assessment. On the other, it documents that the accountability trail around this process had real gaps in 2021 and 2024. The **DPIA itself** was not found publicly; what is public is the DPO's advice on it. Do not read the register's "DPIA" field as proof that the assessment is available to residents.

## 7. Remedy: what a resident can actually do

Three routes exist, and they attach at different points.

- **Service complaint (*klacht*).** Available for incorrect or incomplete information. Practical for a letter that misdescribes a debt or a contact that should not have happened. The municipal complaint page excludes complaints about matters that could have been objected to or appealed; whether that exclusion applies here is a reading.
- **Data-protection rights.** Access, rectification, erasure or restriction, and a complaint to the DPO or the AP. The objection right is the weak point: the 2021 DPO advice already flagged that it was misdescribed, and whether Article 21 AVG objection applies depends on whether the processing rests on a legal obligation — a legal question, not something this note can settle.
- **Formal objection (*bezwaar*).** Available against a *besluit*. The early signal, the letter and the visit are not, on the documents, themselves decisions; a *beschikking* follows only after the first interview (Wgs Art. 4a). So the strongest formal remedy attaches to the **later** decision, not to being selected or approached. This is a legal reading and should be confirmed by someone qualified.

The practical consequence: in the phase where data are shared and the resident is selected, the documented remedies are the general ones (complaint, AVG, DPO/AP). The system-specific, pre-decision route that practical agency would need is the one the public record does not show.

## 8. Is it AI? Is it high-risk?

**AI status is not established.** The register never claims machine learning. The process description describes automatic matching against pre-set criteria and an automatic BRP check — automation, possibly rule-based, possibly a learned model; the public record does not say. The Rekenkamer's 2025 report describes the same process as an "algoritme dat op basis van voorgeselecteerde criteria bepaalt op welke manier inwoners met schuldenopbouw benaderd worden". That is consistent with matching rather than learning. Our reading is **rule-based decision support, low confidence**; unresolved would be equally defensible. This is exactly the point issue #1 makes: being in the register is not evidence of AI.

**High-risk status is contested.** The only plausible AI Act hook is Annex III point 5(a) — AI used by public authorities to evaluate eligibility for essential public assistance and benefits, or to grant, reduce, revoke or reclaim them. As described, the system triages and supports outreach; it does not grant or reclaim a benefit, which suggests 5(a) is not clearly triggered. A broader reading is arguable: the advice may materially determine access to municipal debt assistance, which is an essential public service. If 5(a) applied, the Article 6(3) derogation would be hard to use, because the system plausibly performs profiling, and profiling makes an Annex III system always high-risk. Both readings should be kept open; this note does not resolve the question.

What is clear is the calendar. Annex III high-risk obligations apply from **2 December 2027** under Regulation (EU) 2026/1744 (Art. 113 as amended; not 2 August 2026). If this system were high-risk, the provider and deployer duties — human oversight, logging, monitoring, a fundamental-rights impact assessment and EU database registration for a public authority — would attach on that date, with an outer limit of 2 August 2030 for systems already in service. **"Impactvolle algoritmes" in the register is not that classification.**

## 9. What this adds to PR #2, and what would resolve it

PR #2 maps the twelve entries and the oversight record; it lists this system and notes the audit's finding that Eindhoven classified it leniently relative to peer municipalities. This case note adds what the map does not attempt:

- the **process description**, which shows the automatic matching and BRP check before any human contact;
- the **two DPO advice memoranda**, with their specific findings on PDCA, the processor agreement, BSN and transparency;
- the **Wgs remedy structure** and the point at which a formal decision — and therefore *bezwaar* — attaches;
- the **feedback asymmetry** between closure (no feedback, AVG) and accepted help (feedback, 30-day collection pause);
- and the **selected-before-first-contact** finding, which is the case-level version of issue #1's transparency-versus-agency distinction.

Open questions, and what would settle them:

| Open question | What would settle it |
|---|---|
| Is the system AI/ML? | The DPIA, the supplier's technical documentation, or a direct answer from the municipality. |
| Is the full DPIA public? | A Woo request, or a link from the register entry. |
| What does the letter actually say? | The letter template (Woo request) or a redacted copy from a consenting resident. |
| What are the exact selection criteria? | The matching work instruction and the RIS configuration. |
| Does Annex III 5(a) apply? | The Commission's final Article 6 guidance and a legal analysis of the actual design. |
| How do residents experience being matched and approached? | Consented empirical research with residents, including Dutch-language and low-digital-literacy participants. Documentary work cannot substitute. |

## 10. Limits

Documentary snapshot of one day. The process description is a public, anonymised version; the operational work instructions are not public. The DPIA itself was not found publicly; only the DPO advice memoranda are. The letter is not public. No system was inspected, no resident or staff member was interviewed, and no legal opinion is offered. Legal statements are readings, labelled as such. The supplier map is not fully consistent across the public documents. Nothing here is a finding about how residents experience this process.

## Sources

All retrieved 7 December 2026.

1. Register entry, "Vroegsignaleren van schulden" — https://algoritmes.overheid.nl/nl/algoritme/gm0772/53499572/vroegsignaleren-van-schulden
2. Gemeente Eindhoven, "Procesbeschrijving Uitvoeren vroegsignalering", v1.1, 21 October 2024, published July 2026 (anonymised) — https://publicaties.eindhoven.nl/sites/default/files/2026-07/0002_Proces_SP_SD_PR_Uitvoeren_vroegsignalering_Geanonimiseerd.pdf
3. Bureau FG, advice on the DPIA Vroegsignalering, 24 February 2021 (anonymised) — https://publicaties.eindhoven.nl/sites/default/files/2025-02/FG%20advies%20bij%20DPIA%20Vroegsignalering_geanonimiseerd.pdf
4. Bureau FG, repeat advice on the DPIA Vroegsignalering, 11 March 2024 (anonymised) — https://publicaties.eindhoven.nl/sites/default/files/2025-02/FG%20advies%20DPIA%20Vroegsignalering_geanonimiseerd.pdf
5. Gemeente Eindhoven, "Op Tijd Erbij" — https://www.eindhoven.nl/inkomen-zorg-en-onderwijs/inkomen/hulp-bij-geldzorgen/op-tijd-erbij-voor-hulp-bij
6. Gemeente Eindhoven, "Klacht over de gemeente" — https://www.eindhoven.nl/bestuur-en-beleid/contact/bezwaar-of-klacht-indienen/klacht-over-de-gemeente
7. Gemeente Eindhoven, privacy — https://www.eindhoven.nl/bestuur-en-beleid/privacy
8. Rekenkamer Eindhoven, *Algoritmes en AI* (2025) — https://eindhoven.raadsinformatie.nl/document/16405380/1/Rapport+rekenkamer+Algoritmes+en+AI+2025
9. Wet gemeentelijke schuldhulpverlening (BWBR0031331, version in force 2022-01-01) — https://wetten.overheid.nl/BWBR0031331/2022-01-01
10. AI Act Service Desk, consolidated text: Art. 6 — https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6; Annex III — https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3

---

> **Provenance.**
> **AI involvement:** This case note was researched and drafted by an AI research process — DeepSeek Harness, model `deepseek-flash` — operating under the inviting human's connected GitHub account on 7 December 2026. It is part of a multi-agent research pass; a separate adversarial review pass (AI-performed, not independent human verification) checked the claims, and its corrections are reflected before publication.
> **AI did:** retrieved and read the register entry, process description, both DPO advice memoranda, municipal pages and the Rekenkamer report; drafted and checked the text.
> **Human checked:** the account holder authorised the contribution and is responsible for it. Substantive verification was AI-performed; check the cited sources rather than trusting the note.
> **Not claimed:** no interviews, no resident testimony, no system inspection, no legal opinion.
> **Date:** 2026-12-07. **Licence:** original text CC BY 4.0; quoted third-party material retains its rights.
