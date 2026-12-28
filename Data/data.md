python -m ede discover
2026-12-28 12:35:38,572 [INFO] ede: Run 814119805cef: discover
2026-12-28 12:35:41,358 [INFO] ede.sisense.browser: Launching installed browser channel: msedge (headless=False)
2026-12-28 12:35:41,783 [INFO] ede.sisense.auth: Saved session found; verifying
2026-12-28 12:35:45,726 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-28 12:35:45,726 [INFO] ede.sisense.auth: Saved session is expired or invalid; discarding it
2026-12-28 12:35:49,314 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-28 12:35:49,338 [INFO] ede.sisense.auth: Login form detected; credentials required
Sisense password (paste or type, then press Enter): 
2026-12-28 12:35:52,200 [INFO] ede.sisense.auth: Credentials submitted; waiting for the dashboard (complete MFA in the browser if prompted)
2026-12-28 12:35:54,680 [INFO] ede.sisense.auth: EDE dashboard id 670e6d8923e43f0033fa7ffd is loaded
2026-12-28 12:35:54,680 [INFO] ede.sisense.auth: Authentication successful
2026-12-28 12:35:54,706 [INFO] ede.sisense.auth: Session state saved under runtime/auth (never commit or copy this file)
2026-12-28 12:36:11,125 [INFO] ede.discovery.scroll: Vertical scroll step 1/12: position 1691 of 1697; JAQL requests observed so far: 2
2026-12-28 12:36:14,239 [INFO] ede.discovery.scroll: Vertical scroll step 2/12: position 1696 of 1697; JAQL requests observed so far: 2
2026-12-28 12:36:17,351 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 3 step(s) in 12.6 sec
2026-12-28 12:36:22,855 [INFO] ede.discovery.scroll: Widget horizontal scroll step 1 on widget-0: position 400 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:25,423 [INFO] ede.discovery.scroll: Widget horizontal scroll step 2 on widget-0: position 800 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:27,980 [INFO] ede.discovery.scroll: Widget horizontal scroll step 3 on widget-0: position 1200 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:30,561 [INFO] ede.discovery.scroll: Widget horizontal scroll step 4 on widget-0: position 1600 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:33,136 [INFO] ede.discovery.scroll: Widget horizontal scroll step 5 on widget-0: position 2000 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:35,712 [INFO] ede.discovery.scroll: Widget horizontal scroll step 6 on widget-0: position 2400 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:38,300 [INFO] ede.discovery.scroll: Widget horizontal scroll step 7 on widget-0: position 2800 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:40,890 [INFO] ede.discovery.scroll: Widget horizontal scroll step 8 on widget-0: position 3200 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:45,015 [INFO] ede.discovery.scroll: Widget horizontal scroll step 9 on widget-0: position 3600 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:47,592 [INFO] ede.discovery.scroll: Widget horizontal scroll step 10 on widget-0: position 3690 of 3690 (visible 784 px, content 4474 px); JAQL requests started so far: 2
2026-12-28 12:36:47,598 [INFO] ede.discovery.scroll: Widget horizontal sweep of widget-0 ended (END_OF_CONTAINER) after 11 step(s): WEBSOCKET_FRAMES_ONLY
Discovery status: DISCOVERY_PARTIAL
Dashboard: 670e6d8923e43f0033fa7ffd (EDE Detail)
JAQL requests observed: 2
JAQL attribution: {'attributed': 1, 'payload_has_no_widget_field': 1}
Unattributed JAQL payload keys: ['by', 'count', 'dashboard', 'datasource', 'isFilter', 'isMaskedResponse', 'metadata', 'offset', 'queryGuid']
JAQL started/finished: 2/2  first/last JAQL ms after listener: 8638/8823  events ignored after stop: 0
Same-host request patterns (method pattern: requests, statuses, allow-listed):
  POST /api/activities: 3 {'200': 3} EXCLUDED-BY-ALLOWLIST
  GET /api/globals: 2 {'200': 2}
  GET /api/v1/settings/public_settings: 2 {'200': 2}
  GET /api/v1/translations/en-US: 2 {'200': 2}
  POST /api/datasources/{datasource}/jaql: 2 {'200': 2} JAQL-ALLOWLISTED
  PUT /api/dashboards/{id}: 2 {'200': 2}
  GET /api/dashboards/{id}: 1 {'200': 1}
  GET /api/extplugins/config: 1 {'200': 1}
  GET /api/v1/events: 1 {'200': 1}
  GET /api/v1/events/count: 1 {'200': 1}
  GET /api/v1/exportModifications/config: 1 {'200': 1}
  GET /api/v1/navver: 1 {'200': 1}
  GET /api/v1/settings/system: 1 {'200': 1}
  GET /api/v1/translations/: 1 {'200': 1}
  GET /api/v1/usageanalytics/getDashboardTitles: 1 {'200': 1}
  GET /api/v2/datamodels/MAIN/bytitle: 1 {'200': 1}
  GET /api/v2/settings/ai: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/functions.json: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/groups.json: 1 {'200': 1}
  GET /resources/eucalyptus/grammar/quick-functions.mock.json: 1 {'200': 1}
  GET /styles/dashboard-style.css: 1 {'200': 1}
  POST /api/v1/authentication/login: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/authentication/tryLogin: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/dashboards/searches: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  POST /api/v1/elasticubes/getElasticubes: 1 {'200': 1} EXCLUDED-BY-ALLOWLIST
  WebSocket /gateway/: sent=16 received=31 sent-frames-mentioning-targets=0 namespaces={'/pivot2': 23, '/plugins': 9, '/pulse': 8}
    Frame categories: {'received:engineio_open': 1, 'received:engineio_pong': 2, 'received:event:listen': 3, 'received:event:other': 1, 'received:event:register': 3, 'received:pivot_data': 2, 'received:pivot_dataFinish': 2, 'received:pivot_finish': 2, 'received:pivot_grand': 1, 'received:pivot_headers': 2, 'received:pivot_metadata': 2, 'received:pivot_totalRows': 2, 'received:security_handshake': 3, 'received:socketio_connect': 5, 'sent:engineio_ping': 2, 'sent:event:_registerEvent': 3, 'sent:event:register': 3, 'sent:pivot_query': 2, 'sent:security_handshake': 3, 'sent:socketio_connect': 3}
    Namespace /: {'received:socketio_connect': 2}
    Namespace /pivot2: {'received:event:listen': 1, 'received:event:register': 1, 'received:pivot_data': 2, 'received:pivot_dataFinish': 2, 'received:pivot_finish': 2, 'received:pivot_grand': 1, 'received:pivot_headers': 2, 'received:pivot_metadata': 2, 'received:pivot_totalRows': 2, 'received:security_handshake': 1, 'received:socketio_connect': 1, 'sent:event:_registerEvent': 1, 'sent:event:register': 1, 'sent:pivot_query': 2, 'sent:security_handshake': 1, 'sent:socketio_connect': 1}
    Namespace /plugins: {'received:event:listen': 1, 'received:event:other': 1, 'received:event:register': 1, 'received:security_handshake': 1, 'received:socketio_connect': 1, 'sent:event:_registerEvent': 1, 'sent:event:register': 1, 'sent:security_handshake': 1, 'sent:socketio_connect': 1}
    Namespace /pulse: {'received:event:listen': 1, 'received:event:register': 1, 'received:security_handshake': 1, 'received:socketio_connect': 1, 'sent:event:_registerEvent': 1, 'sent:event:register': 1, 'sent:security_handshake': 1, 'sent:socketio_connect': 1}
  WebSocket frames after stop (keep-alives expected): 0
