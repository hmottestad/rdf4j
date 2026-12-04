# Move counted analytical operators into native LMDB evaluation

Maintain this ExecPlan according to `.agent/PLANS.md`. Work on `GH-0000-lmdb-fallback-analytics`. Commit `b6d31308f5` preserves the starting implementation, including the experimental routes in the ordinary evaluator.

## Purpose and context

Large analytical SPARQL queries can often count repeated keys directly in an LMDB B-tree. An ordered prefix run consists of consecutive matching statements that share leading index fields. Its row count includes duplicate solution occurrences. The native evaluator can choose such a scan when the store serves ordinary statement indexes, including when direct adjacency is disabled. The planner must compare this work with existing native execution on the actual snapshot.

The starting points are `LmdbNativeAggregatePlanner`, `NativeGroupStep` and `NativeAggregateAlternative` in `core/sail/lmdb/src/main/java/org/eclipse/rdf4j/sail/lmdb/evaluation/`. The first collects possible implementations of a GROUP. The second chooses among them at evaluation time. A prepared alternative describes and opens the same physical operation, under the query's cancellation token and memory ledger. The older `LmdbWeightedGroup` and `LmdbIndexedDistinctCount` in that directory are references for semantics and physical access. Their tests also cover query shapes beyond the first two milestones.

## Progress

- [x] Reproduce native analytical query work.
- [x] Validate and migrate predicate namespace grouping.
- [x] Validate and migrate aligned DISTINCT counts.
- [x] Verify pricing of covering adjacency metadata.
- [ ] in_progress — Profile class linkage and sparse controls.
- [ ] Evaluate counted joins and domain difference.
- [ ] Verify combined native and ordinary suites.

## Milestones and acceptance

1. Execute the original ANALYTICS catalog's namespace statement share (Q12) and predicate selectivity (Q11) with native evaluation enabled on the baseline. Record actual GROUP winners, typed ordered results and storage work. The earlier 643,297-quad TRAIN probe observed 643,297 BIND evaluations in Q12 and one full statement scan in Q11. Recheck these on the preserved branch before attributing any change to native execution.
2. For Q12, teach the native predicate classifier to use an exact predicate-leading B-tree run. Charge the cost of the B-tree scan and report its actual source. Evaluate the grouping key once per predicate, retain COUNT multiplicities and distinguish predicate DISTINCT from statement count. Exercise both adjacency modes and unsupported grouping expressions. The public-query test must catch the original extra work before editing production code.
3. For Q11, align group IDs from two ordered streams on the same snapshot. For the catalog's predicate grouping, the required orders are predicate/subject and predicate/object. Take per-group row multiplicity from one stream. Only publish output after groups and coverage align. Use the query ledger for retained results. Prove refusal before publication for missing orders, unstable bindings or insufficient memory. The default `spoc,posc` configuration is a missing-order control.
4. Following those migrations, profile class linkage against the existing native type matrix on dense and sparse inputs. Evaluate furnishing a shared budgeted membership table as a competing native candidate. Evaluate the indexed two-pattern grouped join outside the matrix's admitted orientations and the ordered COUNT DISTINCT anti-intersection for NOT EXISTS. Qualify each against the best existing native winner before retiring its fallback route.

## Execution and verification

From the repository root, use a private Git checkout on the measured revision and a workspace-local Maven repository. Keep full-corpus LMDB directories outside targets cleaned by Maven. Run the root quick clean install and use `python3 .codex/skills/mvnf/scripts/mvnf.py LmdbPredicatePlaneGroupingTest --retain-logs` for the first native regression. Select the new aligned DISTINCT test and the existing `LmdbMultiDistinctCountTest` for the second. Save each initial Surefire report before rerunning the selection. Exercise ordered typed results against a reference, including all aggregate aliases, sparse input, empty input, graph/dataset restrictions, incoming bindings, cancellation, early closure and memory refusal.

For performance, use private copies of the complete 14,561,110-statement corpus with identical indexes for each revision. Alternate warmed baseline and candidate JVMs in both orders. Record full consumption time, query-thread CPU and allocation, digests, actual operator selection and physical counters. Use a separate profile to locate where work moved. Use the automatic chooser for acceptance and document forced paths only as diagnostic controls. Run native-enabled adjacency-on controls and verify native-disabled semantics independently of the two experimental algorithms.

After integration, run `python3 .codex/skills/mvnf/scripts/mvnf.py core/queryalgebra/evaluation --retain-logs` and `python3 .codex/skills/mvnf/scripts/mvnf.py core/sail/lmdb --retain-logs` in the verified checkout. Inspect Surefire and Failsafe and triage any failure. Commit each accepted migration separately. Reproduce a trial by building its parent and candidate in isolated directories and copying the same original store for each. Historical commit `b6d31308f5` remains available for comparisons.

## Decision log

On December 4, 2026, the user chose namespace grouping first and aligned DISTINCT second. Remove the corresponding experimental ordinary behavior as each native equivalent is verified. Keep broader weighted expressions available until they have a verified native replacement. The overhead-only branch has its own PR.

## Surprises and discoveries

On the earlier native-enabled TRAIN probe, the out-degree histogram already used the run-count histogram and class linkage already used the type matrix. Namespace grouping had a native adjacency classifier whose reduction loop already consumed a prefix cursor. The ordinary index still needs its own cost and telemetry.

