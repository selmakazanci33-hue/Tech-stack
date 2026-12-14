
 .\.venv\Scripts\Python.exe -m unittest discover -s tests -t .
............................Discovery status: DISCOVERY_BLOCKED
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (None)
JAQL requests observed: 0
JAQL attribution: {}

Breakdown of Enrollments by EDE and Issuer: NOT_OBSERVED (widget id None)

EDE Details: NOT_OBSERVED (widget id None)
  Response: NOT READ (consumer-level widget)

Pivot2 WebSocket transport: PIVOT2_QUERY_NOT_OBSERVED (0 pivot2 queries observed; paths [], namespaces [])

Business filter review: BREAKDOWN_FILTERS_NOT_CAPTURED

Blockers:
  - NO_DASHBOARD_QUERY_TRAFFIC (critical): No JAQL requests matching /api/datasources/<datasource>/jaql were observed.
.Discovery status: DISCOVERY_COMPLETE_PENDING_REVIEW
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (Synthetic EDE Dashboard)
JAQL requests observed: 3
JAQL attribution: {'attributed': 3}

Breakdown of Enrollments by EDE and Issuer: OBSERVED_PENDING_REVIEW (widget id bbbbbbbbbbbbbbbbbbbbbbbb)
  Definition sha256:f499dca71f6ce9063212361a530848d36f4cc9ccc0437cc6d3fb0fe5452b4466
    Endpoint: /api/datasources/SyntheticEDE/jaql  Datasource: SyntheticEDE
    Request settings: {'count': 50000, 'offset': 0, 'isMaskedResult': True, 'format': 'json'}
    Dimensions (2):
      [rows] 'EDE Partner' [synthetic_partner.partner_name] datatype=text
      [rows] 'Issuer' [synthetic_issuer.issuer_name] datatype=text
    Measures (1):
      [measures] 'Enrollments' formula=COUNT([ab12])
        context: {"[ab12]": {"table": "synthetic_enrollment", "column": "row_key", "dim": "[synthetic_enrollment.row_key]", "datatype": "text", "title": "row_key"}}
    Filters (1):
      [scope] 'Plan Year' [synthetic_enrollment.plan_year] datatype=numeric
        filter: {"explicit": true, "multiSelection": true, "members": [2099]}
  Response: layout=rows_of_cells rows=3 columns=3 headers=['EDE Partner', 'Issuer', 'Enrollments'] possibly_truncated=False

EDE Details: OBSERVED (widget id cccccccccccccccccccccccc)
  Definition sha256:dc40e3d89a3045396600c064a0c21c0e83e2c08fa015b4018bde5cc9b3e4f878
    Endpoint: /api/datasources/SyntheticEDE/jaql  Datasource: SyntheticEDE
    Request settings: {'count': 200, 'offset': 0}
    Dimensions (2):
      [rows] 'Enrollment ID' [synthetic_enrollment.enrollment_id] datatype=numeric IDENTIFIER-FIELD
      [rows] 'HIOS ID' [synthetic_enrollment.hios_issuer_id] datatype=text
    Measures (0):
    Filters (1):
      [scope] 'Household' [synthetic_household.household_id] datatype=numeric IDENTIFIER-FIELD
        filter: {"explicit": true, "members": {"redacted": true, "member_count": 2}}
  Response: NOT READ (consumer-level widget)

Pivot2 WebSocket transport: PIVOT2_QUERY_NOT_OBSERVED (0 pivot2 queries observed; paths [], namespaces [])

Business filter review: BREAKDOWN_FILTERS_CAPTURED
  - PLAN_YEAR_UNVERIFIED [breakdown_observed_jaql] [synthetic_enrollment.plan_year]: Year filter members ['2099']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - FILTER_PRESENT_IN_ONE_WIDGET_ONLY: [synthetic_enrollment.plan_year] breakdown
  - FILTER_PRESENT_IN_ONE_WIDGET_ONLY: [synthetic_household.household_id] ede_details

Blockers: none
.Discovery status: DISCOVERY_COMPLETE_PENDING_REVIEW
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (Synthetic EDE Dashboard)
JAQL requests observed: 3
JAQL attribution: {'attributed': 3}