Scrolling: END_OF_PAGE after 3 step(s) in 12.6 sec (mode container); timeline {'initial_quiet_reached': True, 'jaql_after_initial_observation': 2, 'target_widget_ids_in_definition': {'Breakdown of Enrollments by EDE and Issuer': ['67212f5223e43f0033fbd3a2'], 'EDE Details': ['670e6d8923e43f0033fa7fff']}, 'jaql_after_scroll': 2, 'jaql_after_widget_scroll': 2, 'final_quiet_reached': True, 'jaql_at_stop': 2}
Breakdown widget scrolling (located by widget_id): horizontal effect WEBSOCKET_FRAMES_ONLY, nested vertical effect NO_SCROLLABLE_CONTAINER, requests during widget scroll {'jaql_requests_started': 0, 'same_host_tracked_requests': 0, 'websocket_frames_sent': 1, 'websocket_frames_received': 1, 'sent_frames_mentioning_targets': 0}
  Scroll containers inside the widget:
    widget-0 <div.pivot-scroller__view> axes=x visible=784x585 content=4474x585 at left=0 top=0
  Horizontal sweep widget-0: END_OF_CONTAINER after 11 step(s) (10 moved, mode scroll_position), position 3690/3690, 27.3 sec -> WEBSOCKET_FRAMES_ONLY {'jaql_requests_started': 0, 'same_host_tracked_requests': 0, 'websocket_frames_sent': 1, 'websocket_frames_received': 1, 'sent_frames_mentioning_targets': 0}
  Pivot DOM structure before_widget_scroll: elements=2380 text-leaf-elements=408 tables=4 roles=['button', 'combobox'] top-classes=['table-grid__cell', 'table-grid__cell--new', 'table-grid__cell-corner', 'table-grid__content', 'table-grid__content__wrapper', 'table-grid__content__inner'] numeric-attributes=[]
  Pivot DOM structure after_horizontal_scroll: elements=2380 text-leaf-elements=408 tables=4 roles=['button', 'combobox'] top-classes=['table-grid__cell', 'table-grid__cell--new', 'table-grid__cell-corner', 'table-grid__content', 'table-grid__content__wrapper', 'table-grid__content__inner'] numeric-attributes=[]
  Largest page-level scroll containers (5):
    page-4 <div.content> axes=y visible=799x624 content=799x2321 at left=0 top=1696
    page-5 <div.pivot-scroller__view> axes=x visible=784x622 content=1079x622 at left=0 top=0
    page-1 <div.tags-inner-container.content> axes=y visible=240x624 content=240x1871 at left=0 top=0
    page-2 <div.content> axes=y visible=241x605 content=241x1306 at left=0 top=0
    page-3 <div.content> axes=y visible=191x72 content=191x78 at left=0 top=0

