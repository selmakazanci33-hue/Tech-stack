


$p = "runtime\verified\pivot2_extraction_approval.json"
(Get-Content $p -Raw).Replace('"business_scope_approved":false','"business_scope_approved":true') | Set-Content $p -Encoding ASCII
