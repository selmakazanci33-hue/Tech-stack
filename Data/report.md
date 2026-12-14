.\.venv\Scripts\Python.exe -m ede check-connection                            
2026-12-14 05:47:56,911 [INFO] ede: Run 181edb6f3128: check-connection
2026-12-14 05:47:59,247 [INFO] ede.sisense.browser: Launching installed browser channel: msedge (headless=False)
2026-12-14 05:47:59,696 [INFO] ede.sisense.auth: Saved session found; verifying
2026-12-14 05:48:03,903 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-14 05:48:03,903 [INFO] ede.sisense.auth: Saved session is expired or invalid; discarding it
2026-12-14 05:48:07,715 [INFO] ede.sisense.auth: Dashboard navigation landed on: login
2026-12-14 05:48:07,736 [INFO] ede.sisense.auth: Login form detected; credentials required
Sisense password: 
2026-12-14 05:48:19,033 [INFO] ede.sisense.auth: Credentials submitted; waiting for the dashboard (complete MFA in the browser if prompted)
2026-12-14 05:48:22,185 [INFO] ede.sisense.auth: EDE dashboard id 670e6d8923e43f0033fa7ffd is loaded
2026-12-14 05:48:22,185 [INFO] ede.sisense.auth: Authentication successful
2026-12-14 05:48:22,198 [INFO] ede.sisense.auth: Session state saved under runtime/auth (never commit or copy this file)
Connection check
  Session reused from saved state: False
  Dashboard id loaded: 670e6d8923e43f0033fa7ffd
  Dashboard JAQL requests observed: 1
  JAQL endpoints observed: ['/api/datasources/MAIN/jaql']
  Successful dashboard JAQL observed: True
  Request metadata header names: ['internal', 'origin', 'referer', 'x-sisense-origin', 'x-tenant-id', 'x-xsrf-token']
  CSRF header matches session cookie: True
  Result: PASS
PS C:\Users\Se