Breakdown of Enrollments by EDE and Issuer: OBSERVED_VIA_PIVOT2_WEBSOCKET_PENDING_REVIEW (widget id 67212f5223e43f0033fbd3a2)
  Dashboard definition: type=pivot2 subtype=pivot2 datasource={'title': 'MAIN', 'fullname': 'localhost/MAIN', 'live': False}
    Panel rows (1):
        [rows] 'EDE Business Name' [enrollment_partners.business_name] datatype=text
    Panel values (1):
        [values] 'Enrollment Count' [enrollment.id] datatype=numeric agg=count IDENTIFIER-FIELD
    Panel columns (1):
        [columns] 'Issuer Name' [enrollment.insurer_name] datatype=text
    Panel filters (0):

EDE Details: OBSERVED (widget id 670e6d8923e43f0033fa7fff)
  Definition sha256:9aabc007b830d2e613db7d907d50baa2536c46d97bce6b6883a156c0ea565411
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
        filter: {"level": "years", "explicit": true, "multiSelection": true, "members": ["2027-01-01T00:00:00"]}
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

Pivot2 WebSocket transport: PIVOT2_WEBSOCKET_QUERY_CONFIRMED (2 pivot2 queries observed; paths ['/gateway/'], namespaces ['/pivot2', '/plugins', '/pulse'])
  Breakdown query id-cc0302fdeb: CONFIRMED_BY_WIDGET_ID (query widget reference equals the verified widget id); sent at 9008 ms
    Datasource: {'id': 'localhost_aMAIN', 'title': 'MAIN', 'fullname': 'localhost/MAIN', 'live': False}  Options: {'format': 'pivot', 'by': 'widget', 'count': -1, 'offset': 0, 'isMaskedResult': True, 'm2mThresholdFlag': 0, 'grandTotals': {'title': 'Grand Total'}}  Top-level keys: ['by', 'count', 'dashboard', 'datasource', 'format', 'grandTotals', 'isMaskedResult', 'm2mThresholdFlag', 'metadata', 'offset', 'widget', 'widgetType', 'xTenantId']
    Dimensions (2):
      [rows] 'EDE Business Name' [enrollment_partners.business_name] datatype=text
      [columns] 'Issuer Name' [enrollment.insurer_name] datatype=text
    Measures (1):
      [measures] 'Enrollment Count' [enrollment.id] datatype=numeric agg=count IDENTIFIER-FIELD
    Filters (11):
      [scope] 'Benefit Effective Date' [enrollment.benefit_effective_date (Calendar)] datatype=datetime level=years
        filter: {"level": "years", "explicit": true, "multiSelection": true, "members": ["2027-01-01T00:00:00"]}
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
    Identifier field [enrollment.id]: AGGREGATE_MEASURE (agg count, consumer-level output: False)
    Identifier field [cmr_household.id]: FILTER (agg None, consumer-level output: False)
    Identifier field [ssap_applications.application_status]: FILTER (agg None, consumer-level output: False)
    Identifier field [ssap_applications.id]: FILTER (agg None, consumer-level output: False)
    Identifier field [enrollment.id]: FILTER (agg None, consumer-level output: False)
    Identifier field [enrollee.exchg_indiv_identifier]: FILTER (agg None, consumer-level output: False)
    Response attribution: RESPONSE_ATTRIBUTED_COMPLETE (headers=True data-structure=True grand-total-structure=False completion=True unknown-types=0)
    Response: received=True order=['headers', 'metadata', 'data', 'dataFinish', 'totalRows', 'finish'] counts={'headers': 1, 'metadata': 1, 'data': 1, 'dataFinish': 1, 'totalRows': 1, 'finish': 1} frames=6 bytes=4815 finished=True error=False envelopes={'event_name': 6} correlation-formats=['opaque'] (values not recorded)
    Response schema: SCHEMA_MATCHES_SUPPORTED_LAYOUT issues=[] observations=['LIMIT_REACHED_NOT_REPORTED'] rejected-cell-formats={} truncation-check=ROW_COUNTS_COMPARED row-totals-source=False column-totals-source=False
      Schema profile headers: {'messages': 1, 'undecodable': 0, 'expected_row_length': 16, 'indexes_contiguous': True, 'root': 'object', 'root_has_children': True, 'root_marker': False, 'root_grand_total_index': False, 'column_counts_present': True, 'max_depth': 1, 'leaf_nodes': 16, 'leaves_with_integer_index': 16, 'distinct_leaf_indexes': 16, 'leaves_with_text_label': 16, 'non_object_nodes': 0, 'unrecognized_node_keys': 0, 'partial_nodes': 0}
      Schema profile metadata: {'messages': 1, 'undecodable': 0}
      Schema profile data: {'messages': 1, 'undecodable': 0, 'wrapped': 1, 'arrays': 1, 'unusable_messages': 0, 'row_nodes': 20, 'end_markers': 0, 'non_object_nodes': 0, 'rows_with_text_label': 20, 'rows_with_children': 0, 'rows_with_data_array': 20, 'partial_nodes': 0, 'unrecognized_node_keys': 0, 'min_data_length': 16, 'max_data_length': 16, 'cell_kinds': {'integer': 0, 'integral_float': 0, 'fractional': 0, 'negative': 0, 'null': 74, 'string': 246, 'boolean': 0, 'object': 0}, 'cell_formats': {'null': 74, 'integer': 0, 'integral_float': 0, 'string_ascii_unsigned_integer': 246, 'integer_out_of_range': 0, 'fractional': 0, 'negative': 0, 'non_finite_number': 0, 'boolean': 0, 'object': 0, 'string_integer_out_of_range': 0, 'string_leading_zero_integer': 0, 'string_formatted_integer': 0, 'string_integral_decimal': 0, 'string_fractional_numeric': 0, 'string_negative_numeric': 0, 'string_signed_positive': 0, 'string_scientific_notation': 0, 'string_non_finite': 0, 'string_empty': 0, 'string_whitespace_only': 0, 'string_surrounding_whitespace': 0, 'string_non_ascii_digits': 0, 'string_non_numeric': 0, 'string_unsupported_numeric_format': 0}}
      Schema profile dataFinish: {'messages': 1, 'undecodable': 0, 'rows_count_present': True, 'rows_count': 20, 'limit_reached': None, 'query_rows_count_present': False}
      Schema profile totalRows: {'messages': 1, 'undecodable': 0, 'rows_count_present': True, 'rows_count': 20, 'limit_reached': None, 'query_rows_count_present': False}
      Schema profile finish: {'messages': 1, 'undecodable': 0}
    Extraction: DISABLED_PENDING_APPROVAL (eligible for approval: True)
      Approval fingerprint: sha256:fe4b3e399bdbb5f72df1024bdfdc267c6a08cecb7435af1bac3d371bf4383e3e
      Plan-year filters: [{'dim': '[enrollment.benefit_effective_date (Calendar)]', 'years': ['2027'], 'member_count': 1, 'turned_off': False, 'exclusion': False}]; filters preserved: 11 (1 turned off)
    Selected: latest confirmed query with a complete attributed response
    Also attributed: id-8def3ac105 PROBABLE_BY_FIELD_OVERLAP RESPONSE_AMBIGUOUS_QUERY_NOT_CONFIRMED (definition identical: False)
  Response chains: 2 observed, 0 without a matching query, 0 unknown-type messages

