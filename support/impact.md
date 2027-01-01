An empty match list alone cannot establish that deleting a measure is safe. Unresolved bindings, remote connections and unsupported visuals can hide dependencies.

1. Open Tools > Model analysis > Report impact. Choose the model file and enter the measure name.
2. Under Report folder, choose the folder containing definition.pbir. Use Add report for other reports bound to the same local model.
3. Choose Scan report. Follow the report, page and visual names to inspect each direct reference and any indirect paths through other measures.
4. Check Page filters and Report filters separately. Their matches do not increase the scanned visual count. Review all coverage gaps before removing anything.