On the exact starting branch, two Q12 tests failed. An unforced ordinary-index query selected `irAggregateInterpreted`. In a separate adjacency-enabled case, the namespace classifier planned a language-tagged regex pattern even though SPARQL REPLACE requires a simple string. See `/private/tmp/rdf4j-native-q12-b6.OcdhSb/red/evidence.txt`. The Q11 baseline returned the correct typed counts including quads in multiple graphs, but its eligible native GROUP strategies had no aligned prefix scan. The focused run reported one failure. See `/private/tmp/rdf4j-native-aligned-prefix-b6.O0U7KM/red/evidence.txt`.

## Outcomes and retrospective

Q12 now admits the ordinary predicate-leading index in the native classifier and validates the string operands to REPLACE. A bounded distinct-prefix probe prices small predicate domains on the actual query snapshot. Optimized-plan inspection opens no cursor. The actual reduction reads exact predicate multiplicities and reports ordinary B-tree access separately from adjacency metadata.

The exact native Q12 patch passed 56 focused tests, including the two prior failures, memory and cancellation. On the full 14,561,110-statement corpus the normal native chooser opened `predicatePlaneGroups` on `posc`. The cost probe visited 116 predicates and examined 14,848 raw keys. The reducer classified all 116 predicates and returned the same 12 ordered, typed results as the original. The warmed, reversed-order comparison against `b6d31308f5` measured 10.744 s versus 16.121 ms full-result elapsed, 10.678 s versus 16.112 ms query-thread CPU, and 7.199 GB versus 3.871 MB allocated. The original plain execution opened the compiled wildcard aggregate. An independent executed explanation used its interpreted counterpart and recorded one BIND per statement. See `/private/tmp/rdf4j-native-analytics-b6.i9tTer/q12-sealed-native-abba/q12/summary.json` and `/private/tmp/rdf4j-native-q12-b6.OcdhSb/sealed/verified-gate.txt`. Fallback retirement and final combined validation follow separately.

Q11 now offers native aligned scans when two suitable ordinary index orders cover the same physical snapshot and all aggregate counts follow from their prefix multiplicities. On the full corpus, the automatic planner opened `alignedPrefixRunGroups` in both recorded executions. It visited 10,579,509 predicate/subject runs and 4,595,077 predicate/object runs, counted 14,561,110 rows once, and returned the same 116 ordered typed rows. Stock grouping spent considerable time merging temporary sort runs. The two-index candidate retained the finished groups in budgeted resident memory. On the original branch versus the native candidate, elapsed time fell from 14.271 s to 0.976 s, query-thread CPU from 13.709 s to 0.975 s, and allocation from 3.515 GB to 4.556 MB. The two opposite-order elapsed reductions were 93.07% and 93.25%. The 52 focused tests covered the missing-index control, graph multiplicities, snapshot isolation, early closure, cancellation, memory refusal and retry. See `/private/tmp/rdf4j-native-analytics-b6.i9tTer/q11-finalized-native-abba/q11/summary.json` and `/private/tmp/rdf4j-native-aligned-prefix-b6.O0U7KM/formatted-green/evidence.txt`.

The ordinary evaluator now returns the migrated namespace query to standard grouping. The shared shape matcher preserves the weighted extension for additional expressions and filters directly above GROUP. A hidden graph frame, a scoped variable or a nonstandard REPLACE implementation prevents native reduction. The initial three-test run caught two routing errors. All 59 focused cases subsequently passed. A second warmed comparison on the complete corpus measured 15.050 ms before retirement and 14.450 ms after it, with identical typed results. The two execution orders gave mixed timing differences. See `/private/tmp/rdf4j-native-q12-b6.OcdhSb/retirement/sealed/verified-gate.txt`.

The ordinary evaluator no longer opens two B-tree cursors for aligned DISTINCT. It still serves single-index grouping, histograms and filtered counts. The native-disabled regression first observed two prefix cursors. After removal it observed zero and all 421 focused cases passed, including 344 indexed-count parity cases. See `/private/tmp/rdf4j-native-aligned-prefix-b6.O0U7KM/retirement-green/evidence.txt`. Active cancellation on the complete corpus returned EOF in under 1.1 ms for both native operators. Both released their budgets and a subsequent query returned all expected groups.

With adjacency fully serving on TRAIN, Q11 regressed from 4.398 ms for adjacency metadata to 61.188 ms for aligned B-tree runs. Both returned the same nine typed rows. The adjacency producer priced its 37 header lookups and zero scanned rows, but the GROUP chooser overrode that with a generic scan estimate. Verify competitive selection with a serving snapshot as well as one without the metadata.

The chooser now uses the producer's complete quote when a serving adjacency aggregate proves zero scanned and decoded rows. Root walks and incomplete sources retain their scan estimates. The original build failed both the exact quote check on a small input and the automatic choice on a larger input. All 451 focused cases passed after repair. Both warmed executions on the 643,297-quad TRAIN store opened adjacency metadata and returned the same nine typed rows, measuring 5.351 ms versus 4.928 ms on the original branch. See `/private/tmp/rdf4j-native-adjacency-pricing.ooJLC2/choice-green/evidence.txt` and `/private/tmp/rdf4j-native-analytics-b6.i9tTer/q11-pricing-ready-reverse`.
