![Design Header](media/design.jpg)

**Copilot and Microsoft 365 analytics that you own.**

Microsoft 365 Advanced Analytics is a free, open-source solution that you deploy into your own Azure subscription. It continuously collects Microsoft 365 usage data, above all **Microsoft 365 Copilot**, into a **SQL database you own**, and gives you a web portal for the decisions that matter: who should keep a Copilot licence, who should get one, which apps and agents people actually use, and what those agents cost.

> **New here?** Start with **[Getting started](Getting%20Started)**, a step-by-step path to your first Copilot report, and **[How it works](How%20It%20Works)**, a five-minute tour of the moving parts.

[![The Copilot Adoption page in the portal](media/copilot-adoption-adoption-top.png)](Copilot%20Adoption%20User%20Guide)

<sub>The Copilot Adoption page, shown with fictional data.</sub>

## What you can do with it

- **Right-size Copilot licences.** See who holds a licence without really using it, graded rather than yes-or-no, and who uses Copilot Chat or Microsoft 365 heavily enough to deserve one.
- **See how Copilot is really used**: in which apps, with which agents, against which files and resources, and whether use is turning into a habit.
- **Plan and prove enablement.** Find where adoption drops off, target training by department or manager, and compare periods to show what changed.
- **Understand Copilot costs**: billed Copilot Studio credits per agent, who is consuming credits, and a modelled return from your own cost figures.
- **Keep the history.** Microsoft's reports roll off after weeks or months; your database keeps everything for as long as you choose.
- **Go beyond Copilot** when you're ready: SharePoint, Teams, Outlook, OneDrive, Viva Engage and Power Platform activity, with [Power BI reports](Analytics) included.

## Why not just use the admin centre?

| | Microsoft 365 admin centre reports | Microsoft 365 Advanced Analytics |
|-|-|-|
| **Copilot detail** | Active-user counts | Every interaction: app, agent, files and resources, models, licensed or not |
| **History** | A rolling 7 to 180 days | As long as you want; you control retention |
| **People** | Often de-identified | Joined to department, manager, job title, office and licence |
| **Data access** | Fixed reports, limited export | One SQL database in your subscription; query it any way you like |
| **Scope** | Separate, pre-aggregated reports per workload | One schema across every workload |
| **Reporting** | Microsoft's fixed report set | A portal built for licence and adoption decisions, plus Power BI templates and your own reports |

## Find your way around

| I want to… | Start here |
|---|---|
| Understand what this is and how it works | [How it works](How%20It%20Works) |
| Install it | [Getting started](Getting%20Started), then [Prerequisites](Prerequisites) and [Install with the installer](Deployment%20Guidance) |
| Give someone portal access, including Copilot conversations | [Create and assign portal roles (screenshots)](Portal%20Permissions) · [Check access](Portal%20Permission%20Verification) |
| Run a Copilot licence review | [Copilot Adoption user guide](Copilot%20Adoption%20User%20Guide) |
| Understand the Copilot data and its limits | [Copilot analytics](Copilot) |
| Track what agents cost | [Agent costs](Agent%20Costs) |
| Weigh what Copilot costs against its use | [Copilot investment](Copilot%20Investment) and [Copilot spend](Copilot%20Spend) |
| Find my way around the portal | [The web portal](Web%20Portal) |
| Know exactly what data is collected | [What data is collected](Data%20Collection) |
| Estimate Azure costs | [Architecture & costs](Architecture%20and%20Costs) |
| Keep it healthy | [Monitoring](Monitoring), [Troubleshooting](Troubleshooting) and [Known issues](Known%20Issues) |
| Upgrade | [Updating the solution](Updating%20the%20solution) |
| Look up a setting or a table | [Configuration reference](Configuration%20Reference) and [Database schema](Database%20Schema) |

The **sidebar** lists every page, grouped by topic.

## Releases

Download the **[latest stable release](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/latest)** from GitHub. Each release's notes there explain what changed and what to do when you upgrade; the [upgrade guide](Updating%20the%20solution) covers the process and any database changes.

## Good to know

- **Copilot adoption reporting lives in the portal.** The Copilot Adoption page replaces the requested Power BI version of the adoption report ([#261](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/261)), which is deprecated. The other Power BI templates, such as [Activity & Usage Analytics](Analytics), are unaffected.
- **Cost and value figures come from different sources, so read them separately.** Credit estimates derived from the audit log are not a bill; billed consumption needs its own import; and Copilot Adoption's time-saved figures are modelled hours, never currency or measured productivity. See [Copilot analytics](Copilot#good-to-know-about-cost-and-value-figures).
- **This is an open-source community project** of the [Microsoft 365 & Power Platform Community (PnP)](https://pnp.github.io/), provided as-is under the MIT licence. Ask questions and report problems as [GitHub issues](https://github.com/pnp/Microsoft365-Analytics-Insights/issues).

## Related projects in this repository

* [Telemetry Service](Telemetry%20Service): the private dashboard the project team uses to see which versions, solutions and workloads are in use, from the anonymous statistics that deployments send by default.
