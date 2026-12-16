# Method Appendix: A Worked Pattern

This appendix demonstrates the interpretive chain
(`Assumption → ImplementationSignal → ImplementationFinding → InterventionCandidate`, see
[`object-model.md`](object-model.md)) on a single real San Francisco Housing Element opportunity site.
The site is **abstracted to a pattern**: identifying details and exact figures are withheld, and the
named instance is held outside this repo (see *Provenance and checkability* below). The purpose is to
show *how the method reasons*, not to make a site-level claim.

It is one worked pattern, not a survey. It demonstrates that the chain can surface a non-obvious,
cross-surface reading that a unit-count view would miss — and it does so under the method's standing
uncertainty discipline.

## The pattern

At review, an approved project appeared in San Francisco’s active development pipeline. How far
had it advanced? The building-permit records showed applications for new construction. The original
review reported a multi-year gap after filing and found no issuance or construction-document date
for those applications. The housing-production records reviewed showed no completed units for the
project.

The gap in the permit record weakened confidence that the project was progressing toward delivery.
A separate comparison with the adopted Housing Element inventory showed that the approved project
exceeded the adopted unit count and proposed a different affordability mix.

## The four surfaces

The method reads a single case across temporally distinct surfaces (see
[`methodology.md`](methodology.md) §Surface-specific interpretation). Each draws on a class of public
source; no surface alone is sufficient.

| Surface | Public source class | What the original review found (abstracted) |
|---|---|---|
| Adopted inventory assumption | Housing Element site inventory | a high-capacity site with an adopted unit count and income-tier assignment |
| Project at review | development pipeline | a listing for an approved project with more units and a different affordability mix |
| Permit advancement | building-permit records | new-construction applications filed together, with no issuance or construction-document date found for them |
| Completion | housing-production records | no entry showing completed units for the project in the records reviewed |

## Consistency matrix

The basic visible form (see [`methodology.md`](methodology.md) §Living Implementation Consistency
matrix). Row vocabulary: `confirmed / weakened / contradicted / unresolved / not yet testable`.

Urban Observatory inferred a premise from the City’s pipeline listing and tested it below.
Did inclusion in the active pipeline indicate progress toward delivery?

| Claim or premise being tested | Supporting evidence | Weakening / contradicting evidence | Assessment |
|---|---|---|---|
| The approved project was at least as large as the adopted unit count | the reported count exceeded the adopted figure | — | **confirmed** (capacity magnitude only) |
| The adopted income-tier assignment reflects the likely mix at delivery | — | the proposed affordability mix differed from the adopted assignment | **weakened** |
| The entitlement was in effect at review | the record documented approval | its standing at review was unclear | **unresolved / weakened** |
| Inclusion in the pipeline indicated progress toward delivery | the records showed building-permit applications | the permit search found no issuance or construction-document date for those applications | **weakened** |
| The site will contribute units within the cycle | the approved project appeared in the active pipeline | the reported gap after filing weakened confidence in delivery within the cycle | **not yet testable / weakened** |

The finding-level reading is **composite** and is deliberately not collapsed to a single value (see
[`object-model.md`](object-model.md) §Three-layer assessment treatment).

## Signals (abstracted)

Each signal is source-anchored and assumption-anchored, typed and directional, and in the real run
carries confidence and known/inferred/missing status (see [`data-dictionary.md`](data-dictionary.md)).

- **Project size.** The reported unit count *supports* the scale of the adopted capacity estimate.
- **Income mix.** The proposed affordability mix *weakens* the assumption that the project would
  deliver the adopted income-tier mix.
- **Entitlement.** Approval was documented. Whether the entitlement was still in effect at the
  time of review was *uncertain*.
- **Permit progress.** For the site’s new-construction applications, the original review searched
  building-permit records from filing through the date of that search. It found no matching issuance
  or construction-document date. This bounded absence *weakens* the advancement premise.
- **Completion.** The housing-production search found no entry showing completed units for the
  project. The coverage period for that search is unspecified here. Delivery within the cycle
  remained *uncertain*.

## Finding

**Composite.** At review, the site looked *over-ready* in the pipeline relative to its permit record.
The applications documented a step toward construction, but the **advancement gap** after filing
weakened confidence in further progress. Whether or when the project would deliver units remained unknown.

The project’s size supported the scale of the inventory estimate. Its proposed affordability mix
weakened confidence in the adopted income-tier assignment. The standing of the entitlement at review
was a separate open question.

This is an interpretation under uncertainty, framed as implementation sensitivity. It is **not** a
determination that the site will or will not deliver, that the inventory is unreliable, or that any
party is at fault.

## Intervention candidates (surfaced, not recommended)

Non-prescriptive, actor-typed, basis-cited (see [`data-dictionary.md`](data-dictionary.md)). "Candidate,"
"possible," "may."

- **City / inventory maintenance.** The City could compare the adopted unit count and income-tier
  split with the approved project and explain any differences in its next update.
- **City and project sponsor.** A joint check of the entitlement and permit applications could
  clarify how far the project had advanced.
- **Monitoring.** A reviewer could track permit issuance alongside the pipeline listing to distinguish
  pipeline inclusion from documented progress.

## Uncertainty and limits

- The pipeline combines several sources. As the [source inventory](source-inventory.md) notes, the
  City warns that data may change at any time during improvements to its data and systems.
- The records did not explain the gap after filing. Assessing financing, market conditions or
  infrastructure constraints would require additional evidence.
- The inventory predates the project information reviewed. A difference between the two can reflect
  change over time.
- A matched issuance or construction-document date would bear on permit progress. A production
  entry would document the units recorded as complete. An entitlement clarification would address
  standing.
- Later events inform the next review. A record overlooked within the original search window for
  its source could correct the earlier assessment.

## Provenance and checkability

The real run from which this pattern is drawn followed the method's provenance discipline: every signal
cited its source, retrieval date, and location within the source; the bounded-absence signal cited its
bounding parameters. The source classes were the San Francisco Housing Element site inventory, the city
development pipeline, building-permit records, and housing-production records.

This appendix **abstracts the figures and withholds identifying detail** to prevent re-identification of
the parcel. As a result, the text here is a **demonstration of the method's reasoning, not an
independently re-runnable artifact** — the full site-level citations are not reproduced. They are held
operator-side.

> This generalized pattern is derived from a real, fully sourced San Francisco case reviewed for internal
> planning-validity. Identifying details and full site-level citations are held operator-side because
> named-site publication has not been authorized.

## What this demonstrates

This appendix is the concrete illustration of the chain that [`methodology.md`](methodology.md),
[`object-model.md`](object-model.md), and [`data-dictionary.md`](data-dictionary.md) describe: the
four-surface reading, the consistency matrix, the bounded-absence signal, the three-layer assessment, and
the composite finding — exercised once, on a real site, under uncertainty discipline. One worked pattern;
not a general proof.