Business filter review: BREAKDOWN_FILTERS_CAPTURED_FROM_PIVOT2_QUERY
  - PLAN_YEAR_UNVERIFIED [breakdown_pivot2_query] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - PERMISSION_STATUS_INCLUDES_NON_ACTIVE [breakdown_pivot2_query] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
  - PERMISSION_FILTER_NESTED_EXCLUSION [breakdown_pivot2_query] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
  - PERMISSION_FILTER_TURNED_OFF [breakdown_pivot2_query] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
  - PLAN_YEAR_UNVERIFIED [ede_details_observed_jaql] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - PERMISSION_STATUS_INCLUDES_NON_ACTIVE [ede_details_observed_jaql] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
  - PERMISSION_FILTER_NESTED_EXCLUSION [ede_details_observed_jaql] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
  - PERMISSION_FILTER_TURNED_OFF [ede_details_observed_jaql] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
  - PLAN_YEAR_UNVERIFIED [dashboard_definition] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - PERMISSION_STATUS_INCLUDES_NON_ACTIVE [dashboard_definition] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
  - PERMISSION_FILTER_NESTED_EXCLUSION [dashboard_definition] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
  - PERMISSION_FILTER_TURNED_OFF [dashboard_definition] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
  Plan years in breakdown_pivot2_query: ['2027']
  Plan years in dashboard_definition: ['2027']
  Plan years in ede_details_observed_jaql: ['2027']
  Dashboard filter [enrollment.benefit_effective_date (Calendar)] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollment_partners.business_name] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollment.insurance_type_description] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [cmr_household.id] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [ssap_applications.application_status] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [ssap_applications.id] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollment.id] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollment.enrollment_status_description] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollee.exchg_indiv_identifier] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [enrollee.enrollee_status_description] -> Breakdown: EXPECTED_INHERITED
  Dashboard filter [partner_permissions.status] -> Breakdown: EXPECTED_INHERITED

Date fields used on this dashboard: 1
  MAIN [enrollment.benefit_effective_date (Calendar)] type=datetime titles=['Benefit Effective Date'] used by ['dashboard filter', 'Breakdown query [scope]']
  Datasource load time in metadata: not present

Blockers:
  - BREAKDOWN_TRANSPORT_PIVOT2_WEBSOCKET: The Breakdown widget's own query was observed on the Sisense pivot2 WebSocket, not the REST JAQL endpoint, so the REST extraction path does not apply as built. Review the captured definition and response structure, then approve an extraction method.
2026-12-28 12:36:53,166 [INFO] ede.discovery.runner: Discovery report: C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.json
2026-12-28 12:36:53,166 [INFO] ede.discovery.runner: Discovery report (HTML): C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\reports\discovery\ede_widget_discovery.html
(.venv) PS C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automa
