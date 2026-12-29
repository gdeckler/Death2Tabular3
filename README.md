# Death 2 Tabular 3

**Version 3.0.4 · Windows x64 · Desktop editor and command-line tools**

Edit Power BI and Analysis Services tabular models, write and debug DAX, and review changes before you save. New installations include a 60-day trial. A perpetual license activates offline under **Help → License**.

**[Download Setup.exe](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.4/Setup.exe)** · [Release notes and checksums](https://github.com/gdeckler/Death2Tabular3/releases/tag/v3.0.4) · [Get a license](https://death2software.com) · [Send feedback](https://github.com/gdeckler/Death2Tabular3/issues)

### Start here

1. For a new installation, download **Setup.exe**. To upgrade from 3.x, choose **Help → Check for updates** or use the installer. Close the editor before setup and keep the same installation scope to carry over your activation and trial dates. Death 2 Software signs the installer with a self-signed certificate. Check its SHA-256 digest against the release notes before running it.
2. [Download Guided Learning for 3.0.1](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.1/GuidedLearning_3.0.1.zip), extract the entire ZIP and open **START-HERE.txt**. The kit includes 33 exercises, an interactive 19-check walkthrough, a DAX quickstart, the user manual and practice files.
3. Open a copy of `Models/01-Sales.bim` with **Ctrl+O**. Select **Sales → Amount Band** and choose **Model → Trace selected measure offline**. Press **F11** to follow the formula. Choose **Guide Me** in a tool for step-by-step help.

### What changed in 3.0.4

- **Open a Power BI or Fabric model by name.** Choose **File → Open from Power BI / Fabric** or **Browse workspaces** on the welcome screen. Choose **Sign in**, select a workspace, choose **Show models**, then select a model and choose **Open semantic model**. You can inspect the snapshot in TOM Explorer without typing an XMLA endpoint.
- **Sign in through Windows.** Select a Microsoft work or school account in the Windows account picker. If the model connection asks again, choose the same account. Your organization may require approval for workspace discovery. You can still enter a known XMLA endpoint in Live DAX.
- **Run a query in Live DAX.** Choose a model, write DAX, then press **F5** to see results below the editor. Use **Query options** for row limits and IntelliSense, **Editor tools** for editing commands and **Result details** to check which model answered the query.

Setup prepares the Microsoft clients and installs the Visual C++ x64 runtime when needed. Use Internet access or an [offline package source](#offline-client-packages) for first setup. **Help → System Diagnostics** checks the components and tests sign-in. See [Power BI and Fabric connection setup](#prepare-power-bi-and-fabric-connections).

Version 3.0.2 also fixed menus in smaller windows and added alphabetical sorting within each level of TOM Explorer.

### Learn the new workflows

| I want to… | Start here |
| --- | --- |
| Open a Power BI or Fabric semantic model | [Browse workspaces](#open-from-power-bi--fabric) or [connect directly in Live DAX](#live-dax-and-connections) |
| Find the equivalent of a familiar command | [Coming from Tabular Editor 3](#coming-from-tabular-editor-3) · 57 task mappings |
| Inspect an existing measure | [DAX debugger](#dax-debugger) or [download the worked guide](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.1/Debug-an-existing-measure.md) |
| Try the changes in 3.0.1 | [Download the interactive 19-check checklist](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.1/Acceptance-3.0.1.html) and open it locally. The sample files are in Guided Learning. |
| Add or remap a Direct Lake table | [Direct Lake tables and mappings](#direct-lake-tables-and-mappings) |
| Review the results of a Fabric deployment | [Fabric deployment confirmation](#fabric-deployment-confirmation) |
| Compare editions | [Feature comparison for the previous 3.0.0 release](Feature-Comparison.md) |

### What changed in 3.0.1

- **Workspace and help.** Move tool windows independently, recover hidden panes and follow the active tool with Guide Me.
- **DAX and pivots.** Trace supported inline aggregates, inspect filter changes and iterator rows, and return to the selected pivot after drilling through.
- **Model changes.** Preview Direct Lake bindings, map renamed SQL columns and review which measures a script processed or created. The Best Practice Analyzer separates filtered counts and checks model and perspective captions individually.
- **Other workflows.** Explore the metric view translation example, review DAX function packages and inspect assistant requests before sending them.

## User manual

- [Getting started](#getting-started)
- [Coming from Tabular Editor 3](#coming-from-tabular-editor-3)
- [Assistant and local MCP review](#assistant-and-local-mcp-review)
- [DAX function library](#dax-function-library)
- [Direct Lake tables and mappings](#direct-lake-tables-and-mappings)
- [Metric view translation preview](#metric-view-translation-preview)
- [Fabric deployment confirmation](#fabric-deployment-confirmation)
- [Installation](#installation)
- [Open, save and reopen](#open-save-and-reopen)
- [Model tree and properties](#model-tree-and-properties)
- [Search Results](#search-results)
- [Expression Editor and DAX](#expression-editor-and-dax)
- [Review model changes](#review-model-changes)
- [Dependency explorer and diagrams](#dependency-explorer-and-diagrams)
- [Live DAX and connections](#live-dax-and-connections)
- [Import and deploy](#import-and-deploy)
- [Deploy to Power BI](#deploy-to-power-bi)
- [Translations and perspectives](#translations-and-perspectives)
- [Best Practice Analyzer](#best-practice-analyzer)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [C# scripting reference](#c-scripting-reference)
- [CLI reference](#cli-reference)
- [Installation and recovery](#installation-and-recovery)
- [License and activation](#license-and-activation)
- [Measure scripts and code actions](#measure-scripts-and-code-actions)
- [Query grids and preview](#query-grids-and-preview)
- [DAX debugger](#dax-debugger)
- [Refresh and storage](#refresh-and-storage)
- [Model analysis](#model-analysis)
- [Report impact](#report-impact)
- [Merge models](#merge-models)
- [Mutation tests](#mutation-tests)
- [Compare performance](#compare-performance)
- [Source lineage](#source-lineage)
- [Review findings and local CI](#review-findings-and-local-ci)
- [Additional model tools](#additional-model-tools)

## Getting started
Death 2 Tabular 3 user manual | Windows desktop and CLI | 3.0.4
### Using the editor
Use File > Open from Power BI / Fabric to pick a workspace and semantic model. For a direct server connection in Live DAX, choose Open model snapshot to load TOM Explorer and Properties. Merely selecting a query catalog does not load the editable model. Choose an object in the tree to edit its expression and attributes. Use + DAX query for a query document. The query target can differ from the open model. Verify both names before running a query. Use Focus query to hide the side panes, or View > Restore layout to reset splitters and return to the model without closing drafts.
### Find your way around 3.0.4
Start Death 2 Tabular 3 from the Windows Start menu. The left rail has three sections. Use Workspace to open a model or query, Model to edit objects, and Validate to check your work. Small windows keep the same commands in the menu and toolbar. When a menu is taller than the window, scroll over it with the mouse wheel or drag its scrollbar to reach the remaining commands. Choose Editor tools in a compact formula pane to open the editing commands. Drag pane dividers to give an editor more space.

### Practice with Guided Learning
Download [GuidedLearning_3.0.1.zip](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.1/GuidedLearning_3.0.1.zip) from the 3.0.1 release and extract the entire folder. Open START-HERE.txt for the exercise map. Try Acceptance.html for the 19 guided checks. For a first measure trace, open a copy of Models/01-Sales.bim and select Sales > Amount Band in TOM Explorer. Choose Model > Trace selected measure offline. Press F11 to follow an expression and Stop and return when finished. Use the separate debugger guide for worked examples of live values and evaluation context.

### Move and recover tool windows
Open Model analysis, Direct Lake, Preferences or another tool. Drag the Windows title bar to a second monitor and resize the window using its edges. You can keep several tools open while you use the editor. Select Keep on top to leave one above other apps, then clear it when you finish. The editor remembers each tool's normal size and position for this session.

Use View > Tool windows and choose an open tool to bring it forward. If you disconnect a monitor, choose Bring all tools to this display. Use View > Restore layout separately to recover the model tree, properties and editor panes.

Close a tool with its own X. A pending confirmation in the editor can pause changes in other windows. Complete that prompt before continuing. Save, discard, sign-in and file selection prompts keep their own controls.

### Guide Me
Choose Guide Me on a tool or dialog, the navigation rail or Help menu. Its separate window follows the active tool, including the selected Direct Lake operation. Clear Keep on top if you want other windows to cover it. Browse topics to search by task. Choose Follow active tool to resume, or click Guide Me on another tool. Close guide leaves your model and draft alone. Standard Windows file pickers use their normal controls.

## Coming from Tabular Editor 3
Use this task guide to find the corresponding workflow in Death 2 Tabular 3 (D2T). It uses the default English commands. Availability depends on the model, permissions, connection and edition. Some tasks take a different route or have a narrower scope.

In the app, open Help > Coming from Tabular Editor 3 and type a task, command or shortcut in Filter tasks. In the GitHub README use Ctrl+F. Press Ctrl+Shift+P in D2T to find a tool. If a query tab has a connection but the model tree is empty, choose Open model snapshot. If panels are hidden, choose View > Restore layout.

### Connect and organize your workspace

| Task | Tabular Editor 3 | Death 2 Tabular 3 |
| --- | --- | --- |
| Start from Power BI Desktop | Open the report, then launch Tabular Editor from External tools. | On the same ribbon, choose Death 2 Tabular 3. Check the report name and editing restrictions before making changes. |
| Create a blank model | Create a new model and select the target compatibility level. | Choose File > New model (Ctrl+N). Select a compatibility level supported by your target. Save a local copy before deploying. |
| Back up before changing a live model | Set metadata backup locations for Save and deployment in Preferences. | Choose File > Preferences > Choose backup folder. Use a private writable folder. The backup protects metadata only. A backup failure can block a live save or replacement. |
| Find an object | Filter TOM Explorer and choose a search mode. | Type part of the name in the tree filter. Use View > Search Results to choose Child Items, Parent Items or Flat Results. Clear the filter to restore the tree. |
| Open a BIM file | Use Ctrl+O and choose the model file. | Use File > Open file (Ctrl+O). Use File > Open BIM as if you need to specify Analysis Services or Power BI / Fabric. |
| Open or save TMDL | Open the model folder or save the project as a folder. | Use File > Open folder. To write a copy use File > Save TMDL folder. Check File > TMDL file layout before reorganizing a project. |
| Connect to SSAS | Press Ctrl+Shift+O, choose the server and open the database. | Use File > Open from server (Ctrl+Shift+O). In Live DAX, specify the instance and catalog, then Open model snapshot to edit metadata. |
| Connect to Fabric or Power BI | Open a model using the workspace XMLA endpoint and Microsoft sign-in. | Choose File > Open from Power BI / Fabric. Sign in, select a workspace, choose Show models, then select a model and choose Open semantic model. |
| Find the tree, formula and properties | Show TOM Explorer, Expression Editor and the Properties pane. | Choose View > Restore layout, then select a measure in TOM Explorer. The expression is above Properties. Use All properties for the complete inspector. |
| Recover a tool window | Choose Window > Default layout to restore the standard arrangement of tool panes. | Choose View > Tool windows to focus an open window. Choose Bring all tools to this display after disconnecting a monitor. Drag the title bar to move a tool. Use View > Restore layout for editor panes. |
| Keep a working database in sync | Bind a workspace database to the project and synchronize changes. | Open Model > Workspace recovery on a local project. Enter an existing disposable development catalog and use Link and compare. For later changes use Connect and compare. Review drift and confirm publication separately from Save. |

### Edit the model

| Task | Tabular Editor 3 | Death 2 Tabular 3 |
| --- | --- | --- |
| Add a measure | Select a table and create a measure from TOM Explorer. | Select the table, then Model > Create new > Measure. Set the name and DAX, then Accept edit. Review before saving. |
| Import source tables | Run the table import wizard, select a source and review the schema. | Choose Model > Import Tables. Check the source and credentials, select tables, review the proposed columns and partitions, then confirm. Check refresh separately. |
| Compare an existing SQL source | Choose Model > Update schema (all tables) or Update table schema on a table. | In TOM Explorer, right-click the SQL data source and choose Compare SQL source schema. Review each table, map renamed fields and confirm any removals. Apply once and check the changes before saving. |
| Add a calculated table or column | Create a calculated object and write its DAX expression. | Use Model > Create new > Calculated table. For a column, select the destination table first and choose Calculated column. Review the expression and data type. |
| Create a hierarchy | Add a hierarchy to a table and assign its levels. | Select the table and choose Model > Create new > Hierarchy. Add levels in drill order and check the source column for each level. |
| Create a calculation group | Add a calculation group and its calculation items. | Choose Model > Create new > Calculation group on a supported model. Select the group and choose Calculation item from the same submenu. Review the item expression, order and format. |
| Create a role | Add a role and configure its model permissions and filters. | Choose Model > Create new > Role. Check permissions and table filters in Model metadata. Test access with an authorized restricted account before relying on the role. |
| Edit a partition | Select a partition in TOM Explorer and edit its source definition. | Expand the table and select the partition. For a new one, use Model > Create new > Partition. Check the storage mode and source expression before processing data. |
| Add a shared Power Query expression | Create a shared M expression and reference it in a partition. | Choose Model > Create new > Shared expression. Enter a name and M definition in Model metadata. Verify that the partition references the intended expression. |
| Rename an object | Select the object in TOM Explorer and press F2. | Press F2 in TOM Explorer. Inspect dependent expressions after renaming, especially when formula fixup is disabled. |
| Change visibility | Use Make invisible or Make visible on the tree selection. | Select the object and use Hidden in Properties or IsHidden in All properties. Use the selection visibility command for supported batches. |
| Reveal hidden objects | Toggle hidden objects in TOM Explorer with Ctrl+6. | Focus TOM Explorer and press Ctrl+5. This changes the tree filter only. |
| Inspect dependencies | Use View dependencies (Shift+F12) and follow the tree selection. | Choose View > Dependency explorer. Enable Track selection. Upstream lists inputs and Downstream lists dependents. Turn tracking off to pin the starting object. |
| Peek or navigate | Place the text cursor in a reference. Alt+F12 previews it and F12 navigates. | In a measure expression, click inside the referenced name and choose Peek definition or press Alt+F12. Close peek keeps the draft. F12 jumps to the definition and Alt+Left goes back. |
| Edit relationships | Open a diagram, select the connector and inspect the endpoints. | Open View > Relationship diagrams. Add the tables and select the relationship. Check the columns, direction, cardinality and active state. |
| Manage perspectives | Select a perspective and edit object membership. | Open View > Perspectives and translations. Choose the perspective and check the objects that should appear. Verify the result in the tree. |
| Translate captions | Select the culture and edit the translated metadata. | Open View > Perspectives and translations, choose the culture and set captions. Use Translation > Import translations or Export translations for a file round trip. |
| Add or remap a Direct Lake table | Use Direct Lake tooling to select a source entity and review its mappings. | Choose Model > Direct Lake tables and mappings. Select Add table or Edit binding, verify the named M source and enter the exact physical names and types. Review, stage, then save. The physical entity must already exist. |

### Write and test DAX

| Task | Tabular Editor 3 | Death 2 Tabular 3 |
| --- | --- | --- |
| Start a query | Open a new DAX query document and connect it to a model. | Choose + DAX query or File > New > DAX query. Select the server and catalog for this tab. The query can target a different model from the editor. |
| Get IntelliSense | In a DAX editor press Ctrl+Space. | Click inside the code field and press Ctrl+Space. In Live DAX choose Query options > Load IntelliSense for the current catalog. Confirm View > Automatic IntelliSense for suggestions while typing. |
| Test a role or identity | Choose an impersonation option for a connection where permissions allow it. | In Live DAX choose Show connection settings > Query identity and roles. Set Roles, Effective user or CustomData as appropriate. Rerun the query and verify the actual returned data. Changing the requested identity clears old results. |
| Create a DAX function | Create a model function or try DEFINE FUNCTION in a query on a supported engine. | Use Model > Create new > User-defined function on a compatible model at level 1702 or higher. A DEFINE FUNCTION in Live DAX lasts only for that query. Engine support varies. |
| Compare result sets | Run multiple EVALUATE statements and select each result grid. | In one Live DAX tab, run the complete document. Choose Result 1 or Result 2 and expand Sort and filter. Clear filters before comparing row counts. |
| Export query results | Export the selected grid to a CSV or Excel file. | Choose the result grid and open Export rows. Set the displayed range and choose Export TSV. Import the file as tab-separated text. Filters and sort order affect the export. |
| Run a query | Use F5 in the query editor and examine the result grid. | Use Run query or F5. Test with EVALUATE ROW("Answer", 6 * 7) and verify 42. Check row limits before interpreting totals. |
| Debug a result | Use Debug cell on a supported result and inspect the evaluation context. | Select a measure or supported aggregate value, choose Debug result cell and verify the root with the engine. For a local draft use Trace query offline. Local tracing covers supported expressions only. |
| Trace a measure | Open a measure in the DAX debugger and step through its evaluation. | Select the measure, then Model > Trace selected measure offline. Step through calls. Use a live evaluation to verify values that need engine context. |
| Edit several measures | Use a DAX Script and apply all definitions or the selection. | Choose File > New > DAX measure script. Bind it to the open model. F5 applies all and F8 applies selected complete definitions. Review before synchronizing. |
| Format or comment | Format DAX with F6. Use Ctrl+K and Ctrl+U for comments. | In a focused DAX editor use Format locally or F6. Use Ctrl+Shift+C and Ctrl+Shift+U to add and remove comments. Format online sends text to the formatter. |
| Extract a measure | Use code actions on a supported subexpression. | Select a supported aggregate in an accepted measure, press Ctrl+period and open Extract or inline a measure. Review the script before applying. |
| Preview rows | Use Preview data on a table. | Select a table or column, then View > Table preview (Ctrl+R). Verify the connection, selected columns and row limit. |
| Build a pivot | Create a Pivot Grid, then drag fields to rows, columns and values. | Use Model > Pivot analysis. Choose axes, measures and filters, then run against the intended catalog. Drillthrough depends on the selected cell and server. |
| Manage reusable functions | Open DAX Package Manager, select a package and review the version. | Choose Model > DAX function library > Browse DAX Lib. Search, choose a version and select Download and preview. Review dependencies and local edits. Apply the batch on a local Power BI model at level 1702 or higher, then Save. |

### Check, automate and deploy

| Task | Tabular Editor 3 | Death 2 Tabular 3 |
| --- | --- | --- |
| Analyze best practices | Press F10 and inspect the active rules and findings. | Choose Tools > Best Practice Analyzer (F10 outside the debugger). If no custom rules are active, select Run built-in checks. Use Inspect on a finding. Compare the active rules before comparing totals. |
| Run C# | Open a C# script and run it on the selected model objects. | Choose File > New > C# script. Check the tree selection and script before pressing F5. Use a disposable copy for unfamiliar code. |
| Record a macro | Start recording, make edits and inspect the generated script. | Choose View > Macro recorder and shortcut. Record visibility, measure renames or display folders. Stop, check for gaps and review the generated C# before assigning a shortcut. |
| Review changes before saving | Inspect changed objects and pending edits, then save the intended document. | Use Accept edit, then View > Review model changes and Refresh before Save. Saving resets the comparison baseline. Use a backup to compare against a previous save. |
| Undo a batch | Focus TOM Explorer and press Ctrl+Z for a model change. | Click in the model tree, then use Ctrl+Z or Ctrl+Y. In a text field the same shortcuts affect typing. Verify the selected object before saving. |
| Plan a refresh | Use refresh options or an advanced refresh profile on the target model. | Choose Model > Refresh planner, inspect scope, partitions and temporary overrides. Review the generated request and confirm the destination before running. |
| Inspect storage | Review model memory, column cardinality and size statistics. | Choose View > Storage statistics. Confirm the source and permissions before collecting engine statistics. |
| Deploy to a server | Open the deployment wizard with Ctrl+Shift+D and review the target. | Choose Model > Deploy. Verify the server, catalog, create or replacement mode and backup location. Read the preview before submission. |
| Deploy to Power BI | Use the deployment wizard with a writable XMLA endpoint. | Choose Model > Deploy to Power BI. Confirm the workspace and semantic model. If the outcome is uncertain, read back the target before retrying. |
| Work with an assistant | Configure a provider and decide what it may access. | Choose Model > Assistant and local MCP review > Connected assistant. Enable it, choose a provider, preview the exact message and select Send once. Review a reply before opening any draft. Offline assistant needs no provider. |
| Connect a local MCP client | Open Tools > MCP Server and configure permissions for the intended client. | Choose Model > Assistant and local MCP review > Local MCP. Enter a client ID, grant only required actions and start the listener. Review requests and finish with Stop and revoke. |
| Review a Databricks metric view | Use Import from Metric View YAML with the required Databricks host and HTTP path. | Choose Model > Metric view translation preview. Select Four-table example or choose My files and supply the definition and a compatible local snapshot. Choose Translate and review. This workflow covers a subset and makes no live Databricks connection. |
| Find guidance | Use the documentation for the active editor or tool. | Press F1 for the manual. Select Guide Me in a tool window for a separate step-by-step guide. Use Browse topics to search and Follow active tool to return. |

### Reference
The commands above are workflow equivalents. Shortcuts can change with focus or preferences. For a command missing in D2T, check the active editor, model compatibility, connection type and policy restrictions first.

[Tabular Editor 3 user interface and layouts](https://docs.tabulareditor.com/te3/views/user-interface.html)
[Tabular Editor 3 keyboard reference](https://docs.tabulareditor.com/en/references/shortcuts3.html)
[Tabular Editor DAX scripts](https://docs.tabulareditor.com/en/features/dax-scripts.html)
[Tabular Editor DAX queries](https://docs.tabulareditor.com/te3/features/dax-query.html)
[Tabular Editor metadata backup](https://docs.tabulareditor.com/en/how-tos/metadata-backup.html)
[Tabular Editor MCP server](https://docs.tabulareditor.com/en/features/mcp-server.html)
[Tabular Editor Best Practice Analyzer](https://docs.tabulareditor.com/en/features/Best-Practice-Analyzer.html)

## Assistant and local MCP review

Open Model > Assistant and local MCP review with a model open. Choose one tab. Each requires a separate opt-in. No AI provider is bundled. Close the window or stop the active session before switching tasks. An administrator can restrict these tools.

### Connected assistant
1. Choose Enable for this model. For Local server enter the port of a trusted service on 127.0.0.1 that accepts requests at /v1/chat/completions. The llama.cpp and Ollama buttons fill in common ports. They do not start a server. For HTTPS provider enter the complete chat/completions URL. Use the exact Model ID from the service.
2. Choose Explain for text guidance or Draft DAX for a query. For example, ask for a DAX query that returns a single row with an Answer of 42. The question is sent as typed. Avoid confidential content. Optionally include the compatibility level and counts of tables and measures. No names, data rows, expressions or connection details are added automatically.
3. Choose Preview request. Verify the provider address, model, instructions and message. Back without sending lets you edit it. Only supply a bearer token for a trusted HTTPS destination and only in the masked input. Choose Send once when ready. The provider may retain messages or charge for usage. Cancelling stops the local wait and cannot recall a sent message.
4. Review the answer. Choose Reject reply or keep the guidance for this session. A DAX answer starting with EVALUATE can open in a new tab without running. Check the text, intended catalog and credentials before executing it. Changing the model or query target may require a fresh review.
5. Stop and clear ends the session. Local audit file shows the path to the decisions recorded on your computer. The audit records event times, actions and digests. It omits question text, replies and bearer tokens.

### Offline assistant
Choose Enable assistant for this model. Model summary reads the local counts. Check a DAX draft accepts a query that you supply, with no execution. Rename a measure lets you select the measure, propose a name and compare the affected expressions before approval. Dismiss cancels the proposal. Use model Undo for an applied rename. Choose Disable assistant when done.

### Local MCP
Enter the trusted local client ID and allow only the necessary actions. Choose Start loopback listener. Provide the endpoint and session token only to the intended client. Review changes individually. C# draft proposals require a dedicated review draft and do not execute code. Reject unexpected proposals. Choose Stop and revoke when finished.

## DAX function library

Use Model > DAX function library to review reusable DAX functions in a model. Open an editable, local Power BI model at compatibility level 1702 or higher to install, change or remove packages. Make a copy before updating a model that other people use.

### Install and test a package
1. On Browse DAX Lib, enter a package name, for example DaxLib.SVG, and select Search DAX Lib. Search sends the words you enter to api.daxlib.org. Version and download requests send package names and versions. They do not send your model.
2. Select Choose version, check the stable release and choose Download and preview. Open a function to read the proposed DAX. Review dependency versions, descriptions and any changes to hidden functions.
3. For a conflict, choose Keep mine to preserve your local version or Overwrite to use the package version. Choose Update preview and review the resulting batch again. Discard changes cancels the preview.
4. Choose Apply reviewed batch locally. Open Model functions to check the definitions. Test on a compatible engine before relying on a new function. Use model Undo to reverse the batch, or Save to keep it.

### Update, remove or work offline
Installed lists packages for this model. Find an update fills in the search term. Choose Search DAX Lib to go online, select the new release and review the differences. Preview removal shows what will be removed and what will remain. Verify the remaining dependencies and any locally changed functions, then choose Apply reviewed removal.
Use Local catalog to open an existing trusted catalog file when offline or when public downloads are disabled. Select the available packages and choose Preview changes. If a required dependency is missing, get a complete catalog before trying again. The contents of the model stay unchanged until you approve a batch.

## Direct Lake tables and mappings
1. Choose File > Open from Power BI / Fabric, sign in, select the workspace, then choose Show models and open the semantic model. Open an editable model at compatibility level 1604 or higher with a named M source expression. A connected query tab by itself is insufficient.
2. Choose Direct Lake on the rail or Model > Direct Lake tables and mappings. Use Add table to create a semantic table over an existing entity. Select the appropriate shared expression. For a first binding, verify its definition and confirm by typing the exact expression name. Enter a unique model table name, schema if applicable, physical entity and one or more model column, physical column and data type combinations. Get exact identifiers and types from your source.
3. For an existing single-entity table, choose Edit binding to change the entity, change eligible physical mappings or add columns. Existing model column names, types and key mappings are protected. To exchange two physical mappings, use Swap columns and select two non-key columns of the same type.
4. Choose Review bindings, read each change and go back to correct any issues. Stage new table or Stage binding changes modifies the local snapshot. For a swap, review the source pairs and choose Stage column swap. Inspect the result in TOM Explorer. Undo and Redo are available before saving.
5. Choose Check live changes. If the model changed, reload and review again. Save commits all pending edits. Reopen the live model and check row counts and totals with a known query. These tools edit model metadata only. They neither create physical warehouse tables nor check every source column against the underlying storage.

## Metric view translation preview

Open an editable local model at compatibility level 1400 or higher, then choose Model > Metric view translation preview. Use a copy for practice. The preview runs locally. It never sends your definition or rows to Databricks.

### Try the four-table example

1. Start with a blank model so Sales, Region, Country and Product are available names. Select Four-table example and Translate and review. The model stays unchanged.
2. Choose Inspect tables and sample rows to see the first ten rows of each table. Follow Sales to Region, Region to Country and Sales to Product. Expand the groups under Total. North / A is 12, South / B is 18 and the unmatched A rows add 6. Total is 36 and Average is 9. There are six rows and four nonblank amounts.
3. Inspect the warnings. Some rows have no matching lookup. The unsupported window expression is omitted. Review the selected tables and rows, then choose Add local batch only if you intend to embed these samples. Undo removes the batch together. Save explicitly to keep it.

### Translate your files

Select My files. Choose a UTF-8 YAML definition or a catalog JSON object containing a definition string, followed by a UTF-8 local catalog snapshot. Definition and snapshot limits are 1 MiB and 12 MiB. The snapshot contains a tables array. Each table has schema, name, columns with name and type, and rows in column order. Use strings for nonblank cells and null for blanks. Supported types are int64, decimal(18,4), text, boolean and datetime. For a source named demo.dbo.Sales, enter demo.dbo as the snapshot schema and Sales as the table name.

The reader accepts a subset of versions 0.1 and 1.1. Use two spaces for top-level list items, four for their properties and another four per nested join. Each join needs one many-to-one equality or a single shared key in using. A nested reference such as region.country.Country follows the whole path. Use fields or dimensions to identify grouping columns. A different display name in the preview does not rename a physical column.

The translator recognizes direct numeric SUM, AVG, MIN and MAX, a column COUNT, COUNT(*) and COUNT(1). Check all omitted calculations. A missing lookup produces a blank group. Ambiguous keys, cycles, incompatible columns, duplicate lookup keys, unsupported filter clauses and one-to-many joins block import. The preview does not run arbitrary SQL or evaluate Databricks window functions.

The imported tables contain the actual snapshot rows in Power Query. Treat them as part of your model when saving, sharing or publishing. If a file or the model changes, run Translate and review again.

[Databricks metric view YAML reference](https://docs.databricks.com/gcp/en/uc-semantics/metric-views/yaml-reference)

## Fabric deployment confirmation
New Power BI service databases may receive a service GUID. The editor checks the exact name, compatibility and model metadata before confirming the new identity. Existing database replacements require the original identity. If you see OUTCOME_UNKNOWN, inspect the destination before attempting another deployment.

## Installation
### Install and start
Download Setup.exe from https://github.com/gdeckler/Death2Tabular3/releases/latest. Use the Windows x64 installer and close the editor before installing. Choose Just me for your Windows profile or All accounts for a shared installation and Power BI ribbon integration. Review the destination and terms. Launch Death 2 Tabular 3 from Start. The CLI is in the same folder.

The Windows publisher certificate is self-signed. Windows may report an unknown publisher. Verify the source and compare the installer SHA-256 with the release digest before running setup. Do not disable Windows security or import a new trust root. The updater verifies its own signed manifest separately.

To upgrade from an earlier 3.x version, choose Help > Check for updates or run [Setup.exe from the 3.0.4 release](https://github.com/gdeckler/Death2Tabular3/releases/download/v3.0.4/Setup.exe). Close the editor and keep the same installation scope. The installer preserves the existing license and original trial dates. Version 2.0.347 checks specifically for 3.0.0. If you use that route, check again from 3.0.0 to get the latest 3.x release. Earlier development builds require manual installation. Death 2 Tabular 2 is a separate application.

### Find the right workflow
Use the model tree to change definitions. Use Live DAX to query a running model. Use Tools > Model analysis to check report impact, merge revisions, test measures, compare performance, trace a column or review findings. Search this guide for the tab name to find a worked example.
The optional EnhancementSamples folder and review scripts are separate from setup. You can use your own model and report instead. When a walkthrough names a BIM file, look under EnhancementSamples\Model. The Report folder is beside Model. Work on a copy of the whole sample folder to preserve the relative report connection.
### Navigate the editor
Open a semantic model, select an object in the tree and edit its expression or properties. Press F1 to return to this offline guide. Search by a command, shortcut or task.
Press Ctrl+Shift+P or open Tools > Find a tool to locate editing, analysis and recovery commands. For trial status or a production code, choose Help > License.
### Try a measure rename
1. Use File > Open file to open a copy of a BIM file. Expand Model > Tables and choose a table with a measure.
2. Click the measure name, press F2, enter a new name and press Enter. Inspect a dependent expression to check its references.
3. Use Ctrl+Z and Ctrl+Y with the tree focused to undo and redo the rename. Choose File > Save as to keep a separate copy.
### Connect to a running model
Choose File > Open from server. Pick a local instance or enter a server address, choose a catalog and open the model. Use a copy for experiments. Saving a live model can change the server.
### First run
Install the application to start the 60-day trial. The desktop and CLI acquire two Microsoft Analysis Services packages per Windows account. For offline setup, see Installation and recovery.

## Open, save and reopen
### File formats
Use Open file for a BIM model or Power BI template. Use Open folder for a TMDL or split JSON model. To work on a PBIX, open the report in Power BI Desktop and connect to the running instance.
### Keep an original
Use File > Save as for a separate file, or Save TMDL folder or Save split folder for version control. Pick an empty destination for a first export. PBIT output requires a PBIT source to preserve the report package.
### Verify a change
After saving, use File > Reopen to read the saved file or folder again. Check names, DAX references and display folders. Keep a backup before converting formats. Use File > Recent files to return to a previous path.

For folder models, choose a backup folder outside the model in File > Preferences. Before saving, close other tools writing to the same folder. The editor reopens the staged model before replacing the original. Unrelated files follow a split table when its identity can be matched. Look under Preserved files/tables for notes from removed or unmatched table folders. Resolve file conflicts or save to a new folder.

To recover a folder backup, extract its ZIP to a new, empty directory. Open that copy and verify the tables, expressions and notes before replacing any files. If Windows stopped during a folder swap, preserve any neighboring .death2tabular-…-backup folder. Work on a copy and verify it before restoring. Live metadata backups open as detached models and do not include data rows.

## Model tree and properties
### Select and organize
Click an arrow to expand or collapse a branch. Click an object name to show its properties. Use Ctrl+click for several compatible objects and Shift+click for a range. Ctrl+A selects peers with the tree focused.
### Create or change an object
Right-click the destination and choose Create new, or use Model. The available choices depend on the selection, model compatibility and write access. For a measure, select the table, create the measure, name it and enter DAX.
### Edit nested properties
Expand a collection such as Annotations in Properties. Inspect the entries before changing a value. For display folders use a backslash between levels, for example Finance\Revenue.
### Clipboard
Focus the tree to copy model objects. Choose a compatible destination before pasting. Focus a text editor to copy or paste text instead. Review the names of new objects before saving.

## Search Results
Type in the model tree filter. View > Search Results controls how matches appear. You can change modes while a filter is active. Clearing it restores the normal tree.
### Child Items
Find individual objects and keep their hierarchy. Search for Amount to see matching columns and measures under their tables. A measure can also match its qualified name.
### Parent Items
Find a table or display folder and show its visible contents. Search for Sales to see columns such as Quantity inside a table named Sales. A child name alone does not select its entire parent.
### Flat Results
Show matches in one list without the surrounding tree. Use this to compare similarly named objects across tables. Enable View > Metadata columns to see more information.
### Troubleshooting
Ctrl+Shift+F pauses or restores the current filter. If a column or measure is missing, check the object type, Hidden objects, perspective and filter settings.

## Expression Editor and DAX
### Choose the expression
Select a measure or calculated object. Use View > Expression Editor to return from another editor. When more than one expression is available, check the expression selector before typing.
### IntelliSense
Use Ctrl+Space to request suggestions. View > Automatic IntelliSense controls automatic suggestions. Check the argument order in the function signature. For a measure on a Sales table with an Amount column, try this expression.

    SUM ( 'Sales'[Amount] )

### Edit and check
Use Ctrl+F to find text, Ctrl+H to replace and Ctrl+G to move to a line. Click Accept edit to stage the expression in the model. Inspect diagnostics and review the change before saving. F6 invokes the DAX formatter and Ctrl+F6 requests short lines. Check your data policy before using an external formatter.

## Review model changes
### Accept an edit before saving
1. Open a working copy of base.bim and select the Double measure. Note the current formula. Enter 42 and choose Accept edit. This updates the model in memory.
2. Choose View > Review model changes and click Refresh. Compare Saved and Current for Double. Clear the Object and Property filters with All objects and All properties if necessary.
3. Use Restore saved value when available or undo the model edit. Refresh again. The difference should disappear. To keep a real change, review it first and then save the model.
### Why the list is empty
Typing alone leaves an editor draft. Save writes the accepted model and resets the comparison. Refresh compares the current revision to the last save. It cannot retrieve an earlier saved version. Use a backup or version control for that comparison.
Export visible changes writes the filtered list. A list of changes is not a backup. Edit > Show history displays model actions. File > Check model files for changes checks the local source for external edits. Preserve your edits in a separate copy before reloading.
### Save the intended document
Ctrl+S depends on the active editor. Saving a DAX query writes query text. It does not publish a measure. File > Save all lets you review multiple documents. For local projects use File > TMDL file layout to inspect organization and File > Copy semantic model item for a separate item. Keep the destination outside your source folder.

## Dependency explorer and diagrams
### Follow a measure reference
Select a measure and choose View > Dependency explorer. Enable Track selection to follow the selected object. Upstream shows the objects used by the selection. Downstream shows objects that depend on it. Turn tracking off to hold the starting point while exploring other objects. Double-click a row or choose Go to item to navigate.
### Peek at a definition
In an expression such as [Amount] * 2, click between two letters of Amount. The blinking vertical insertion line is the caret. Press Alt+F12 or choose Peek definition to inspect the referenced measure inline. Close peek or press Escape once to keep the caller, cursor and draft. F12 navigates to its definition. If nothing opens, check that the name resolves to a measure in the open model and that focus is inside the expression editor.
### Inspect relationships
Open View > Relationship diagrams to examine table connections. Check endpoint columns and filter direction in the model properties before changing a relationship. For references from report visuals, use Report impact in Tools > Model analysis.

## Live DAX and connections
### Open from Power BI / Fabric
1. Choose File > Open from Power BI / Fabric or Browse workspaces on the welcome screen. You can start with an empty editor.
2. Select Sign in. Choose a Microsoft work or school account in the Windows dialog. The app reads the workspace list for the selected organization. Use Switch account if a workspace is missing.
3. Search for a workspace by name or ID. Select it and choose Show models. If the XMLA client asks you to sign in, choose the same account. If you don’t see the Microsoft window, check Alt+Tab. Cancel stops the pending read and leaves the open model and query unchanged. No address is required.
4. Find a semantic model, select it and choose Open semantic model. You can also double-click an entry or use the arrow keys and Enter. Back returns to the workspace list. Refresh models reloads the selected workspace.
5. Inspect the tables, measures and properties in TOM Explorer. Opening reads a snapshot. Choose Save As for a local copy. Saving changes back to the workspace requires write permission.

A workspace can be listed even when its models are unavailable. Check the account, Build permission, capacity, XMLA settings and any PPU requirements. Read-only workspaces can be opened when the service allows access. Deployment has separate write checks. Refresh workspaces if the list expires after 15 minutes. For a guest organization or a known connection URL, choose Enter XMLA endpoint to use the manual settings in Live DAX.

### Select the target
Use File > Open from server or Tools > Local connections. For Power BI Desktop, match the report name and current port. For Analysis Services, choose the default or named instance. Select the database explicitly.
### Create a query and load IntelliSense
Choose File > New > DAX query or + DAX query. Live DAX keeps a connection for each query tab.
1. Choose a model. Browse workspaces opens the Power BI and Fabric picker and keeps your query text. Find local models searches for local instances. For a known address, choose Show connection settings, enter the server, check Authentication and use List catalogs. Select a catalog or enter its name. Power BI and Azure Analysis Services addresses select Microsoft Entra MFA by default. Changing the server or identity clears stale results.
2. Write DAX and choose Run query. F5 runs the selection or document. Shift+F5 runs the current block. Check the displayed target before running. Open model snapshot is optional for direct queries.
3. Review results below the editor. Expand Result details below the grid to check the query target, identity and revision at run time or copy the selected cell as JSON. Query options contains Row limit, Load IntelliSense and Check functions. Zero keeps all rows. Editor tools groups Find / Replace, Comment, Uncomment, Go to definition, Format locally, Fold call, Snippets, Go to line and Check delimiters. Use More actions to duplicate a query, save as another file, save all, pin, move or split documents, or reset groups. A matching connected model also lets you schedule one run after the next live save from this menu. To test a role, expand Show connection settings > Query identity and roles. Return to Original before opening an editable snapshot.

Choose Query options > Load IntelliSense for that query tab. Click inside the query and press Ctrl+Space. If model names are missing, check the active tab, server, catalog, permissions and identity. A matching open model may supply local names. Loading suggestions from the selected catalog checks them against the active identity. Check View > Automatic IntelliSense for suggestions as you type.
### Test a query
Choose View > Live DAX and check the server and catalog. Run this one-row query to check connectivity without using your tables.

    EVALUATE ROW("Answer", 6 * 7)

The result should have one column named Answer and one row containing 42. A query reads the connected model. Unsaved changes in the editor may differ.
### Resolve a conflict
If the server changed since opening, save a local copy of your work before reloading. Compare both versions and reapply the edits you want to keep. A reload can discard changes. If a local report has restarted, discover the current port again.

## Import and deploy
### Bring in SQL tables
Use Model > Import Tables. Choose the database connection and catalog. Select the source tables, review columns and check data types and names before completing the import. Review partitions and expressions before saving.
### Deploy a model
Use Model > Deploy. Verify the destination server and database. Review options for data sources, partitions, roles and members before continuing. Keep a backup before replacing an existing database.
### Check the outcome
Review deployment messages, dependencies and unprocessed objects. A successful metadata deployment can still require a refresh. Power BI features and DAX functions may be unavailable on a different Analysis Services engine.

## Deploy to Power BI
### Sign in and choose a workspace
Use a Microsoft work or school account. The editor includes Microsoft sign-in for the public Power BI service. You do not need to install PowerShell 7, a Power BI module, Power BI Desktop or a separate .NET desktop runtime to connect to the service.

1. Open a model and choose Model > Deploy to Power BI. Choose your work or school account in the Windows sign-in dialog.
2. The first time, your organization may ask you to approve read access to your workspace list (Workspace.Read.All). If approval is restricted, ask your administrator or use Enter XMLA endpoint. The app does not grant itself permission to change a model.
3. Check the account displayed in the wizard. Windows may remember a previous sign-in. Choose Switch account to see the Microsoft account chooser. Select the workspace and choose Next. If a second Microsoft prompt opens for the XMLA connection, choose the same account. The editor checks the account, capacity and model compatibility before you can continue.
4. Refresh workspaces to sign in again if access changes or the 15-minute workspace list expires.

### Choose the destination
Search by workspace name or ID. Choose a row and click Next, double-click a row, or use the arrow keys and Enter. Refresh workspaces to repeat discovery after access or capacity changes.
Shared-capacity and read-only workspaces are hidden by default. Select Show unavailable to see the reasons. Capacity available means the workspace passed the directory checks. Needs XMLA check means the directory did not supply complete eligibility details. Next verifies XMLA connectivity, account and model compatibility without writing a model. An empty list of semantic models can still be a valid destination.
### Review and deploy
Enter a new semantic model name or select an existing one. Choose Next, review the options and select Generate preview. Confirm the correct workspace and model before choosing Deploy new database or Replace database. For a replacement, choose a backup folder and type the exact target name. Discovery and preview do not prove write access. The service must allow XMLA read/write and your account must have permission to deploy.
Deployment publishes model metadata. PBIX report pages stay in the report. Check credentials and refresh the deployed model. For an incremental refresh policy, load historical partitions before relying on the incremental window.
### Troubleshooting
Open Help > System Diagnostics. Check again verifies this Windows profile without contacting Power BI. Choose Repair connections for a missing component. Test sign-in uses Windows Web Account Manager and reports the number of accessible workspaces. A successful sign-in still requires a separate XMLA check for the selected workspace.
If you see AADSTS650052, choose Switch account and select an account in the organization that provides your Power BI workspace. If that fails, ask the administrator to check the Power BI service for that organization.
If the account chooser is unavailable, use an interactive Windows session and check with IT that Windows Web Account Manager is available. The editor blocks fallback to the default browser for workspace discovery. If Microsoft requires approval, use your organization's consent process. For a guest tenant or a missing workspace, choose Enter XMLA endpoint or Model > Deploy, paste the workspace connection URL from Power BI and select Microsoft Entra MFA. Check that your organization enables XMLA and grants you access to the semantic model.

## Translations and perspectives
### Translations
Open View > Perspectives and translations and select a culture. Use the Translation menu to import or export translation JSON. Export a copy before making bulk changes. Check the translated captions and display folders, then switch back to the base names to confirm the underlying objects.
### Perspectives
Use Perspectives to organize model views. Check the active perspective when objects seem to disappear. A perspective controls visibility for browsing. Configure roles separately for data security.

## Best Practice Analyzer
### Run the analyzer
Open a model and choose Tools > Best Practice Analyzer or press F10 outside the debugger. The initial scan uses custom rules. No active custom rules means there was no applicable set to evaluate. Choose Run built-in checks to scan in one step, or open Built-in checks to choose individual rules first. If disabled, enable the intended checks before scanning. The counters reflect the current filter, enabled rules and session ignores. Review each finding against the selected object and its rule. A finding may be intentional for your model.
Expand Findings by rule to reconcile the visible rows with the enabled total. Select a rule to filter by its exact ID. Clear filter returns to all matching rules. A finding is one rule on one object, so a measure missing both a description and a format contributes twice. Show ignored changes which rows you see. It leaves the total from enabled rules unchanged. Disabled rules contribute nothing to the enabled total. Run Scan model again after edits.
### Numeric checks
The built-in checks flag visible numeric columns with an implicit or non-None summarization setting and missing formats on numeric columns, date columns and visible numeric measures. The analyzer recognizes stored types and common numeric DAX patterns offline. Some calculated expressions have no known type. Check these on the target engine. A dynamic format counts as a measure format.
### Manage rules
Choose Tools > Manage BPA rules to review rule collections. Import a trusted JSON file or use the repository options when online. Quick analysis with rule file lets you check a specific set of rules.
### Review fixes
Read any fix script before applying it. Test on a copy, inspect the resulting model and run the analyzer again. Organization policies can limit downloads or script execution.

## Keyboard shortcuts
### Files and navigation
- Ctrl+N   New model
- Ctrl+O   Open file
- Ctrl+Shift+O   Open from server
- Ctrl+S   Save
- Alt+Left / Alt+Right   Previous or next object
- F1   User manual
### Tree shortcuts
TOM Explorer keeps the main model folders in their usual order. Within each folder or table, objects and subfolders are sorted together by their displayed names, ignoring case. Use View > Sort alphabetically or Ctrl+F2 to toggle this display order. Sorting leaves the model and its hierarchy level definitions unchanged.
- F2   Rename the selected object
- Ctrl+Shift+F   Pause or restore the active filter
- Ctrl+1 / Ctrl+2 / Ctrl+3   Measures, columns, hierarchies
- Ctrl+4 / Ctrl+5   Display folders, hidden objects
- Ctrl+6 / Ctrl+7   Partitions, calendars
- Ctrl+F1   Metadata columns
- Ctrl+F2   Sort alphabetically
- Ctrl+F3   All object types
### Editing and tools
- Ctrl+Z / Ctrl+Y   Undo or redo in the active context
- Ctrl+X / Ctrl+C / Ctrl+V   Cut, copy or paste
- Ctrl+A   Select text or tree peers
- Ctrl+F / Ctrl+H / Ctrl+G   Find, replace, go to line
- Ctrl+Shift+C / Ctrl+Shift+U   Comment or uncomment
- Ctrl+Space   IntelliSense
- F5   Run in the script editor
- F6 / Ctrl+F6   Format DAX with standard or short lines
- F10   Best Practice Analyzer outside the debugger
- Ctrl+Shift+P   Find a tool
- Ctrl+Shift+S   Review Save all
- Ctrl+R   Table preview for the selected table or column
- F12 / Alt+F12   Go to definition or peek at a measure in a model expression
- Ctrl+Shift+Up   Expand the DAX selection
- Ctrl+J   Insert CALCULATE
- Ctrl+period   Show available code actions
- F5 / Shift+F5   Run the selection or document / current block in Live DAX
- F11 / F10   Step into / over in the measure debugger
- Shift+F11 / Shift+F10   Step out / back in the debugger
- F9 / Shift+F9   Next / previous loaded row in the debugger
- F5 / Shift+F5   Next breakpoint / stop in the debugger
- Esc   Close Help

## C# scripting reference
Choose View > C# Script Editor. Run trusted scripts only. Scripts can use local files and external services under your account. Undo cannot reverse external effects.
### Inspect a selection
Model exposes the tabular model. Selected provides the active selection. Use Selected.Measures, Selected.Columns or Selected.Tables to iterate over a specific type. Select a measure and press F5 to run this example.

    foreach (var m in Selected.Measures)
        Output(m.Name + " = " + m.Expression);

### Modify a copy
This example requires a table named Metrics. Check that the names are unused first. Review changes before saving.

    var table = Model.Tables["Metrics"];
    table.AddMeasure("Example", "1", "Examples");
    Model.RenameMeasure("Metrics", "Example", "Example Count");

### Messages and results
Output(value) prints a result. Info, Warning and Error report messages. Review the script output and the line number for a compile error. A successful model edit can be undone as a single change.
### Query a live connection
EvaluateDax returns a scalar. ExecuteDax returns a DataSet for a tabular query. Dispose the reader returned by ExecuteReader before starting another command.

    Output(EvaluateDax("6 * 7"));

## CLI reference
Use the separate CLI executable in PowerShell. Replace the path below with the filename you downloaded. Use quotes around paths and names containing spaces.

    $cli = '.\Death 2 Tabular 3 CLI.exe'
    & $cli --version
    & $cli --help

### Check the runtime and license
Run these commands under the Windows account that will use the application.

    & $cli --license-status
    & $cli --diagnose-connections
    & $cli --prepare-connections
    & $cli --test-power-bi
    & $cli --notices

Use --diagnose-connections for local checks without downloads or sign-in. Use --prepare-connections to obtain or repair the verified clients and install the x64 runtime if needed. The older --prepare-runtime command only prepares the Analysis Services packages. Use --test-power-bi to open the Windows account chooser. It reports the workspace count without printing account details, tokens or workspace names. The connection checks return 0 when all checks pass and 3 when a component needs attention. An unattended install can return 4 when the application installed successfully but connection setup needs repair.

Open Help > License, paste one D2T3-K1- code or choose Load key file for a single .d2t3 or .txt file, then select Activate. After trial expiry the same controls appear at startup. The CLI accepts one code on standard input with --activate. Both verify offline and show only the last eight serial characters. Windows protects the saved code for your profile. Keep the original for another profile or computer. K1 is perpetual and covers unlimited computers and future versions. Keep the key out of command arguments and logs. The normal CLI does not accept internal test keys.
### Versioned JSON commands

    & $cli v2 validate .\model.bim
    & $cli v2 bpa run .\model.bim --threshold 2
    & $cli v2 schemacheck .\model.bim .\schema.json
    & $cli v2 script run .\model.bim .\check.csx --trusted --timeout-ms 60000

Only run trusted scripts. The worker uses your normal account and can affect files and external services. A timeout does not undo those effects.
For authorized engine testing, use a plain server name, catalog and query file. Use --expect for a scalar or --expect-table for a complete result table. Query returns at most 10,000 rows per result set.

    & $cli v2 query SERVER Sales .\Amount.dax
    & $cli v2 test run SERVER Sales .\Amount.dax --expect 30
    & $cli v2 test run SERVER Sales .\Amount.dax --expect-table .\Amount.expected.json

Use a JSON object such as {"columns":["[Amount]"],"rows":[[30]]}. Copy the exact returned column labels. Include ORDER BY for multiple rows. For multiple result sets use a JSON array of table objects in query order. The table check accepts 1 to 16 complete results, up to 256 columns per table and 10,000 rows in total. Headers and rows are positional. A cell mismatch reports one-based row and column and JSON types without printing the cell values.
Successful requests return exit code 0. Findings and failed assertions return 1. Usage errors return 2, unavailable inputs or runtime errors return 3, and script cancellation returns 4. Check the exit code before parsing d2t.cli.v2 JSON. Startup failures may use standard error instead.
### Files and automation
Use a different output path for rename. Check the exit code before continuing. The example assumes a Metrics table with a Base Metric measure.

    & $cli inspect .\source.bim
    & $cli rename .\source.bim .\copy.bim Metrics 'Base Metric' 'New Metric'
    & $cli export .\copy.bim tmdl .\definition
    & $cli analyze .\source.bim .\rules.json
    & $cli run-script .\source.bim .\task.csx .\out.bim

### Preview a deployment
To generate a plan, supply a source model, an exported target BIM and the destination database name. Use a dash for a new target. Choose a fresh output path and inspect the plan before authorizing deployment. A plan does not establish permission to write.

    & $cli plan-deployment .\source.bim .\target.bim Sales .\plan.json

### Server queries
Use local-models to discover endpoints. Replace the example port and database name. A final dash reads the expression or query from standard input.

    & $cli local-models
    $server = 'localhost:12345'
    & $cli catalogs $server
    '6 * 7' | & $cli scalar $server 'CatalogName' -
    'EVALUATE ROW("Answer", 42)' | & $cli query $server 'CatalogName' -

### CI switches
-S runs a script. -B writes a BIM. -F exports a split folder. -TMDL exports TMDL. -AX runs Best Practice Analyzer rules. -T writes a TRX report. -V selects Azure DevOps output in a pipeline.

    & $cli .\source.bim -B .\copy.bim -AX .\rules.json -T .\result.trx
    if ($LASTEXITCODE -ne 0) { throw 'Model check failed' }

## Installation and recovery
### Power BI ribbon
Choose All accounts during setup and enable the Power BI Desktop External Tools option. Close and restart Power BI Desktop after installation. With Just me, shared registration is unavailable. Use Tools > Check Power BI Desktop registration to inspect the current registration. Tools also provides commands to register, remove the registration or export a Power BI external tool manifest. Check the executable path and product version if more than one edition is installed.
### Prepare Power BI and Fabric connections
Setup includes the application runtime and Microsoft sign-in. It automatically checks the Microsoft Analysis Services clients and the x64 Visual C++ runtime. A new installation needs Internet access to api.nuget.org for the two Microsoft client packages. If the runtime is missing, setup downloads the approved installer from download.visualstudio.microsoft.com. Windows may ask for administrator approval. Allow setup to finish. Restart Windows only if requested.

Verified client files are cached for each Windows account. On an All accounts installation, the first model operation under a different account can download the clients for that account. A working cache can be reused without a download. A live Power BI or Fabric connection still requires Internet access, a supported workspace and the appropriate permissions.

If setup reports that preparation is incomplete, the application remains installed. Open Help > System Diagnostics and choose Repair connections when the package source is available. Check again verifies local components. Test sign-in checks the Power BI workspace list separately. If repair is blocked, ask your administrator about network or application controls.

### Offline client packages
For restricted PCs, an administrator can set D2T_PACKAGE_SOURCE to the absolute path of a folder containing the original, unchanged Microsoft files. Keep these filenames.

- microsoft.analysisservices.19.120.4.nupkg
- microsoft.analysisservices.adomdclient.19.120.4.nupkg
- VC_redist.x64.exe (only if the x64 runtime is missing)

The 3.0.4 build accepts the Microsoft x64 redistributable 14.52.37025.0 with SHA-256 7ACA0477C32519E54D888102ECF02495C8C05F83D61858A73BF75958DDC29835. A different revision with the same filename will fail verification. A compatible runtime already installed by IT can also satisfy the check.

Set the folder before launching setup or the application. The default cache is %LOCALAPPDATA%\Death2Tabular\Clients. D2T_PACKAGE_CACHE can select a different absolute, private, writable parent folder. When DisablePackageDownload is in force, supply the approved offline folder or provision the client cache for each account. Never disable your organization's security controls.
### Software updates
Choose Help > Check for updates to see availability. The normal Windows build checks github.com/gdeckler/Death2Tabular3 at startup. Verified newer 3.x installers download automatically. When closing the editor, choose Install on exit to start setup, Exit without installing to defer, or Keep working to return to the editor. Recheck before exiting if a download was interrupted. Offline checks do not block editing. Update checks never extend the trial. Use a verified installer from your normal distribution channel for manual upgrades.
### Repair or uninstall
Close the application and run setup again with the original scope to repair missing files. Leave Uninstall.exe and the hidden installed.txt receipt in place. Use Windows Settings > Apps > Installed apps to remove the program. To roll back, keep the previous installer and use the same installation scope.
### Support details
Open Help > About Death 2 Tabular 3 for the version. Include the version, file format and steps to reproduce a problem. Remove credentials, server names and sensitive model data before sharing diagnostics.

## License and activation
Choose Help > Get License to visit Death 2 Software. Choose Help > Feedback to report an issue on GitHub. Never include your license key in a public issue.

Choose Help > License or Ayuda > Licencia. The dialog shows trial expiry in UTC or the last eight characters of the active serial. The installed desktop and CLI share one entitlement. A new installation starts a 60-day trial. Repair and reinstall preserve the start date. A copied executable alone cannot start a trial.
### Enter a production code
Paste one D2T3-K1- code or choose Load key file for a single UTF-8 .d2t3 or .txt file. Choose Activate. Confirm Production and the last eight serial characters. After trial expiry, use the same controls at startup. A failed replacement leaves your current activation intact.

Activation is offline. It requires no email, account or device registration. Your perpetual key covers unlimited computers and future versions. Windows protects the saved code for your profile using DPAPI. Uninstalling preserves activation and the original trial dates. Keep your original code to activate another computer, a new profile or a replacement Windows installation.

### Check the CLI license
From the installation folder in PowerShell, check status or activate using a private file. Never put the code in command arguments, logs or screenshots.

    $cli = '.\Death 2 Tabular 3 CLI.exe'
    & $cli --license-status
    Get-Content -LiteralPath '.\license.d2t3' -Raw -Encoding utf8 | & $cli --activate
    & $cli --license-status

### If startup is blocked
If Windows license storage is unavailable, restore access under the original Windows account and choose Retry license check. Do not delete license files or reset the clock. For an expired trial use a valid production key in this application. Never include a full license key in screenshots or support requests.

## Measure scripts and code actions
Choose File > New > DAX measure script. Bind the script to the open model. Use New script with dependencies to generate a starting point from a selected measure. Use F5 to apply all definitions locally or F8 for complete selected definitions. Review changes before saving. A model undo reverses the applied batch. The receipt distinguishes definitions processed from newly created measures. If a later definition fails validation, the batch stays unapplied. Check the line and column, fix the script and try again. Save the script separately if you want to keep it.
### Extraction and inlining
Select a simple aggregate of a qualified column in an applied measure expression and press Ctrl+period. Expand Extract or inline a measure and enter an unused name. Review the generated script, then apply all definitions together. To inline a simple aggregate, select a measure reference, including its table name when qualified. The generated expression uses CALCULATE to preserve context transition. Check results on a test model.
### Workspace recovery
Shift+F5 or Shift+F8 requests synchronization after applying. A local save can open Model > Workspace recovery for a linked revision. Offline snapshot comparison never sends a command. The experimental connection option targets an existing development catalog. Review the entire replacement and choose a secure metadata backup directory before publishing. Reconcile an uncertain response directly against the target before retrying. Metadata backups do not contain processed data.

## Query grids and preview
In a live query, F5 runs the selection or document. Shift+F5 runs the current block. Ctrl+Space lists completions. F12 navigates to a local function or parameter. Simple argument hints and default checks are local editor aids. Server support for optional arguments may differ.
### Rerun a query with several grids
Select Result 2, change a value in the query and run the complete document. When the number, order, column names and types still match, the same result tab stays selected. An unchanged query using the default Windows identity also retains the sort and filter for each grid. Custom view shows the number of displayed rows. Choose Clear sort and filter to show all rows in their original order. A changed query resets filters. A different result layout or identity starts a new grid view. No rerun happens automatically.
### Identity and output
Use Query identity to request a role, effective user or CustomData. An effective user must be recognized by the server. On a workgroup PC a local Windows account can fail domain lookup even when direct sign-in works. A failed impersonation attempt does not verify restricted access. The label shows the requested mode. Confirm the effective permissions on an authorized model. Query receipts omit rows and identity values. Export rows uses the displayed sort and filter. You can cancel a large TSV export before it replaces the destination. Treat raw TSV as untrusted text when opening it in a spreadsheet.
### Query metadata visibility
Expand Show connection settings > Query identity and roles for Role, Effective user or CustomData. Do not embed those properties in the Server field. Use Load IntelliSense to request metadata for the current query tab. Live query completion does not borrow names from the local model. Changing identity clears result grids and pending exports. A local model already open in the model explorer remains a separate editing session.
### Compare SQL source schema
1. Open the model and expand Data Sources in TOM Explorer. Right-click the SQL source, then choose Compare SQL source schema. This reads the source metadata for the supported queries. It does not change the SQL tables.
2. Check the table name above each set of changes. Only additions and type changes starts a new selection without removals or mappings. Clear selection clears mappings as well. Leave any blocked tables out and resolve their source or partition errors first.
3. For a renamed field, select Remove or map and choose its new source column in the same table. The model column keeps its existing name and references. The destination field cannot also be imported as a new column. Leaving Remove model column selected deletes that column from the model when applied.
4. Check the totals. If any columns will be removed, confirm I reviewed the selected removals. Changing your selection requires a new confirmation. Apply, then check relationships, affected formulas and column types. Undo rolls back the batch. Save separately. If the model changes during review, compare again.
### Table preview
Select a table or column and press Ctrl+R. Choose a projection, filter and sort. Show actual DAX query creates a separate draft. Refresh rows uses the query connection. Paging requires a projected key and import storage. Refresh from the beginning if adjacent batches disagree.
### Pivot and measure debugger
1. Open a connected snapshot and check the Live DAX server, catalog and query identity. Use Model > Pivot analysis. Put a category on rows and a measure in values. Add a second category on columns and expand the desired fields. Add a slicer key if needed.
2. Preview MDX shows the request without executing it. Apply and run queries the selected catalog. Swap axes and apply again to compare the layout. Cancel edits restores the last successful layout. Expand MDX query to inspect the executed statement.
3. Select a numeric cell. Read the measure and member keys beside the grid. Debug selected measure cell traces the returned value. Subtotals and grand totals need explicit server member identities. A blank key alone cannot establish a total. Collapsed or ambiguous selections stay unavailable.
4. For drillthrough, include at least one specific member or slicer. Add explicit Detail columns in the order you expect. Choose Prepare drillthrough for selected value and inspect the query before running it. A grand total without a slicer cannot request all the underlying rows. Check that you may view the details.
5. If a clean snapshot of the same target defines detail rows on the measure, the default identity can use MDX without a conflicting RETURN clause. Use DAX DETAILROWS requests the measure's detail expression through DAX. Review any explicit column list carefully. A mismatched response is blocked. Restricted identities require explicit, visible detail columns.
6. Return to pivot layout restores the earlier grid and cell selection when the model and connection still match. A changed model, target or identity requires a new run. Save layout and Open layout use .d2tpivot files. They store field names, layout options and slicer keys. Keep them private. Results and login credentials stay out of the file.

## DAX debugger
### Trace a measure offline
1. Open a model. Select an existing measure in TOM Explorer and finish any pending expression edit. Choose Model > Trace selected measure offline. In the Guided Learning sample Models/01-Sales.bim, try Sales > Amount Band and locate the reference to Amount.
2. Use Into (F11) to follow a call, Over (F10) to advance at the same level, Out (Shift+F11) to return to the caller and Back (Shift+F10) to revisit the previous position. The available steps depend on the selected expression.
3. Use Preview constants for supported local expressions. Missing server values are not zero. Choose Stop and return or press Shift+F5 to leave the debugger.
To start from a DAX document with its source model open, enter the following query and choose Trace query offline. Substitute a measure that exists in your model.

    EVALUATE ROW("Result", [Double])

### Debug a live result
Open the source model and connect the Live DAX tab to the matching catalog. Check Query target and the editor revision. The query runs on the server. Unsaved editor changes and an offline model can differ from the deployed definitions. Rerun after a change and reconnect to reload external edits.
To inspect an existing measure, choose Open model snapshot on its catalog. In a DAX query replace [Your Measure] with the measure name, including brackets, and choose Run query.

    EVALUATE ROW("Test", [Your Measure])

Click the returned value in the grid and choose Debug result cell. Use SUMMARIZECOLUMNS to compare groups. Supported single-column aggregates can also be traced. Choose Verify root with engine before stepping. For example, on a model with a numeric Sales[Value] column, try the following.

    EVALUATE ROW("Total", SUM('Sales'[Value]))

The inline forms are SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, DISTINCTCOUNT and DISTINCTCOUNTNOBLANK on one qualified column of a compatible type. Use a measure for more complex expressions. The whole projection must be supported. Select a result value. Grouping fields supply context. If the command is disabled, wait for execution to finish, select a value instead of a header or grouping key, and rerun after changing the query or model.
Inspect the frame, caller and filter context. At a CALCULATE call, watches see the caller's filters. Step into the body to see the modified context. When you edit filters, the verification applies to the original root. Choose Restore filters to compare with the original cell. Copy probe DAX lets you inspect the generated request. Evaluate frame and watch sends a probe to the connected model. Evaluate on step and Evaluate on filter change can send additional queries. Use Cancel probe to request cancellation. Probes reconstruct supported contexts and can differ from the original query if data or permissions change.
### Breakpoints, watches and rows
Select the checkbox beside a frame to mark a breakpoint and press F5 to reach the next marked frame. Use Previous breakpoint to go back. Scan branches before relying on Skip inactive breakpoints. Clear breakpoints removes the stops.
Choose Watch expression for a supported scalar expression. Manage watches lets you review or remove watched items. Use Watch filter to inspect filter context. For loaded iterator rows, F9 and Shift+F9 move forward and backward. Find key selects a specific row. F9 on watch limits navigation to matching TRUE rows. Clear F9 filter restores normal navigation.
A trace follows supported expressions and returned rows. It cannot pause an arbitrary server query. Verify the result independently when the expression, context or row set is incomplete.

## Refresh and storage
Model > Refresh planner generates TMSL offline. Select a table, a partition or multiple tables. Leaving the single-table fields empty targets the whole model. Review scope carefully, especially for Clear and Add. Stage operations with matching parallelism to export an ordered sequence. Export never submits a job. Save queue and Restore queue retain operations for the same model revision without retaining approval. Cancel step and Requeue affect only local work.

The experimental server submission control in Review sequence is separate from export. Use it only during authorized live testing on a disposable development catalog. It sends real processing commands. It requires a saved connected catalog, matching revision, no incremental policies and explicit typed confirmation. Power BI Desktop models are excluded. Only Full, Automatic and Calculate are eligible. Cancelling after submission does not guarantee rollback. For an unknown outcome inspect the server independently before considering another request.
### Temporary settings
Temporary overrides rehearses mappings on a copy. Rehearsed changes are excluded from the exported command. A separate experimental Full refresh on a saved development connection supports only column and providerCatalog substitutions after review and explicit typed confirmation. This can replace table data. Keep testing offline until authorized. Incremental policy authoring changes the local model. Confirm range bounds and source folding before any later processing.
### Storage statistics
View > Storage statistics opens a local VPAX archive or JSON snapshot. Missing counters are unavailable. Collect catalog statistics is an experimental server operation. Its timestamp cannot guarantee a consistent data snapshot across requests.
### Calendar and context review
Model > Calendar and context review checks relationship endpoints and optional local JSON samples. Use full seven-day weeks with the primary Year and Week mappings and one ISO date per row. Partial weeks are flagged.

### Review incremental partitions
Enter the table and effective date in Refresh planner and choose Review saved policy inventory for effective date. The local review lists current storage and interval ownership. Whole-month estimates are available for monthly policies. A saved non-Desktop import connection may qualify for Apply. This is a server operation that can remove partitions and clears undo history. Check the target, back up data and confirm the date before authorized engine testing. Mixed manual inventories and hybrid models are restricted to inspection.

## Model analysis
### Choose the input
Open Tools > Model analysis. The six tabs have their own inputs and results. You can use them without preparing JSON. To see a worked example, open Tools > Enhancement lab or select Enhancement lab under Developer examples. Each built-in example uses disposable sample files. Choose Inspect response JSON to examine the raw result or Copy JSON to share it with a developer. An imported request may reference real files, so use trusted requests and review any data before sharing it.

Choose Open Model analysis to use your own model or report. A new analysis window opens on the matching tool. If one is already open, it comes forward with your current inputs intact. No sample inputs or results are applied to your model.
For Report impact, offline Mutation tests and Source lineage, select Analyze the open model including accepted edits to work with the current revision. Click Accept edit first for a draft. Clear the option to use a saved file instead. Review findings and Merge models use saved revisions. Live tests use the target and identity shown in Live DAX.
### Filter and export
Select a column and enter a search term. Exact match compares text. For a numeric column, clear Exact match and try < 0 to find negative values. Keep filter preserves one condition while you add another. A row must match every kept condition. Clear search clears the current term. Reset filters removes all conditions. A quick filter replaces the current search. Click it again to clear it.
A CSV includes matching rows across pages. Filtering the grid does not change the merged model, lineage export, SARIF or overall summary. Choose a new output filename. Review metadata and formulas before sharing files.
### Keep a record
Copy summary copies counts and timings without model names, formulas or raw results. To keep automatic records, select Save a text summary after each run, choose an existing Summary folder and wait for confirmation. The setting applies to the current tool during this session. If the target or identity changes, rerun the analysis.

## Report impact
### Find affected visuals
1. In Tools > Model analysis > Report impact, choose base.bim and enter Amount. Choose Report folder and select the folder containing definition.pbir. Use Add report for another report bound to the same local model.
2. Click Scan report. The example scans three visuals and finds two matches with zero coverage gaps. Page filters and Report filters isolate explicit measure references outside visuals. These matches do not increase the number of scanned visuals. Check gaps if a page or report could not be read. Inspect the direct reference to Amount and the indirect path through Double. Follow the report, page and visual names to inspect the affected objects.
3. Review unresolved bindings and coverage gaps before deleting any measure. Remote connections and unrecognized visual definitions can leave dependencies unverified. An empty match list alone cannot establish that removal is safe.
### Check an edit without saving
Open base.bim, change Double to 42 and choose Accept edit. Right-click Amount and choose Analyze measure > View report impact. Select the open-model option, choose the same Report folder and scan again. Only the direct match remains. Clear the option and scan the saved file to see both matches again. Undo the model edit to restore Double.

## Merge models
### Preview a three-way merge
1. Choose Tools > Model analysis > Merge models. Select the common ancestor as Base, your revision as Ours and the other revision as Theirs. Use three different files.
2. For a worked example, choose HierarchyBase.bim, HierarchyFormat.bim and HierarchyDetails.bim in that order. Click Preview merge. Check the column format #,0, the hierarchy folder Dimensions and the level description Details.
3. Review each changed property and its originating branch. Choose Save merged copy and supply a new BIM filename. Reopen the copy and check expressions, dependencies and properties before publishing anything. The preview leaves all three inputs untouched.
### Resolve a conflict
Try base.bim, ours-conflict.bim and theirs-conflict.bim. Compare the original and competing values, choose the version to keep and preview again. Choosing theirs in this example should produce Net with MIN and update Double to reference Net. If a file changes, repeat the preview against the current files.
### Supported changes
Measures can include names, expressions, formats, descriptions, folders, data categories and visibility. New measures require unique lineage tags. Tables, columns and hierarchies support descriptions and visibility. Columns and hierarchies also support display folders. Columns support format strings and data categories. Levels support descriptions.
To add a hierarchy, start with base.bim as Base, HierarchyFormat.bim as Ours and TableDescription.bim as Theirs. Check the New hierarchies filter and verify the level points to Value. Additions require existing columns, unique level names and sequential ordinals starting at zero. Competing additions with the same name must agree. You can also append a level to an existing hierarchy. Try LevelsBase.bim, LevelsAppend.bim and LevelsMetadata.bim. Preview and select New levels to see Detail. The original level keeps its independent description. Appended levels must use distinct existing columns with sequential ordinals. Keep existing table, column, hierarchy and level names and order unchanged. Source changes, level rebinding, security edits, deletions, ambiguous identities and unsupported structural differences can block output. Resolve these separately in reviewed copies.

## Mutation tests
### Test whether examples catch a wrong formula
Open Tools > Model analysis > Mutation tests. A mutation replaces an aggregate temporarily to see whether your expected results catch the difference. It does not change your saved formula.
1. Choose base.bim and Amount. Leave the formula empty to read the saved expression. Choose MAX as the replacement for SUM.
2. Add three input rows with group and value pairs East 4, East 6 and West 20. Add expected results East 10, West 20 and * 30. The asterisk represents the grand total.
3. Click Run mutation tests. East and the total detect the change. West has one row so both expressions return 20. Add examples that distinguish the formulas when a mutation survives.
Use nonblank numeric examples. Supported aggregates include SUM, COUNT, MIN, MAX, AVERAGE and DISTINCTCOUNT. Only supported simple iterators and expressions can be tested. A replacement identical to the original does not provide a useful test.
### Check all alternative aggregates
After a valid offline test, the aggregate coverage grid checks the same assertions against all five other supported functions. Detected by counts assertions that catch each replacement. Filter by Surviving aggregates to see which alternatives still pass. Incorrect baseline expectations suppress this comparison. Live tests still use only the selected replacement.
### Check a live grand total
Configure Live DAX on an authorized test catalog. Select Use the live grand total. Verify the displayed server, catalog and identity. Enter a measure, reference aggregate, table, numeric column, expected total and replacement. Use SUMX without a saved measure to test a direct iterator over a column instead.
For a column containing 10, 5 and 20, expect 35 from SUM and 20 from MAX. Use an independently known total for your actual data. Check the baseline first. A baseline mismatch requires investigation before judging the mutation. A single grand total cannot test behavior under every filter.

## Compare performance
### Time two expressions
Choose Tools > Model analysis > Compare performance. In Live DAX select an authorized, stable test catalog. Confirm the identity displayed in the analysis window. Queries can place load on the server or underlying source.
Enter two existing measure names without brackets. Alternatively, select Compare with a column aggregate and enter the table and column without DAX punctuation. Use SUMX without a saved measure to compare a direct iterator with SUM over the same column.
Choose 5, 10 or 20 timed pairs and click Run live comparison. The tool warms both expressions, alternates order and checks scalar results, identity and refresh timestamps. Resolve mismatches before comparing speed. The test does not clear server caches.
### Interpret the results
Compare medians, ranges and the number of pairs won by each expression. A negative Candidate minus baseline means the candidate was faster for that pair. Check execution order and variation. Repeat on a quiet model if the evidence is mixed. DirectQuery data can change between requests even without a model refresh. Matching grand totals do not establish equivalence across report filters.
The two-sided sign test compares wins and losses with equal chances under the null hypothesis. Ties are excluded. With only five pairs even five wins give p = 0.0625. Shared caches and execution order may violate the independence assumption. Inspect effect size and repeatability before deciding which formula to keep.

## Source lineage
### Trace a column to SQL
Choose Tools > Model analysis > Source lineage. Select InlineNavigation.bim, enter Sales as the table and Value as the column, keep Redact names in the preview and export selected and click Trace source. Expect one mapped partition, one direct path and one indirect path.
Inspect the physical field and paths to downstream objects. On the synthetic example only, turn off redaction and run again to see the Warehouse database and dbo.Revenue. Restore redaction and rerun before sharing. Export lineage writes a lineage description that can contain sensitive source identifiers.
### Understand unresolved M
The tool reads the partition expression locally. Supported SQL patterns include literal navigation, local text bindings and concatenation, Text.Combine with a constant list of text values and an optional local separator, named source steps, inline selectors and selected column projections and renames. Try LocalParameters.bim for a second example.
SharedParameters.bim uses stored model expressions marked as text parameters. Read the saved default as a preview. A service override at refresh time may differ. A local binding takes precedence over the same shared name. Only recognized literal text defaults qualify.
An unresolved result means the mapping could not be established. Check the partition, source column and navigation steps. External parameters, runtime functions and unsupported transformations can prevent a match. The tool does not execute arbitrary Power Query M or contact the source to guess a mapping.

## Review findings and local CI
### Compare saved revisions
In Tools > Model analysis > Review findings, select two BIM files or two TMDL definition folders. Click Compare findings. Introduced means a new issue, persistent means it was present before, and resolved means it is absent now. Inspect uncertain matches manually when identities are missing or ambiguous.
Compare base.bim with Added.bim. Triple is visible and has no description. Expect one introduced finding and three persistent findings. Repeat with Described.bim as the second file. The new measure has a description, so only the three persistent findings remain. Export new findings writes introduced results to a SARIF file for local review.
### Run the optional PowerShell check
Use PowerShell 7.4 or later. Start in the folder containing Invoke-ReviewCI.ps1, the companion review scripts, EnhancementSamples and Death 2 Tabular 3 CLI.exe. If the scripts are packaged separately, extract the test kit first and use -CliPath to specify the CLI executable. Use an account with a valid trial or license. These examples write new reports locally.

    $models = '.\EnhancementSamples\Model'
    $report = "review-$([guid]::NewGuid()).sarif"
    pwsh -NoProfile -NonInteractive -File .\Invoke-ReviewCI.ps1 -Before "$models\base.bim" -After "$models\Added.bim" -Checkout . -OutputPath $report -FailOnFindings
    $LASTEXITCODE

Expect 1. Run this corrected comparison in the same PowerShell window.

    $fixed = "fixed-$([guid]::NewGuid()).sarif"
    pwsh -NoProfile -NonInteractive -File .\Invoke-ReviewCI.ps1 -Before "$models\base.bim" -After "$models\Described.bim" -Checkout . -OutputPath $fixed -FailOnFindings
    $LASTEXITCODE

Expect 0. The checkout is the root used for relative report paths. The after model must be inside it. Use a fresh .sarif path each time. No external CI service or publication is required.
### Interpret the script exit code
0 means the comparison passed the configured limit or ran in advisory mode. Without -FailOnFindings, read the report even if the exit code is zero.
1 means the number of introduced findings exceeded the limit. The validated report is available. With -FailOnFindings the default limit is zero. Add -MaxNewFindings 1 to allow one new issue while still recording it.
To reject specific introduced rules even below the allowed count, use -FailOnFindings -MaxNewFindings 2 -BlockRules BPA-VISIBLE-OBJECTS-NO-DESCRIPTION-MEASURE. Separate additional rule IDs with commas. The Added.bim example still returns 1. The report retains every introduced result.
2 means the review could not complete. Check input paths, checkout, CLI availability and license, the output folder and whether the filename already exists. A limit must be a nonnegative integer and requires -FailOnFindings. These codes apply to Invoke-ReviewCI.ps1. Direct CLI commands have their own exit codes.

### Review several models together
For a batch, prepare a CSV with Name, Before and After columns. Each row needs a unique simple name and two model paths relative to the checkout. The optional kit includes ReviewPairs.csv. In PowerShell 7.4 or later, use a new output folder.

    $out = "reviews-$([guid]::NewGuid())"
    pwsh -NoProfile -NonInteractive -File .\Invoke-ReviewBatch.ps1 -Pairs .\ReviewPairs.csv -Checkout . -OutputDirectory $out -FailOnFindings
    $LASTEXITCODE

Expect 1 for the example. Open summary.csv in that folder to see the per-model exit codes. Each model has a separate SARIF file. Finding limits apply per model. A blocked review retains the full set of reports. On an execution error the script returns 2 without publishing a partial folder.

## Additional model tools
### Scripts and reusable functions
Choose File > New > C# script to start a script. View > Macro recorder and shortcut and View > Script plugins are available when permitted. Review trusted code before running it. A script can affect files and external services. Model > DAX function library is for reusable DAX functions. Check the destination engine's support before relying on a function.
### Record and replay a change
Open View > Macro recorder and shortcut and choose Start new recording. On a copy, set Hidden on a table, column or measure. You can also rename a measure or change its display folder. Stop recording and read the generated C#. A gap means an operation could not be represented and the shortcut is disabled. Start over with only supported edits. Choose Use recording as shortcut and review its target, code and context. Use a fresh copy for playback. Verify the result and use model Undo to reverse a successful batch. Only approve a script you trust.
### Model and provider reviews
Use Model > Offline optimization review to inspect potential improvements. Verify suggested changes against real queries with Compare performance. Use Model > Metric view translation preview to check joins, translated measures and omissions before adding local tables.
Use Model > Fabric and composite review to inspect the model before changing storage or connections. Model > Provider discovery review and Model > Import local snapshot support investigating provider information and local samples. A local review does not prove connectivity, refresh success or permission to deploy.
### Assistant and local MCP review
For connected guidance, local query and rename reviews or client permissions, open the Assistant and local MCP review chapter.

#### Shared text parameters

Source lineage accepts quoted shared text parameter references such as #"Server Name" in supported SQL navigation expressions. Values reflect stored defaults. A hierarchy merge can accept matching appended levels followed by extra levels on one side. Review the proposed order before saving a copy. In Invoke-ReviewBatch.ps1 use -MaxTotalFindings 3 to allow up to three introduced findings across all pairs. Individual model gates still apply.

#### Column type conversions

A final Table.TransformColumnTypes on a recognized SQL navigation step can retain column lineage for literal type lists. This traces the source field even when conversion changes values. Duplicate conversions and computed types remain unresolved. Merge aligns existing hierarchies by exact name and retains base order when branches reorder the hierarchy list. Level order remains significant. Batch CI writes batch.csv alongside summary.csv so a total-limit violation is visible even when individual comparisons pass.

#### SQL navigation and final types

Source lineage recognizes a returned final type conversion step such as #"Changed Type" over supported SQL navigation. It does not execute M. For a hierarchy added on both sides, complementary descriptions, folders and visibility settings can merge when the definitions agree. Conflicting values still block output. Report impact flags malformed measure references. Mutation tests suggest additional input examples when a replacement survives. In paired runs, faster and slower refer to the candidate.

#### Selecting and renaming columns

Source lineage follows a named final Table.SelectColumns or Table.RenameColumns operation after supported SQL navigation. A renamed field traces back to its original name. Removed names stay unresolved. A new hierarchy must have distinct bound columns and correctly typed metadata. Test-PackagedCI.cmd reports the verified CLI build and stores a separate result for each run.

#### Chained transformations

Source lineage can follow up to 16 consecutive named selection, rename and type conversion steps after supported SQL navigation. Each step must read the preceding step. Only literal field lists are supported. A removed field, ambiguous rename, branch or unknown transformation remains unresolved. A type conversion preserves the source field but can change its value. Report impact flags malformed measure references in page and report filters. Merge rejects non-text descriptions on appended hierarchy levels.

#### Testing surviving aggregates

For a surviving aggregate, Mutation tests can suggest an untested group and the expected value that would expose the substitution. Check the business expectation before adding it. Performance summaries include paired counts and the sign test when available. Fewer than six non-tied observations cannot reach a two-sided 5% threshold. Report summaries state filter coverage. A description added on one side can accompany the same appended level on both sides. Named Table.RemoveColumns steps with literal lists preserve unaffected origins and reject removed fields.

#### Combining sources and merging measures

Source lineage can show multiple SQL input tables for one column appended by Table.Combine. The supported pattern uses a shared literal Sql.Database source, two to sixteen named Table.SelectColumns steps over direct SQL navigation, and an explicit list of those steps. Every branch must select the requested column. Try AppendSales.bim with Sales and Value in the test kit. Missing fields, computed lists and unknown branches stay unresolved. No M query runs.

If two branches add the same measure with matching lineage, formula and name, Merge can combine a folder or description from one branch with formatting from the other. Competing values still block the preview.

#### Live analysis timing

Live mutation and performance analysis display the current stage. A timeout records the last reported stage and withholds the result. Stage indicators contain no credentials or DAX. Source lineage recognizes a final named Table.Combine when the query returns that binding directly. Merge keeps complementary level descriptions within identical newly added hierarchies. Report filters can resolve an unambiguous From alias. Ambiguous bindings remain possible matches.

#### Tracing a joined field
In Source lineage, open EnhancementSamples\Model\JoinSales.bim and trace Sales[Value] with redaction off for this synthetic sample. The value comes from Prices.Price. The join key can affect row counts. This trace describes where the value came from. The supported pattern uses two literal SQL projections with capitalized step names, Joined with one to 16 matching key positions per side and a Lookup column, then Expanded with up to 64 distinct fields and matching explicit aliases. Other shapes may remain unresolved. Report impact also distinguishes identical filter aliases bound to different entities.

Live mutation and comparison results show total elapsed time including sign-in. Use the paired query medians for execution comparisons. Total elapsed time includes connection setup, validation and cleanup. Report filters with malformed or conflicting source references remain unconfirmed.

Live results show single mutation outcomes and paired medians above the detailed grid. For two newly added hierarchies with matching names and compatible shared levels, a longer branch can supply additional trailing levels. Conflicting shared level bindings still block the merge.

#### Live mutation subsets
In Model analysis, choose Mutation tests and Use the live grand total. Enter the expected total as usual. To check the same table under equality filters, enter up to four distinct integer or double-quoted text values with numeric expected results in Value = expected. For example, 10=20, 15=15 checks two rows of 10 and one of 15 for a sum. Leave it blank to check only the total. Filters intersect the current context. Blanks, unstable values and mismatched references invalidate the run. A wrong expected result takes precedence over detected mutations. Check each row for surviving replacements.

Performance comparisons interpret the two-sided paired sign test at 5%. Repeat before making performance claims. New hierarchy previews identify which branch contributed trailing levels. Joined and expanded SQL steps can use distinct capitalized identifier names and must reference the correct previous binding.

#### Filter by another column
For a Sales table with Region and Amount, enter Region in Filter column and "East"=10, "West"=20 in Value = expected. Leave Filter column empty to filter the aggregate column. Text supports letters, numbers, spaces, underscores, dots and hyphens. Each case runs independently.

Merge previews support appended, explicitly inactive single-column relationships between same-type columns on different tables. Review endpoint names in the preview. Existing relationships must remain unchanged. Active relationships, ambiguous paths and security edits remain blocked. A preview cannot establish data uniqueness in the target database.

#### Lookup filters and relationship previews
For live mutation tests, enter Filter table and Filter column to check a related lookup value. Leave the table blank to filter the current table. Cross-table checks use RELATED over fact rows and require an active many-to-one path. An unavailable path should produce no score. Inspect the filtered totals before relying on a test.

An appended active relationship must explicitly specify many-to-one cardinality and one-way filtering, reference a declared key, connect separate components and use a model without roles. Unspecified or conflicting settings block the preview. These checks do not verify source data uniqueness. SQL join tracing also accepts omitted expansion aliases when the original field names do not collide.

#### Interpreting paired timings
With at least six pairs the live summary shows a conservative 95% interval for the median of candidate minus original timings. Negative values favor the candidate. The interval uses paired observations, including ties, and assumes independent samples from stable conditions. Cache and load effects can violate that assumption. Repeat comparisons in isolation.

An existing explicitly active relationship can be deactivated in a detached merge if its remaining properties are unchanged and the model has no roles. Review dependent calculations before applying the result. Lookup tests distinguish total, same-table and related-filter failures without echoing the submitted filter. Static join and append tracing can resolve bounded text bindings for a SQL server and database. No M code is executed.

#### Linked report filters

Report impact identifies visual filters separately, even when a visual also displays the measure. Merge models can reactivate a single unchanged inactive relationship with explicit many-to-one, one-direction settings, a declared key, disconnected components and no model roles. Review the preview before saving.

For live mutation tests, enter <20=15 to check that values below 20 produce 15. Use > for above. Range comparisons use integer thresholds and exclude blank values. Each expected value refers to the baseline result in its own filter context. Performance comparisons count faster, slower and tied candidate runs in original pair order. Source lineage recognizes supported nested joins with the join kind omitted.

#### Filter comparisons

Report impact separates query references, formatting and visual filters. Merge models checks up to 64 existing relationship activations together for cycles, duplicate paths, key eligibility and model roles before building the preview. Other relationship edits remain restricted.

Use <=20=35 to include the threshold in a numeric mutation assertion. Range checks exclude blanks. The live performance summary separates median candidate changes by execution order. If the direction switches, repeat the comparison before attributing a difference to a formula. Lineage can resolve Text.Replace bindings over known text with a nonempty search term and a result up to 256 characters.

#### Report fields and thresholds

Report impact can include locally saved reports with a remote connection. Enable the checkbox to see possible name matches. The connection is never opened and the report remains unverified. Merge preview supports removal of one explicitly inactive relationship when neither branch changes another relationship and the model has no roles. Check dependent formulas manually before accepting a removal.

Mutation filters accept decimal thresholds such as <=9.5=15. In Compare performance, choose a column aggregate and enter a Group by column from the same table. Leave it empty for the grand total. Grouped runs compare ordered keys and typed values on each read. Over 100 groups, all-blank results or mismatches withhold timings. Source lineage recognizes text bindings selected with if, text equality, then and else when both choices and the comparison are known.

#### Missing filters and malformed lists

To test a missing filter, choose the live grand total in Mutation tests, select Remove the assertion filter and supply at least one filter assertion. Each original value is checked against its expected result and a reference aggregate. The candidate runs the same formula without the assertion filter. The total validates the baseline and is excluded from the score. This never removes model security filters. Compare performance displays how many group keys and values were checked on every read.

Report impact flags malformed filter lists. Merge preview accepts up to 64 independent inactive relationship removals when both branches preserve the remaining order and definitions and the model has no roles or explicit relationship functions. Review dependencies before accepting. Source lineage folds Text.Trim over known text bindings.

#### Sort fields and tooltips

Report impact identifies visual sort and tooltip references separately. Active relationship removal is off by default. Enable it in Merge models only when the loss of filter propagation is intended. The preview requires explicit many-to-one, one-way edges and blocks roles and known relationship-dependent functions. Check dependent measures and reports before saving.

In live Mutation tests choose Exclude the boundary to compare <= with < or >= with > on each assertion. The total is a guard only. Blank or unstable results withhold the score. In Compare performance enter a second column in Then by to compare ordered combinations of up to 100 groups. Source lineage resolves Text.Start and Text.End with a known string and a literal count within the text length.

#### Explicit visual bindings

Report impact also reads explicit field bindings in PBIR visual containers 2.4.0, 2.12.0, 2.13.0 and 2.14.0. A report may mix versions. Text, images, shapes and groups may have no explicit field references. Treat these rows as manual review items. A field inventory counts references across visuals and usage types, so the same field can appear more than once.

#### Checking a report against its model

In Tools > Model analysis > Report impact select the model and the report folder containing definition.pbir. Leave Measure blank to inventory explicit visual columns and measures, including on reports without measures. For PBIP projects select the semantic model definition folder. A confirmed reference matches a local report path, table and field. Remote matches stay tentative. Inventory does not trace implicit calculations, guarantee remote identity or prove safe removal. Enter a measure to trace its impact instead. PBIR visual schema 2.16.0 is supported.

#### Validating paired results

The recorded performance comparison now requires populated row sets with at least one column. Each pair must agree with the initial result under the selected ordering, even when both sides change together. A mismatch suppresses timings. The live comparison already checks each read against its warm-up. Merge previews now reopen the serialized copy with TOM and verify single-column relationship endpoints before offering the output.

#### Repeated measures and mutations

Repeated measures in a paired test and identical aggregate mutations are rejected before sign-in. Connection time includes waiting for interactive sign-in and is excluded from query medians. Report query options retain tentative confidence on unverified remote models. Active relationship removal refuses explicit null security metadata. Lineage supports Text.Range with a literal zero-based offset and count on known text. Out-of-bounds ranges stay unresolved.

#### Boundary conditions and removal previews

Use Include the boundary to change strict filters into inclusive comparisons, for example <20=30 tests the effect of <=20. Live results show connection and sign-in time separately. The default overall limit is 180 seconds. An optional five-minute limit helps with slow sign-in. Individual command timeouts still apply.

Report impact distinguishes query option references. Active removal preview also recognizes the implicit active default on otherwise explicitly defined one-way many-to-one relationships. Source lineage resolves Text.BetweenDelimiters with known inputs and a matching pair of nonempty delimiters.
