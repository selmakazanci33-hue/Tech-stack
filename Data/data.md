

 python -m ede discover-schema
2026-12-28 13:03:13,284 [INFO] ede: Run 74639afdfad4: discover-schema
2026-12-28 13:03:13,832 [INFO] ede.sisense.browser: Launching installed browser channel: msedge (headless=False)
2026-12-28 13:03:14,142 [INFO] ede.sisense.auth: Saved session found; verifying
2026-12-28 13:03:18,024 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-28 13:03:18,025 [INFO] ede.sisense.auth: Saved session is expired or invalid; discarding it
2026-12-28 13:03:21,645 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-28 13:03:21,671 [INFO] ede.sisense.auth: Login form detected; credentials required
Sisense password (paste or type, then press Enter): 
2026-12-28 13:03:26,471 [INFO] ede.sisense.auth: Credentials submitted; waiting for the dashboard (complete MFA in the browser if prompted)
2026-12-28 13:03:29,569 [INFO] ede.sisense.auth: EDE dashboard id 670e6d8923e43f0033fa7ffd is loaded
2026-12-28 13:03:29,569 [INFO] ede.sisense.auth: Authentication successful
2026-12-28 13:03:29,582 [INFO] ede.sisense.auth: Session state saved under runtime/auth (never commit or copy this file)
2026-12-28 13:03:42,956 [INFO] ede.discovery.scroll: Vertical scroll step 1/12: position 700 of 1697; JAQL requests observed so far: 2
2026-12-28 13:03:46,064 [INFO] ede.discovery.scroll: Vertical scroll step 2/12: position 1400 of 1697; JAQL requests observed so far: 2
2026-12-28 13:03:49,190 [INFO] ede.discovery.scroll: Vertical scroll step 3/12: position 1696 of 1697; JAQL requests observed so far: 2
2026-12-28 13:03:54,452 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 4 step(s) in 14.7 sec
Datasource schema: METADATA_WITHOUT_COLUMNS
  The metadata response loaded but lists no columns, so this account does not receive the field list.
Metadata responses:
  GET /api/v2/datamodels/MAIN/bytitle: HTTP 200, METADATA_WITHOUT_COLUMNS, 0 columns
    Structure (names and types only): {"type": "object", "key_count": 3, "unlisted_keys": 0, "keys": {"title": "string", "lastBuildTime": "string", "lastSuccessfulBuildStartTime": "string"}}
2026-12-28 13:03:54,698 [INFO] ede.discovery.schema_metadata: Datasource schema report: C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_datasource_schema.json
(.venv) PS C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation> 
