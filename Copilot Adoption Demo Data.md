[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Demo Data**

## 8. Demo and test data

The tool can only be demonstrated — or reviewed — on a population that actually varies. Scattering *N* interactions randomly across *N* users, which is what volume/importer testing wants, gives every licensed user near-identical usage: the whole tenant lands in one band, and the funnel, the treemap, the profile radar and every "who should I target" panel correctly show nothing. That looks like a broken tool.

`Tests.FakeDataGen` therefore has an **adoption scenario** mode, offered (default yes) by *Generate combined profiling data (O365 + Copilot)*:

```
Shape Copilot usage into adoption personas (all funnel stages, contrasting departments)? [Y/n]
```

It plants:

- **Every funnel stage** — Champion, Established, Developing, Trialling, Dormant and Never used.
- **Several different *shapes* at similar scores** — "frequent but shallow" (63), "deep but narrow" (58) and "broad but occasional" (49) all sit close together, so the profile radar and the per-component breakdown have something real to distinguish. A tool reporting one number would call these the same user; they need opposite interventions.
- **Contrasting departments** — each department is assigned a Leading / Progressing / Lagging maturity, so the department charts show variation rather than a flat line.
- **Reclaimable licences** — including licences still assigned to disabled accounts.
- **An unlicensed population with real Copilot usage**, which is what the licence-opportunity ranking is built from.
- **One agent per health verdict** — Keep, Review, Retire and New. These need first/last-use dates up to ~115 days back, so the scenario deliberately reaches past the requested spread; a 90-day run could otherwise never produce a retirement candidate.

Persona targets are expressed only in the three signals the analysis actually measures — distinct active dates, interactions per active date, and distinct `app_host` values — so the bands are produced by the real scoring code rather than asserted by the generator. At startup the generator **re-scores every persona through `CopilotAdoptionScoring` and warns if any no longer lands in the band it claims**, which is what stops a change to a tuning default from silently turning the demo tenant into something that no longer demonstrates what this page describes.

> Volume and performance testing should answer **no** to the persona prompt, or use *Generate fake Copilot activity*, which keeps the original random scatter.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Review and Limitations](Copilot%20Adoption%20Review%20and%20Limitations) · [Next: Copilot Adoption Telemetry](Copilot%20Adoption%20Telemetry)
