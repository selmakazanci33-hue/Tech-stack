 .\.venv\Scripts\Python.exe -m ede discover        
2026-12-14 05:49:50,866 [INFO] ede: Run e13a19a87fc5: discover
2026-12-14 05:49:54,198 [INFO] ede.sisense.browser: Launching installed browser channel: msedge (headless=False)
2026-12-14 05:49:54,542 [INFO] ede.sisense.auth: Saved session found; verifying
2026-12-14 05:50:00,359 [INFO] ede.sisense.auth: Dashboard navigation landed on: dashboard
2026-12-14 05:50:00,491 [INFO] ede.sisense.auth: EDE dashboard id 670e6d8923e43f0033fa7ffd is loaded
2026-12-14 05:50:00,491 [INFO] ede.sisense.auth: Sisense session verified (saved state)
2026-12-14 05:50:17,107 [INFO] ede.discovery.scroll: Vertical scroll step 1/12: position 1645 of 1645; JAQL requests observed so far: 1
2026-12-14 05:50:20,287 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 2 step(s) in 9.6 sec
2026-12-14 05:50:27,777 [INFO] ede.discovery.scroll: Widget horizontal scroll step 1 on widget-0: position 400 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:30,433 [INFO] ede.discovery.scroll: Widget horizontal scroll step 2 on widget-0: position 800 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:33,076 [INFO] ede.discovery.scroll: Widget horizontal scroll step 3 on widget-0: position 1200 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:35,725 [INFO] ede.discovery.scroll: Widget horizontal scroll step 4 on widget-0: position 1600 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:38,370 [INFO] ede.discovery.scroll: Widget horizontal scroll step 5 on widget-0: position 2000 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:41,004 [INFO] ede.discovery.scroll: Widget horizontal scroll step 6 on widget-0: position 2400 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:43,666 [INFO] ede.discovery.scroll: Widget horizontal scroll step 7 on widget-0: position 2800 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:46,325 [INFO] ede.discovery.scroll: Widget horizontal scroll step 8 on widget-0: position 3200 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:50,010 [INFO] ede.discovery.scroll: Widget horizontal scroll step 9 on widget-0: position 3598 of 3598 (visible 784 px, content 4382 px); JAQL requests started so far: 1
2026-12-14 05:50:50,016 [INFO] ede.discovery.scroll: Widget horizontal sweep of widget-0 ended (END_OF_CONTAINER) after 10 step(s): WEBSOCKET_FRAMES_ONLY
Discovery status: DISCOVERY_BLOCKED
Dashboard: 670e6d8923e43f0033fa7ffd (EDE Detail)
JAQL requests observed: 1
JAQL attribution: {'attributed': 1}
JAQL started/finished: 1/1  first/last JAQL ms after listener: 5558/5558  events ignored after stop: 0
Same-host request patterns (method pattern: requests, statuses, allow-listed):
  POST /api/activities: 3 {'200': 3} EXCLUDED-BY-ALLOWLIST
  GET /api/dashboards/{id}: 1 {'200': 1}
  GET /api/extplugins/config: 1 {'200': 1}
  GET /api/globals: 1 {'200': 1}
  GET /api/v1/events: 1 {'200': 1}
  GET /api/v1/events/count: 1 {'200': 1}
  GET /api/v1/exportModifications/config: 1 {'200': 1}
  GET /api/v1/navver: 1 {'200': 1}
  GET /api/v1/settings/public_settings: 1 {'200': 1}
  GET /api/v1/settings/system: 1 {'200': 1}
  GET /api/v1/translations/: 1 {'200': 1}
  GET /api/v1/translations/en-US: 1 {'200': 1}
  GET /api/v1/usageanalytics/getDashboardTitles: 1 {'200': 1}
  GET /api/v2/datamodels/MAIN/bytitle: 1 {'200': 1}
  GET /api/v2/settings/ai: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/functions.json: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/groups.json: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/quick-functions.mock.json: 1 {'200': 1}
  GET /styles/dashboard-style.css: 1 {'200': 1}
  POST /api/datasources/{datasource}/jaql: 1 {'200': 1} JAQL-ALLOWLISTED
  POST /api/v1/dashboards/searches: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/elasticubes/getElasticubes: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/logs/timer: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/usageanalytics/log-action: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  PUT /tracknavigation: 1 {'200': 1}
  WebSocket /gateway/: sent=16 received=31 sent-frames-mentioning-targets=0
