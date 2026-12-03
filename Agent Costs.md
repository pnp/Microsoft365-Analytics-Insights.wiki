<a id="guide-topics"></a>
**In this section:** [Setup](Agent%20Costs%20Setup) · [Power Platform Access](Agent%20Costs%20Power%20Platform%20Access) · [Billing Connection](Agent%20Costs%20Billing%20Connection) · [Import Configuration](Agent%20Costs%20Import%20Configuration) · [Verification and Troubleshooting](Agent%20Costs%20Verification%20and%20Troubleshooting)

> **Separate preview, since Stable 1856:** [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) describes the default-off Graph beta connection and daily-history collector added by [PR #770](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/770) for [#769](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/769). It does not add these figures to the Agent costs report or change either importer below.

Reports what Microsoft charges you for **Copilot Studio agents**, and what agent workloads cost in **Azure**. Both imports are optional and off by default. For how these relate to the other Copilot cost and value figures (Copilot spend, Copilot investment and the credit history preview), see the [cost and value map](Copilot#good-to-know-about-cost-and-value-figures).

<a id="copilot-studio-consumption-status"></a>
> ⚠️ **Copilot Studio consumption: what works today, and what changes ([#914](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/914))**
>
> - **Builds without the usage reports import - every stable release up to and including 1861 - should be expected to stop importing Copilot Studio consumption.** They read Microsoft's Power Platform licensing *Entitlement Insight* consumption routes. Microsoft has marked these routes deprecated ([Microsoft Learn](https://learn.microsoft.com/rest/api/power-platform/licensing/entitlement-insight)), and a Microsoft collaborator has said they are intended for internal Microsoft scenarios such as the Power Platform admin center ([Power CAT Copilot Studio Kit #855](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/issues/855#issuecomment-5798837206)). On our test tenant they now refuse every identity we tried with **HTTP 403** - including accounts with the Power Platform Administrator role, and Microsoft's own Azure CLI - and other customers report the same refusal on a related route. Adding roles or reconnecting doesn't bring them back. It is not a missing role or a broken connection. Stable 1861's connection page reports it as **Microsoft is refusing Copilot Studio usage reads**; earlier builds show **Reconnect needed**. The Copilot Credits **capacity** tiles and **Azure costs** are unaffected and keep importing.
> - **From the first stable release that includes [PR #944](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/944) (its release notes say so):** per-agent daily consumption comes from Microsoft's [Copilot Credit usage reports API](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports), through the **same billing-administrator connection**. The connected account must be a **Global Administrator, Power Platform Administrator or Dynamics 365 Administrator**. Microsoft labels the API a **public preview** ("not meant for production use") and keeps **30 days** of report history, and a report takes a few minutes to generate, so new figures appear a cycle or two after each daily run. See [How the per-agent figures are imported](Agent%20Costs%20Billing%20Connection#connect-a-billing-administrator).
> - **Per-person Copilot Studio credits are gone.** No supported Microsoft API reports them any more: the usage reports are per agent, environment and billing feature only. With the usage reports import, the **Who is spending the credits** panel is removed. The per-person rows that 1852-1861 imported stay in the database (`copilot_studio_credit_user_daily`) but are no longer updated. Builds with the usage reports import show them nowhere; on Stable 1861 and earlier, [Copilot spend](Copilot%20Spend) and [Copilot investment](Copilot%20Investment) still read them for the days they cover.

> **Release status:** the delegated consumption connection below shipped in **Stable build 1852**, published on **14 October 2026**. Older releases attempt app-only consumption; do not use their refusal as proof that a Reader role was never assigned. Capacity and Azure costs remain separate app-only paths.

Two separate things are imported, from two different Microsoft APIs:

| Import | Source | Answers |
|---|---|---|
| **Copilot Studio credits** | Consumption: Microsoft's Copilot Credit usage reports (preview), in builds with the usage reports import. Capacity: the Power Platform licensing API | Which agent burned Copilot Credits, on which day, under which billing feature, and how much capacity is left. Not which person: no supported Microsoft API reports that |
| **Azure costs** | Microsoft Cost Management | Daily Azure spend for the subscriptions and meters you point it at |

Once imported, both appear on the **Agent costs** page in the portal (Insights → Agent costs).

**Since Stable 1857** ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)), the ledgers the **Copilot Studio credits** import fills also feed two further pages, [Copilot spend](Copilot%20Spend), which shows who consumed credits and when, and [Copilot investment](Copilot%20Investment), which sets billed Studio credits beside licence cost. In Stable 1861 and earlier their per-person Studio figures come from the per-person ledger, which is no longer updated (see the status note above). Builds with the usage reports import read the per-agent ledger instead: the organisation's Copilot Studio total, never split by person, seat holder or group.

For guided setup, including manual application settings, finding the correct enterprise application Object ID and a rerunnable role-assignment script, see [Agent costs setup](Agent%20Costs%20Setup).

## Copilot credit history (preview)

**Preview since Stable 1856, off by default.** The installer's separate preview switch enables delegated Graph beta collection of per-user/service credits, documented by Microsoft as month-to-date in UTC under the selected service context. It is not the billed Copilot Studio credit feed or an Azure currency charge. Its API and behaviour may change in future builds, and Microsoft does not support the beta API for production applications.

**Daily readings are not daily spend.** The collector saves balance observations; it must not add them across days. Microsoft documents a current-UTC-month measure, but the payload does not explicitly identify an individual reading's accounting month, and this project's live reset timing remains unverified. A token outage cannot be backfilled as dated Graph balance history; Studio's separate dated ledger can be re-read within its configured window and upstream retention. See [what the figures mean, monthly resets and recovery](Experimental%20Copilot%20Credit%20Connection#what-the-figures-mean).

Enabling the switch requires Azure Table storage, an administrator holding the existing **Portal.Administration** app role ([PR #784](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/784)), explicit delegated consent and a connected reader. It does not grant permissions or connect an account automatically. See [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) for setup, the separate SQL history migration, collection status, retention and known unproven live-readiness boundaries.

---

## What this can and cannot tell you

Read this before promising anyone a chargeback report.

| Question | Answer |
|---|---|
| Which agent cost the most? | **Yes.** Per agent, per environment, per day. |
| What was it charged *for*? | **The billing feature only** (for example *Generative answer*), and the harness that implies. Microsoft's usage report also splits each agent's usage by channel, model, tool and knowledge source, but this product does not store that split, so the portal does not offer it. |
| Which *person* spent Copilot Studio credits? | **No.** Microsoft has deprecated the per-person routes 1852-1861 read (see the [status note](#copilot-studio-consumption-status)), and its usage reports have no person column. The per-person rows those builds imported stay in the database but are no longer shown here or updated. |
| Which *person* caused an Azure charge? | **No, and this can never be added.** Azure bills by resource. No Azure billing report — including the full cost export — records who caused a charge. |
| What did Microsoft Cowork cost? | **Pay-as-you-go spend only, and only once you separate it.** Microsoft documents that Cowork, Copilot Studio and Work IQ API consumption all appear under the one `Microsoft Copilot Studio` service. See [Microsoft Cowork](Agent%20Costs%20Verification%20and%20Troubleshooting#microsoft-cowork) on the Verification and Troubleshooting page. |

> **Each import replaces the days Microsoft reports.** With the usage reports import, every daily run asks Microsoft for a report of the last 28 complete days (ending yesterday in UTC) and, for each day the report has rows for, replaces everything stored for that day with them, including figures an earlier build stored for the same day. A day the report has no rows for keeps what was stored, so an empty report changes nothing. Recent days are read again so that usage Microsoft restates later is corrected. The capacity tile's month-to-date total is a separate Microsoft figure and can differ slightly.

> **No number of people.** Rows imported by 1852-1861 carry a count of the people who contributed to each agent, day and billing feature; rows from the usage reports do not, because the reports have no people. The portal no longer shows the **busiest slice** or **People** figures.

> **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #878](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/878)): for readers without See PII, the Copilot Studio figures leave out billed lines that Microsoft reports fewer than 5 people on. Agents and environments used only by fewer people are combined into one row with no names or figures, and narrowing to one of them shows **Withheld**. The page explains that its totals leave those lines out. The capacity tiles and Azure spend are unchanged. See [Portal permissions → Small groups withheld from readers without See PII](Portal%20Permissions#small-groups-withheld-from-readers-without-see-pii).
>
> **Lines with no number of people depend on the build.**
> - **Stable 1861 and earlier** withhold them too, whatever their size.
> - **From the first stable release that includes [PR #944](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/944)**, a line with no number of people - every line from Microsoft's usage reports, and any older line Microsoft reported without a count - is billing per agent with no person in it, so, like Azure costs, it is shown to **every signed-in reader**, on the Agent costs, Copilot spend and Copilot investment pages and in their exports. Lines that Microsoft reported 1 to 4 people on stay withheld from readers without See PII; only builds before the usage reports imported such counts. In a calendar month that still has one of those small lines, every line with no number of people in that month is withheld with it, so that the capacity tiles' month-to-date total less the lines shown can't give the small line back. Each total a reader without See PII sees adds up only the lines shown to them.
> - Agent and environment names come with the lines shown, including a developer's own agent or environment, as Azure resource names do.
> - Readers with See PII see every line, on every build.

---

## Prerequisites

Both imports use the **runtime** app registration you already created ([App registrations setup](App%20Registrations%20Setup)). Azure costs and Copilot Studio capacity use application authentication. Since 1852, **all consumption reads require the connected billing administrator; there is no app-only consumption fallback** (Microsoft's usage reports accept only a signed-in administrator's token). The installer does not make these extra grants or consent on your behalf:

| Import | Extra grant needed | Who can grant it |
|---|---|---|
| Copilot Studio credits | Consumption: runtime app's Power Platform API consent and a connected **Global, Power Platform or Dynamics 365 Administrator**. Capacity: Power Platform Reader for the runtime service principal (app-only) | Power Platform / Entra administrator |
| Azure costs | `Cost Management Reader` on each scope you want to read | Owner / User Access Administrator on that scope (or a billing admin for EA/MCA) |

---

## Configuring Power Platform access

An Entra token is not proof of permission to a licensing endpoint. Power Platform has its own role checks, and the capacity route and the usage reports accept different identity types.

A refusal can include:

```json
{"code":"ForbiddenAccess","message":"Caller is not an authorized app. Tenant '<your-tenant-id>'."}
```

For app-only access, [Option A](Agent%20Costs%20Billing%20Connection#option-a--assign-a-power-platform-role-least-privilege-try-first) is the least-privilege starting point, and it is only needed for the **capacity** read: consumption needs the [connected billing administrator](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator). Do not repeatedly recreate assignments or grant broader roles just because a consumption request returns 403: on 1861 and earlier that 403 is Microsoft's withdrawal of the routes, not a missing role.

## Configuring Azure Cost Management access

The Azure costs import needs the **Cost Management Reader** role on each scope it reads, and the `AzureCostScopes` app setting, which has no default. See [Configuring Azure Cost Management access](Agent%20Costs%20Import%20Configuration#configuring-azure-cost-management-access).

## Related

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected, and when
- [Copilot Adoption specification](Copilot%20Adoption%20Specification) — who is paying for a licence they don't use, and who should have one
- [Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide) — the practical how-to

**Elsewhere**

- [Agent costs setup](Agent%20Costs%20Setup) — operator checklist, capacity grant and connection verification
- [App registrations setup](App%20Registrations%20Setup)
- [Security & permissions model](Security%20Model)
- [Configuration reference](Configuration%20Reference)
- [Database schema](Database%20Schema)