Breakdown of Enrollments by EDE and Issuer: OBSERVED_PENDING_REVIEW (widget id bbbbbbbbbbbbbbbbbbbbbbbb)
  Definition sha256:f499dca71f6ce9063212361a530848d36f4cc9ccc0437cc6d3fb0fe5452b4466
    Endpoint: /api/datasources/SyntheticEDE/jaql  Datasource: SyntheticEDE
    Request settings: {'count': 50000, 'offset': 0, 'isMaskedResult': True, 'format': 'json'}
    Dimensions (2):
      [rows] 'EDE Partner' [synthetic_partner.partner_name] datatype=text
      [rows] 'Issuer' [synthetic_issuer.issuer_name] datatype=text
    Measures (1):
      [measures] 'Enrollments' formula=COUNT([ab12])
        context: {"[ab12]": {"table": "synthetic_enrollment", "column": "row_key", "dim": "[synthetic_enrollment.row_key]", "datatype": "text", "title": "row_key"}}
    Filters (1):
      [scope] 'Plan Year' [synthetic_enrollment.plan_year] datatype=numeric
        filter: {"explicit": true, "multiSelection": true, "members": [2099]}
  Response: layout=rows_of_cells rows=3 columns=3 headers=['EDE Partner', 'Issuer', 'Enrollments'] possibly_truncated=False

EDE Details: OBSERVED (widget id cccccccccccccccccccccccc)
  Definition sha256:dc40e3d89a3045396600c064a0c21c0e83e2c08fa015b4018bde5cc9b3e4f878
    Endpoint: /api/datasources/SyntheticEDE/jaql  Datasource: SyntheticEDE
    Request settings: {'count': 200, 'offset': 0}
    Dimensions (2):
      [rows] 'Enrollment ID' [synthetic_enrollment.enrollment_id] datatype=numeric IDENTIFIER-FIELD
      [rows] 'HIOS ID' [synthetic_enrollment.hios_issuer_id] datatype=text
    Measures (0):
    Filters (1):
      [scope] 'Household' [synthetic_household.household_id] datatype=numeric IDENTIFIER-FIELD
        filter: {"explicit": true, "members": {"redacted": true, "member_count": 2}}
  Response: NOT READ (consumer-level widget)

Pivot2 WebSocket transport: PIVOT2_QUERY_NOT_OBSERVED (0 pivot2 queries observed; paths [], namespaces [])

Business filter review: BREAKDOWN_FILTERS_CAPTURED
  - PLAN_YEAR_UNVERIFIED [breakdown_observed_jaql] [synthetic_enrollment.plan_year]: Year filter members ['2099']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
  - FILTER_PRESENT_IN_ONE_WIDGET_ONLY: [synthetic_enrollment.plan_year] breakdown
  - FILTER_PRESENT_IN_ONE_WIDGET_ONLY: [synthetic_household.household_id] ede_details

Blockers: none
.......................Interactive observation window reached its 5 sec limit
........................sC:\Program Files\Python314\Lib\asyncio\base_events.py:758: ResourceWarning: unclosed event loop <ProactorEventLoop running=False closed=False debug=False>
  _warn(f"unclosed event loop {self!r}", ResourceWarning, source=self)
ResourceWarning: Enable tracemalloc to get the object allocation traceback
Exception ignored while calling deallocator <function BaseEventLoop.__del__ at 0x000002E3EF3B1B10>:
Traceback (most recent call last):
  File "C:\Program Files\Python314\Lib\asyncio\base_events.py", line 760, in __del__
    self.close()
  File "C:\Program Files\Python314\Lib\asyncio\proactor_events.py", line 696, in close
    self._close_self_pipe()
  File "C:\Program Files\Python314\Lib\asyncio\proactor_events.py", line 778, in _close_self_pipe
    self._ssock.close()