Scrolling: END_OF_PAGE after 2 step(s) in 9.6 sec (mode container); timeline {'initial_quiet_reached': True, 'jaql_after_initial_observation': 1, 'target_widget_ids_in_definition': {'Breakdown of Enrollments by EDE and Issuer': ['67212f5223e43f0033fbd3a2'], 'EDE Details': ['670e6d8923e43f0033fa7fff']}, 'jaql_after_scroll': 1, 'jaql_after_widget_scroll': 1, 'final_quiet_reached': True, 'jaql_at_stop': 1}
Breakdown widget scrolling (located by widget_id): horizontal effect WEBSOCKET_FRAMES_ONLY, nested vertical effect NO_SCROLLABLE_CONTAINER, requests during widget scroll {'jaql_requests_started': 0, 'same_host_tracked_requests': 0, 'websocket_frames_sent': 1, 'websocket_frames_received': 1, 'sent_frames_mentioning_targets': 0}
  Scroll containers inside the widget:
    widget-0 <div.pivot-scroller__view> axes=x visible=784x559 content=4382x559 at left=0 top=0
  Horizontal sweep widget-0: END_OF_CONTAINER after 10 step(s) (9 moved, mode scroll_position), position 3598/3598, 24.9 sec -> WEBSOCKET_FRAMES_ONLY {'jaql_requests_started': 0, 'same_host_tracked_requests': 0, 'websocket_frames_sent': 1, 'websocket_frames_received': 1, 'sent_frames_mentioning_targets': 0}
  Largest page-level scroll containers (4):
    page-3 <div.content> axes=y visible=799x624 content=799x2269 at left=0 top=1645
    page-4 <div.pivot-scroller__view> axes=x visible=784x596 content=1034x596 at left=0 top=0
    page-1 <div.tags-inner-container.content> axes=y visible=240x624 content=240x1839 at left=0 top=0
    page-2 <div.content> axes=y visible=241x605 content=241x1221 at left=0 top=0

Breakdown of Enrollments by EDE and Issuer: NOT_OBSERVED (widget id None)
  Dashboard definition: type=pivot2 subtype=pivot2 datasource={'title': 'MAIN', 'fullname': 'localhost/MAIN', 'live': False}
    Panel rows (1):
        [rows] 'EDE Business Name' [enrollment_partners.business_name] datatype=text
    Panel values (1):
        [values] 'Enrollment Count' [enrollment.id] datatype=numeric agg=count IDENTIFIER-FIELD
    Panel columns (1):
        [columns] 'Issuer Name' [enrollment.insurer_name] datatype=text
    Panel filters (0):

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
  Dashboard definition: type=tablewidget subtype=tablewidget datasource={'title': 'MAIN', 'fullname': 'localhost/MAIN', 'live': False}
    Panel columns (10):
        [columns] 'Business Name' [enrollment_partners.business_name] datatype=text
        [columns] 'Default Broker NPN' [enrollment_partners.default_broker_npn] datatype=text
        [columns] 'HIOS Issuer ID' [enrollment_partners.hios_issuer_id] datatype=text
        [columns] 'Status' [partner_permissions.status] datatype=text
        [columns] 'External HH Case ID' [partner_permissions.external_household_case_id] datatype=text IDENTIFIER-FIELD
        [columns] 'CMR Household ID' [cmr_household.id] datatype=numeric IDENTIFIER-FIELD
        [columns] 'Application ID' [ssap_applications.id] datatype=numeric IDENTIFIER-FIELD
        [columns] 'Enrollment ID' [enrollment.id] datatype=numeric IDENTIFIER-FIELD
        [columns] 'EDE Level' [enrollment_partners.ede_level] datatype=numeric
        [columns] 'Is Carrier Partner?' [enrollment_partners.is_carrier_partner] datatype=text DISABLED
    Panel filters (0):

Business filter review: BREAKDOWN_FILTERS_FROM_DEFINITION_ONLY
  - PLAN_YEAR_UNVERIFIED [ede_details_observed_jaql] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2025']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - PERMISSION_STATUS_INCLUDES_NON_ACTIVE [ede_details_observed_jaql] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
  - PERMISSION_FILTER_TURNED_OFF [ede_details_observed_jaql] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
  - PLAN_YEAR_UNVERIFIED [dashboard_definition] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2025']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - PERMISSION_STATUS_INCLUDES_NON_ACTIVE [dashboard_definition] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
  - PERMISSION_FILTER_TURNED_OFF [dashboard_definition] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.

Blockers:
  - BREAKDOWN_WIDGET_NOT_OBSERVED (critical): No observed JAQL request was attributed to a widget titled 'Breakdown of Enrollments by EDE and Issuer'. The widget is present in the dashboard definition but issued no JAQL request on the allow-listed endpoint (it may use another query channel or did not load).
2026-12-14 05:50:55,355 [INFO] ede.discovery.runner: Discovery report: C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.json
2026-12-14 05:50:55,355 [INFO] ede.discovery.runner: Discovery report (HTML): C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.html
