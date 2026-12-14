


New-Item -ItemType Directory -Force -Path "runtime\verified" | Out-Null

@'
{
  "widget_id": "67212f5223e43f0033fbd3a2",
  "datasource": "MAIN",
  "rows_dimension": "[enrollment_partners.business_name]",
  "columns_dimension": "[enrollment.insurer_name]",
  "measure_dimension": "[enrollment.id]",
  "measure_aggregation": "count",
  "definition_fingerprint": "sha256:fe4b3e399bdbb5f72df1024bdfdc267c6a08cecb7435af1bac3d371bf4383e3e",
  "business_scope_approved": false
}
'@ | Set-Content -Path "runtime\verified\pivot2_extraction_approval.json" -Encoding ascii
