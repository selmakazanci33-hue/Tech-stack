 .\.venv\Scripts\Python.exe -m unittest discover -s tests -t .
............................Discovery status: DISCOVERY_BLOCKED
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (None)
JAQL requests observed: 0

Breakdown of Enrollments by EDE and Issuer: NOT_OBSERVED (widget id None)

EDE Details: NOT_OBSERVED (widget id None)
  Response: NOT READ (consumer-level widget)

Blockers:
  - NO_DASHBOARD_QUERY_TRAFFIC (critical): No JAQL requests matching /api/datasources/<datasource>/jaql were observed.
.Discovery status: DISCOVERY_COMPLETE_PENDING_REVIEW
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (Synthetic EDE Dashboard)
JAQL requests observed: 3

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

Blockers: none
.Discovery status: DISCOVERY_COMPLETE_PENDING_REVIEW
Dashboard: aaaaaaaaaaaaaaaaaaaaaaaa (Synthetic EDE Dashboard)
JAQL requests observed: 3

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

Blockers: none
...........................2026-12-14 04:46:33,994 [INFO] ede.discovery.scroll: Scroll step 1/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,994 [INFO] ede.discovery.scroll: Scroll step 2/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 3/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 4/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 5/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 6/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 7/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 8/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 9/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 10/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scrolling stopped: MAX_STEPS after 10 step(s)
.2026-12-14 04:46:33,995 [INFO] ede.discovery.scroll: Scroll step 1/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scroll step 2/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scroll step 3/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scrolling stopped: END_OF_PAGE after 4 step(s)
.2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scroll step 1/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scroll step 2/10; JAQL requests observed so far: 0
2026-12-14 04:46:33,996 [INFO] ede.discovery.scroll: Scrolling stopped: TARGETS_OBSERVED after 2 step(s)
.....2026-12-14 04:46:33,997 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:33,997 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,000 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,001 [INFO] ede.sisense.client: HTTP 200
2026-12-14 04:46:34,001 [INFO] ede.sisense.client: JAQL breakdown completed in 0.00 sec
.2026-12-14 04:46:34,003 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:34,003 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,003 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,005 [INFO] ede.sisense.client: HTTP 401
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: HTTP 302
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,006 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,007 [INFO] ede.sisense.client: HTTP 403
2026-12-14 04:46:34,007 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:34,007 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,007 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,007 [INFO] ede.sisense.client: HTTP 400
.2026-12-14 04:46:34,008 [INFO] ede.sisense.client: JAQL query: breakdown
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: JAQL attempt 1/3 (timeout 30 sec)
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: HTTP 503
2026-12-14 04:46:34,008 [WARNING] ede.sisense.retry: JAQL breakdown attempt 1/3 failed (transient): TransientSisenseError: HTTP 503 from JAQL endpoint; retrying in 0.0 sec
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: JAQL attempt 2/3 (timeout 60 sec)
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: Forwarding observed request header names: ['x-xsrf-token']
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: HTTP 200
2026-12-14 04:46:34,008 [INFO] ede.sisense.client: JAQL breakdown completed in 0.00 sec
..............2026-12-14 04:46:34,016 [WARNING] ede.sisense.retry: t attempt 1/3 failed (transient): TransientSisenseError: 503; retrying in 1.0 sec
2026-12-14 04:46:34,016 [WARNING] ede.sisense.retry: t attempt 2/3 failed (transient): TransientSisenseError: 503; retrying in 2.0 sec
.
----------------------------------------------------------------------
Ran 81 tests in 0.342s

OK