AttributeError: 'ProactorEventLoop' object has no attribute '_ssock'
..........F...........s..................................2026-12-14 06:37:02,182 [INFO] ede.discovery.scroll: Vertical scroll step 1/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,182 [INFO] ede.discovery.scroll: Vertical scroll step 2/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,182 [INFO] ede.discovery.scroll: Vertical scroll step 3/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,182 [INFO] ede.discovery.scroll: Vertical scroll step 4/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,182 [INFO] ede.discovery.scroll: Vertical scroll step 5/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Vertical scroll step 6/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Vertical scroll step 7/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Vertical scroll step 8/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Vertical scroll step 9/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Vertical scroll step 10/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,183 [INFO] ede.discovery.scroll: Scrolling stopped: MAX_STEPS after 10 step(s) in 30.0 sec
.2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Vertical scroll step 1/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Vertical scroll step 2/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Vertical scroll step 3/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 4 step(s) in 12.0 sec
.2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Vertical scroll step 1/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Vertical scroll step 2/10: position None of None; JAQL requests observed so far: 0
2026-12-14 06:37:02,184 [INFO] ede.discovery.scroll: Scrolling stopped: TARGETS_OBSERVED after 2 step(s) in 6.0 sec
.....2026-12-14 06:37:02,187 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,187 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,187 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,188 [INFO] ede.sisense.client: HTTP 200
2026-12-14 06:37:02,188 [INFO] ede.sisense.client: JAQL breakdown completed in 0.00 sec
.2026-12-14 06:37:02,188 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,188 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,189 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,189 [INFO] ede.sisense.client: HTTP 401
2026-12-14 06:37:02,189 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,189 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,189 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,190 [INFO] ede.sisense.client: HTTP 302
2026-12-14 06:37:02,190 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,190 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,190 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,190 [INFO] ede.sisense.client: HTTP 403
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: HTTP 400
.2026-12-14 06:37:02,191 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: HTTP 503
2026-12-14 06:37:02,191 [WARNING] ede.sisense.retry: JAQL breakdown attempt 1/3 failed (transient): TransientSisenseError: HTTP 503 from JAQL endpoint; retrying in 0.0 sec
2026-12-14 06:37:02,191 [INFO] ede.sisense.client: JAQL attempt 2/3 (timeout 60 sec)
2026-12-14 06:37:02,192 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 06:37:02,192 [INFO] ede.sisense.client: HTTP 200
2026-12-14 06:37:02,192 [INFO] ede.sisense.client: JAQL breakdown completed in 0.00 sec
..............2026-12-14 06:37:02,194 [WARNING] ede.sisense.retry: t attempt 1/3 failed (transient): TransientSisenseError: 503; retrying in 1.0 sec
2026-12-14 06:37:02,194 [WARNING] ede.sisense.retry: t attempt 2/3 failed (transient): TransientSisenseError: 503; retrying in 2.0 sec
.
======================================================================
FAIL: test_ede_details_response_never_read_and_only_reports_written (tests.test_phase2b1_artifacts.EndToEndArtifactTests.test_ede_details_response_never_read_and_only_reports_written)                                                                                                                             
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:\Users\SelmaKazanci\Downloads\project\ede_weekly_reporting_automation\tests\test_phase2b1_artifacts.py", line 109, in test_ede_details_response_never_read_and_only_reports_written                                                                                                                       
    self.assertEqual(written, ["reports/discovery/ede_widget_discovery.html",
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                               "reports/discovery/ede_widget_discovery.json"])
                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: Lists differ: ['reports\\discovery\\ede_widget_discovery.html', [43 chars]son'] != ['reports/discovery/ede_widget_discovery.html', 'r[39 chars]son']                                                                                                                                                
                                                                                                                                                          
First differing element 0:                                                                                                                                
'reports\\discovery\\ede_widget_discovery.html'                                                                                                           
'reports/discovery/ede_widget_discovery.html'                                                                                                             
                                                                                                                                                          
- ['reports\\discovery\\ede_widget_discovery.html',                                                                                                       
?          ^^         ^^                                                                                                                                  
                                                                                                                                                          
+ ['reports/discovery/ede_widget_discovery.html',                                                                                                         
?          ^         ^                                                                                                                                    
                                                                                                                                                          
-  'reports\\discovery\\ede_widget_discovery.json']                                                                                                       
?          ^^         ^^                                                                                                                                  
                                                                                                                                                          
+  'reports/discovery/ede_widget_discovery.json']                                                                                                         
?          ^         ^                                                                                                                                    
                                                                                                                                                          

----------------------------------------------------------------------
Ran 157 tests in 21.532s

FAILED (failures=1, skipped=2)
Exception ignored while calling deallocator <function BaseEventLoop.__del__ at 0x000002E3EF3B1B10>:
Traceback (most recent call last):
  File "C:\Program Files\Python314\Lib\asyncio\base_events.py", line 760, in __del__
    self.close()
  File "C:\Program Files\Python314\Lib\asyncio\proactor_events.py", line 696, in close
    self._close_self_pipe()
  File "C:\Program Files\Python314\Lib\asyncio\proactor_events.py", line 778, in _close_self_pipe
    self._ssock.close()
AttributeError: 'ProactorEventLoop' object has no attribute '_ssock'
