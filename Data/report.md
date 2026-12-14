 .\.venv\Scripts\Python.exe -m ede discover --interactive --max-scroll-steps 25

2026-12-14 05:02:02,689 [INFO] ede: Run 6b34aed53cef: discover
2026-12-14 05:02:03,360 [INFO] ede.sisense.browser: Launching installed browser channel: msedge (headless=False)
2026-12-14 05:02:03,707 [INFO] ede.sisense.auth: Saved session found; verifying
2026-12-14 05:02:09,502 [INFO] ede.sisense.auth: Dashboard navigation landed on: dashboard
2026-12-14 05:02:09,566 [INFO] ede.sisense.auth: EDE dashboard id 670e6d8923e43f0033fa7ffd is loaded
2026-12-14 05:02:09,566 [INFO] ede.sisense.auth: Sisense session verified (saved state)
2026-12-14 05:03:32,367 [INFO] ede.discovery.scroll: Scroll step 1/25; JAQL requests observed so far: 1
2026-12-14 05:03:32,401 [INFO] ede.discovery.scroll: Scroll step 2/25; JAQL requests observed so far: 1
2026-12-14 05:03:32,462 [INFO] ede.discovery.scroll: Scroll step 3/25; JAQL requests observed so far: 1
2026-12-14 05:03:32,509 [INFO] ede.discovery.scroll: Scroll step 4/25; JAQL requests observed so far: 1
2026-12-14 05:03:32,549 [INFO] ede.discovery.scroll: Scroll step 5/25; JAQL requests observed so far: 1
2026-12-14 05:03:32,602 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 6 step(s)
Interactive window: scroll the dashboard in the browser if a target widget has not loaded (do not change filters), then press Enter here to finish observation... 
Discovery status: DISCOVERY_BLOCKED
Dashboard: 670e6d8923e43f0033fa7ffd (EDE Detail)
JAQL requests observed: 1

Breakdown of Enrollments by EDE and Issuer: NOT_OBSERVED (widget id None)

EDE Details: OBSERVED (widget id 670e6d8923e43f0033fa7fff)
  Definition sha256:e7c722b0992bac72f7dd223e82cae306888e3b2181556cbe2bbc269923fe62c7
    Endpoint: /api/datasources/MAIN/jaql  Datasource: MAIN
    Request settings: {'count': 220, 'offset': 0, 'isMaskedResult': True, 'format': 'json'}
    Dimensions (9):
      [None] 'Business Name' [enrollment_partners.business_name] datatype=text
      [None] 'Default Broker NPN' [enrollment_partners.default_broker_npn] datatype=text
      [rows] 'HIOS Issuer ID' [enrollment_partners.hios_issuer_id] datatype=text
      [rows] 'Status' [partner_permissions.status] datatype=text
      [measures] 'External HH Case ID' [partner_permissions.external_household_case_id] datatype=text IDENTIFIER-FIELD
      [None] 'CMR Household ID' [cmr_household.id] datatype=numeric IDENTIFIER-FIELD
      [None] 'Application ID' [ssap_applications.id] datatype=numeric IDENTIFIER-FIELD
      [None] 'Enrollment ID' [enrollment.id] datatype=numeric IDENTIFIER-FIELD
      [None] 'EDE Level' [enrollment_partners.ede_level] datatype=numeric
    Measures (0):
    Filters (11):
      [scope] 'Benefit Effective Date' [enrollment.benefit_effective_date (Calendar)] datatype=datetime level=years
        filter: {"level": "years", "explicit": true, "multiSelection": true, "members": ["2025-01-01T00:00:00"]}
      [scope] 'EDE Business Name' [enrollment_partners.business_name] datatype=text
        filter: {"explicit": false, "multiSelection": true, "all": true}
      [scope] 'Insurance Type' [enrollment.insurance_type_description] datatype=text
        filter: {"explicit": true, "multiSelection": true, "members": ["Dental", "Health"]}
      [scope] 'CMR Household ID' [cmr_household.id] datatype=numeric IDENTIFIER-FIELD
        filter: {"explicit": false, "multiSelection": true, "all": true}
      [scope] 'Application Status' [ssap_applications.application_status] datatype=text IDENTIFIER-FIELD
        filter: {"explicit": true, "multiSelection": true, "members": {"redacted": true, "member_count": 1}}
      [scope] 'Application ID' [ssap_applications.id] datatype=numeric IDENTIFIER-FIELD
        filter: {"explicit": false, "multiSelection": true, "all": true}
      [scope] 'Enrollment ID' [enrollment.id] datatype=numeric IDENTIFIER-FIELD
        filter: {"explicit": false, "multiSelection": true, "all": true}
      [scope] 'Enrollment Status' [enrollment.enrollment_status_description] datatype=text
        filter: {"explicit": true, "multiSelection": true, "members": ["Enrolled", "Pending"]}
      [scope] 'Exchange Individual ID' [enrollee.exchg_indiv_identifier] datatype=text IDENTIFIER-FIELD
        filter: {"explicit": false, "multiSelection": true, "all": true}
      [scope] 'Enrollee Status' [enrollee.enrollee_status_description] datatype=text
        filter: {"explicit": true, "multiSelection": true, "members": ["Enrolled", "Pending"]}
      [scope] 'Parner Permission Status' [partner_permissions.status] datatype=text
        filter: {"explicit": true, "multiSelection": true, "members": ["ACTIVE", "INACTIVE"], "filter": {"turnedOff": true, "exclude": {"members": ["INACTIVE"]}}}
  Response: NOT READ (consumer-level widget)

Blockers:
  - BREAKDOWN_WIDGET_NOT_OBSERVED (critical): No observed JAQL request was attributed to a widget titled 'Breakdown of Enrollments by EDE and Issuer'. The widget is present in the dashboard definition but issued no JAQL request on the allow-listed endpoint (it may use another query channel or did not load).
2026-12-14 05:08:08,634 [INFO] ede.discovery.runner: Discovery report: C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.json
2026-12-14 05:08:08,635 [INFO] ede.discovery.runner: Discovery report (HTML): C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.html
PS C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automat
