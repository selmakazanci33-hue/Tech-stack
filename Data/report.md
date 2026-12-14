


 Get-Content runtime\verified\pivot2_extraction_approval.json
{"widget_id":"67212f5223e43f0033fbd3a2","datasource":"MAIN","rows_dimension":"[enrollment_partners.business_name]","columns_dimension":"[enrollment.insurer_name]","measure_dimension":"[enrollment.id]","measure_aggregation":"count","definition_fingerprint":"sha256:fe4b3e399bdbb5f72df1024bdfdc267c6a08cecb7435af1bac3d371bf4383e3e","business_scope_approved":false}
PS C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation> Invoke-Item .\reports\weekly
Invoke-Item : Cannot find path 'C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\weekly' because it does not exist.
At line:1 char:1
+ Invoke-Item .\reports\weekly
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\Users\SelmaK...\reports\weekly:String) [Invoke-Item], ItemNotFoundException
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.InvokeItemCommand
 
PS C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation> 
