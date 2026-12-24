# Tabular model editor feature comparison

Compare **Tabular Editor 3** Desktop, Business and Enterprise with **Death 2 Tabular 3.0.0** for Windows. The first three columns use [Tabular Editor’s edition guide](https://docs.tabulareditor.com/en/getting-started/editions.html). The last column covers the [3.0.0 release](https://github.com/gdeckler/Death2Tabular3/releases/tag/v3.0.0).

**3.0.1 parity audit of the shipped 3.0.0 application** · [Feature tracking register](feature-register.csv)

The register preserves the original acceptance results and adds one audit record per comparison row, A01–A36 in table order. This is a documentation review of 3.0.0, not a new binary release. The 36 workflows include 28 marked Yes, four Limited, two Implemented pending live tests, one No and one Unverified. These counts describe coverage, not a weighted parity score.

**Start with where your model lives.** All four products can connect to Power BI Desktop. For a shared Fabric capacity, the choices in this table are Tabular Editor Enterprise and Death 2 Tabular 3. If you work with local BIM or TMDL files, Tabular Editor Business is also an option, subject to the model restrictions below.

**Yes** means the named workflow is included. **Limited** means the scope differs as explained below. **No** indicates a documented exclusion or confirmed absence. **Implemented** means the client path exists and passed offline checks, with a live environment test pending. **Unverified** means we could not confirm that specific built-in workflow. Custom scripts, add-ons and separate products are outside this comparison.

## Model sources and deployment

| Workflow | TE Desktop | TE Business | TE Enterprise | Death 2 Tabular 3 |
|---|:---:|:---:|:---:|:---:|
| Connect to an open Power BI Desktop model | Yes | Yes | Yes | Yes |
| Edit BIM files and TMDL folders offline | No | Limited | Yes | Yes |
| Connect to Power BI Premium Per User via XMLA | No | Yes | Yes | Yes |
| Connect to Fabric or Power BI Premium capacity via XMLA | No | No | Yes | Yes |
| SQL Server Analysis Services (SSAS) Tabular, Developer or Standard | No | Limited | Yes | Yes |
| SSAS Tabular, Enterprise | No | No | Yes | Yes |
| Azure Analysis Services, Developer or Basic | No | Limited | Yes | Implemented |
| Azure Analysis Services, Standard | No | No | Yes | Implemented |
| Synchronize a local project with a development database | No | Limited | Yes | Limited |
| Deploy to a supported Power BI workspace | No | Yes | Yes | Yes |
| Edit Direct Lake tables | No | No | Yes | Limited |

- **TE Business** supports eligible files and development databases. Analysis Services models with perspectives or multiple partitions per table require Enterprise. The vendor lists exceptions for Power BI Desktop and Premium Per User.
- **Confirmed connections.** The project owner reports live tests with SSAS Standard and Enterprise, Fabric capacities and semantic models in the Power BI service. The 3.0.0 release checks also recorded a local SSAS query and paired queries against a Fabric hybrid model. These tests establish connectivity for the tested scenarios. They do not cover every SKU, identity or write operation.
- **Azure Analysis Services (AAS).** The desktop and companion recognize `asazure://` addresses and route Microsoft Entra authentication. The cloud connection tests passed offline. No live AAS session was documented. Test sign-in, catalog discovery, model open, a known DAX result and reconnect on a real endpoint. Verify writes separately in a disposable database. [Microsoft’s connection guide](https://learn.microsoft.com/en-us/azure/analysis-services/analysis-services-connect) explains endpoint naming. [Basic tier](https://learn.microsoft.com/en-us/azure/analysis-services/analysis-services-overview) excludes perspectives, multiple partitions and DirectQuery.
- **Workspace sync.** Death 2 Tabular links an existing development catalog and tracks pending revisions. The UI marks this workflow experimental. Verify drift detection, recovery and repeat synchronization before relying on it for routine publication.
- **Direct Lake.** The editor validates source identities and supports adding an entity partition to a compatible writable model. Offline mapping checks and a live hybrid-table query do not establish the full Direct Lake edit and deployment cycle.
- **All products** depend on the Microsoft service tier, enabled endpoints, compatibility level and user permissions. A successful connection does not guarantee deployment or refresh rights.

## Editing and analysis

These rows apply once the edition can open the model. A live query, preview or pivot also needs a compatible engine.

| Workflow | TE Desktop | TE Business | TE Enterprise | Death 2 Tabular 3 |
|---|:---:|:---:|:---:|:---:|
| Edit measures, columns and relationships | Yes | Yes | Yes | Yes |
| DAX completion and syntax assistance | Yes | Yes | Yes | Yes |
| Execute DAX queries and inspect result grids | Yes | Yes | Yes | Yes |
| Debug DAX expressions | Yes | Yes | Yes | Yes |
| Edit multiple measures in a DAX script | Yes | Yes | Yes | Yes |
| Work with DAX user-defined functions | Yes | Yes | Yes | Yes |
| Manage DAX packages | Yes | Yes | Yes | Limited |
| Explore DAX object dependencies | Yes | Yes | Yes | Yes |
| Inspect relationships in diagrams | Yes | Yes | Yes | Yes |
| Edit perspectives and translations on eligible models | Yes | Yes | Yes | Yes |
| Preview table data and explore pivot grids | Yes | Yes | Yes | Yes |
| Run Best Practice Analyzer rules | Yes | Yes | Yes | Yes |
| Run C# scripts and macros | Yes | Yes | Yes | Yes |
| Refresh with temporary overrides | No | Yes | Yes | Yes |
| Automatic metadata backup on live save and replacement deployment when configured | No | Yes | Yes | Yes |
| Import Databricks metric view definitions | No | No | Yes | Limited |
| Built-in assistant connected to an external AI provider | Yes | Yes | Yes | No |
| Local Model Context Protocol (MCP) server | Yes | Yes | Yes | Yes |
| Central AI provider and MCP tool restrictions | No | No | Yes | Unverified |

- **Backups.** Choose a backup folder first. Live save and replacement deployment write and verify metadata for the existing target before replacing it. A new database has no prior version to back up. The archive excludes data rows.
- **DAX packages.** The offline catalog supports version selection, dependency checks, conflict decisions and removal. Online registry discovery and updates are outside this evidence.
- **Metric views.** The importer accepts a subset of YAML or a catalog JSON snapshot and previews translated objects. Live Databricks catalog discovery and full Semantic Bridge compatibility remain unverified.
- **Assistant and governance.** The built-in assistant simulates proposals offline. The optional local MCP listener uses session permissions. Local grants do not establish centrally enforced provider and tool policies.
- **DAX debugging.** Offline traces support expression review. Data-dependent values require a live engine. Shared feature names do not imply identical APIs, supported expressions or script compatibility.

## Six guided Model analysis workflows

In Death 2 Tabular, choose **Tools → Model analysis**. [Download Guided Learning for 3.0.0](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.0/GuidedLearning_3.0.0.zip), extract the ZIP and open **Test-guide.html**. The numbers below match the exercises. Only exercise 31 needs a live connection.

| Built-in workflow | TE Desktop | TE Business | TE Enterprise | Death 2 Tabular 3 |
|---|:---:|:---:|:---:|:---:|
| 28. Trace a measure through a local PBIR report to affected visuals | Unverified | Unverified | Unverified | Yes |
| 29. Preview a three-way BIM merge from a common base and two revisions | Unverified | Unverified | Unverified | Yes |
| 30. Test whether expected results catch an intentionally changed aggregate | Unverified | Unverified | Unverified | Yes |
| 31. Alternate timed DAX pairs and check that results agree | Unverified | Unverified | Unverified | Yes |
| 32. Trace supported Power Query M expressions to physical source columns | Unverified | Unverified | Unverified | Yes |
| 33. Compare saved revisions and export newly introduced findings as SARIF | Unverified | Unverified | Unverified | Yes |

For example, [Tabular Editor’s DAX dependencies](https://docs.tabulareditor.com/en/how-tos/scripting-work-with-dependencies.html) show references between model objects. Exercise 28 also reads report visual definitions. Likewise, running a best-practice scan and identifying only findings introduced since a baseline are separate tasks.

Report scans can leave coverage gaps. Merge previews cover supported changes and may flag conflicts. Dynamic M expressions can remain unresolved. Review these results before editing or deploying a model.

## References

- [Tabular Editor 3 edition restrictions and common features](https://docs.tabulareditor.com/en/getting-started/editions.html)
- [Death 2 Tabular 3 user manual](README.md) and [3.0.0 guided exercises](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.0/GuidedLearning_3.0.0.zip)

This comparison was prepared by the Death 2 Tabular project. It describes documented workflows and available release checks. It is not an independent benchmark. Vendor editions may change.
