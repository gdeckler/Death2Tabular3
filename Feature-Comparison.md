# Tabular model editor feature comparison

Compare **Tabular Editor 3** Desktop, Business and Enterprise with **Death 2 Tabular 3.0.0** for Windows. The first three columns use [Tabular Editor’s edition guide](https://docs.tabulareditor.com/en/getting-started/editions.html). The last column covers the [3.0.0 release](https://github.com/gdeckler/Death2Tabular3/releases/tag/v3.0.0).

**Start with where your model lives.** All four products can connect to Power BI Desktop. For a shared Fabric capacity, the choices in this table are Tabular Editor Enterprise and Death 2 Tabular 3. If you work with local BIM or TMDL files, Tabular Editor Business is also an option, subject to the model restrictions below.

**Yes** means the named workflow is included. **Limited** means the scope differs as explained below. **No** indicates a documented edition exclusion. **Unverified** means we could not confirm that specific built-in workflow. Custom scripts, add-ons and separate products are outside this comparison.

## Model sources and deployment

| Workflow | TE Desktop | TE Business | TE Enterprise | Death 2 Tabular 3 |
|---|:---:|:---:|:---:|:---:|
| Connect to an open Power BI Desktop model | Yes | Yes | Yes | Yes |
| Edit BIM files and TMDL folders offline | No | Limited | Yes | Yes |
| Connect to Power BI Premium Per User via XMLA | No | Yes | Yes | Yes |
| Connect to Fabric or Power BI Premium capacity via XMLA | No | No | Yes | Yes |
| SQL Server Analysis Services (SSAS) Tabular, Developer or Standard | No | Limited | Yes | Yes |
| SSAS Tabular, Enterprise | No | No | Yes | Unverified |
| Azure Analysis Services, Developer or Basic | No | Limited | Yes | Unverified |
| Azure Analysis Services, Standard | No | No | Yes | Unverified |
| Synchronize a local project with a development database | No | Limited | Yes | Limited |
| Deploy to a supported Power BI workspace | No | Yes | Yes | Yes |
| Edit Direct Lake tables | No | No | Yes | Limited |

- **TE Business** supports eligible files and development databases. Analysis Services models with perspectives or multiple partitions per table require Enterprise. The vendor lists exceptions for Power BI Desktop and Premium Per User.
- **Death 2 Tabular** supports local SSAS Tabular and Power BI XMLA connections. The SSAS row describes the connection workflow. We have not certified every server edition. Workspace synchronization targets an existing development catalog and is experimental. Fabric and composite review can inspect Direct Lake metadata. Full Direct Lake authoring is unverified.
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
| Automatic metadata backup on both save and deployment | No | Yes | Yes | Limited |
| Import Databricks metric views through Semantic Bridge | No | No | Yes | Limited |
| AI assistant connected to a model provider | Yes | Yes | Yes | Limited |
| Local Model Context Protocol (MCP) server | Yes | Yes | Yes | Yes |
| Central AI provider and MCP tool restrictions | No | No | Yes | Unverified |

Death 2 Tabular provides package tools and a metric view translation preview. Compatibility with Tabular Editor’s package manager and full Semantic Bridge import is unverified. Death 2 Tabular supports backup and recovery for selected file and deployment operations. Its offline assistant simulates proposals. The local MCP listener is optional. The DAX debugger can trace expressions offline, while data-dependent values require live evaluation. Shared feature names do not imply identical APIs, supported expressions or script compatibility.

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
