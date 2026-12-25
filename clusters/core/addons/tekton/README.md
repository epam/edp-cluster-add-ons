# Tekton Results: PostgreSQL indexes

The add-on does not create these indexes. Apply them once to the `results` `PostgresCluster` in `tekton-pipelines`.

```bash
PG_POD=$(kubectl get pods -n tekton-pipelines \
  -l postgres-operator.crunchydata.com/cluster=results,postgres-operator.crunchydata.com/role=master \
  -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n tekton-pipelines "$PG_POD" -c database -- psql -U postgres -d results \
  -c "CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_records_parent_type_created ON records (parent, type, created_time DESC);" \
  -c "CREATE INDEX CONCURRENTLY IF NOT EXISTS results_annotations ON results USING GIN (annotations jsonb_path_ops);"
```

Only for queries that filter on `recordsummary_annotations`:

```bash
kubectl exec -n tekton-pipelines "$PG_POD" -c database -- psql -U postgres -d results \
  -c "CREATE INDEX CONCURRENTLY IF NOT EXISTS record_summary_annotations ON results USING GIN (recordsummary_annotations jsonb_path_ops);"
```
