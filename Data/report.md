Georgia Access — EDE widget discovery
DISCOVERY_PARTIAL

Generated (UTC): 2026-12-14T13:49:40+00:00 · Dashboard: {'id': '670e6d8923e43f0033fa7ffd', 'title': 'EDE Detail', 'url_path': '/app/main/dashboards/670e6d8923e43f0033fa7ffd'}

Source of truth: Sisense dashboard network traffic observed in the authenticated browser session

Blockers
BREAKDOWN_TRANSPORT_PIVOT2_WEBSOCKET: The Breakdown widget's own query was observed on the Sisense pivot2 WebSocket, not the REST JAQL endpoint, so the REST extraction path does not apply as built. Review the captured definition and response structure, then approve an extraction method.
{
  "query_id": "id-2fff285bfc",
  "attribution": "CONFIRMED_BY_WIDGET_ID",
  "response_state": "RESPONSE_ATTRIBUTED_COMPLETE",
  "response_message_order": [
    "headers",
    "metadata",
    "data",
    "dataFinish",
    "totalRows",
    "finish"
  ],
  "response_finished": true
}
Traffic and network diagnostics (sanitized)
{
  "jaql_requests_observed": 2,
  "unattributed_jaql_requests": 1,
  "requests_for_other_dashboards": 0,
  "endpoints": [
    {
      "path": "/api/datasources/MAIN/jaql",
      "datasource": "MAIN",
      "requests": 2
    }
  ],
  "unrecognized_query_endpoints": [],
  "websocket_paths": [
    "/gateway/"
  ],
  "dashboard_definition_widgets": 5,
  "dashboard_definition_responses": 1,
  "jaql_attribution": {
    "attributed": 1,
    "payload_has_no_widget_field": 1
  },
  "unattributed_payload_top_level_keys": [
    "by",
    "count",
    "dashboard",
    "datasource",
    "isFilter",
    "isMaskedResponse",
    "metadata",
    "offset",
    "queryGuid"
  ],
  "network": {
    "listener_registered_before_navigation": true,
    "jaql_requests_started": 2,
    "jaql_requests_finished_retained": 2,
    "jaql_requests_not_retained": 0,
    "jaql_in_flight_at_stop": 0,
    "first_jaql_ms_after_listener": 5719,
    "last_jaql_ms_after_listener": 6026,
    "same_host_request_patterns": [
      {
        "method": "POST",
        "pattern": "/api/activities",
        "requests": 7,
        "finished": 7,
        "failed": 0,
        "statuses": {
          "200": 7
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "GET",
        "pattern": "/api/v2/datamodels/MAIN/bytitle",
        "requests": 4,
        "finished": 4,
        "failed": 0,
        "statuses": {
          "200": 4
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/exportModifications/config",
        "requests": 2,
        "finished": 2,
        "failed": 0,
        "statuses": {
          "200": 2
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "POST",
        "pattern": "/api/datasources/{datasource}/jaql",
        "requests": 2,
        "finished": 2,
        "failed": 0,
        "statuses": {
          "200": 2
        },
        "jaql_allowlisted": true,
        "excluded_by_allowlist": false
      },
      {
        "method": "POST",
        "pattern": "/api/v1/exportModifiedCsv",
        "requests": 2,
        "finished": 2,
        "failed": 0,
        "statuses": {
          "200": 2
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "GET",
        "pattern": "/api/dashboards/{id}",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/extplugins/config",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/globals",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/events",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/events/count",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/navver",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/settings/public_settings",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/settings/system",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/translations/",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/translations/en-US",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v1/usageanalytics/getDashboardTitles",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/api/v2/settings/ai",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/resources/eucalyptus/grammar/functions.json",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/resources/eucalyptus/grammar/groups.json",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/resources/eucalyptus/grammar/quick-functions.mock.json",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "GET",
        "pattern": "/styles/dashboard-style.css",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      },
      {
        "method": "POST",
        "pattern": "/api/v1/dashboards/searches",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "POST",
        "pattern": "/api/v1/elasticubes/getElasticubes",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "POST",
        "pattern": "/api/v1/logs/timer",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "POST",
        "pattern": "/api/v1/usageanalytics/log-action",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": true
      },
      {
        "method": "PUT",
        "pattern": "/tracknavigation",
        "requests": 1,
        "finished": 1,
        "failed": 0,
        "statuses": {
          "200": 1
        },
        "jaql_allowlisted": false,
        "excluded_by_allowlist": false
      }
    ],
    "patterns_truncated": false,
    "off_host_requests": 98,
    "unrecognized_query_endpoints": [],
    "websockets": [
      {
        "path": "/gateway/",
        "same_host": 1,
        "connections": 1,
        "frames_sent": 40,
        "frames_received": 55,
        "bytes_received": 7753,
        "sent_frames_mentioning_targets": 0,
        "categories": {
          "received:engineio_open": 1,
          "received:engineio_pong": 26,
          "received:event:listen": 3,
          "received:event:other": 1,
          "received:event:register": 3,
          "received:pivot_data": 2,
          "received:pivot_dataFinish": 2,
          "received:pivot_finish": 2,
          "received:pivot_grand": 1,
          "received:pivot_headers": 2,
          "received:pivot_metadata": 2,
          "received:pivot_totalRows": 2,
          "received:security_handshake": 3,
          "received:socketio_connect": 5,
          "sent:engineio_ping": 26,
          "sent:event:_registerEvent": 3,
          "sent:event:register": 3,
          "sent:pivot_query": 2,
          "sent:security_handshake": 3,
          "sent:socketio_connect": 3
        },
        "namespaces": {
          "/pivot2": 23,
          "/plugins": 9,
          "/pulse": 8
        },
        "namespace_categories": {
          "/": {
            "received:socketio_connect": 2
          },
          "/pivot2": {
            "received:event:listen": 1,
            "received:event:register": 1,
            "received:pivot_data": 2,
            "received:pivot_dataFinish": 2,
            "received:pivot_finish": 2,
            "received:pivot_grand": 1,
            "received:pivot_headers": 2,
            "received:pivot_metadata": 2,
            "received:pivot_totalRows": 2,
            "received:security_handshake": 1,
            "received:socketio_connect": 1,
            "sent:event:_registerEvent": 1,
            "sent:event:register": 1,
            "sent:pivot_query": 2,
            "sent:security_handshake": 1,
            "sent:socketio_connect": 1
          },
          "/plugins": {
            "received:event:listen": 1,
            "received:event:other": 1,
            "received:event:register": 1,
            "received:security_handshake": 1,
            "received:socketio_connect": 1,
            "sent:event:_registerEvent": 1,
            "sent:event:register": 1,
            "sent:security_handshake": 1,
            "sent:socketio_connect": 1
          },
          "/pulse": {
            "received:event:listen": 1,
            "received:event:register": 1,
            "received:security_handshake": 1,
            "received:socketio_connect": 1,
            "sent:event:_registerEvent": 1,
            "sent:event:register": 1,
            "sent:security_handshake": 1,
            "sent:socketio_connect": 1
          }
        }
      }
    ],
    "websocket_frame_timeline": [
      {
        "direction": "received",
        "kind": "text",
        "size": 85,
        "engine": "open",
        "category": "engineio_open",
        "t_ms": 2819,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 11,
        "engine": "message",
        "socket": "connect",
        "namespace": "/plugins",
        "category": "socketio_connect",
        "t_ms": 2819,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 9,
        "engine": "message",
        "socket": "connect",
        "namespace": "/pulse",
        "category": "socketio_connect",
        "t_ms": 2819,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 2,
        "engine": "message",
        "socket": "connect",
        "category": "socketio_connect",
        "t_ms": 2819,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 2,
        "engine": "message",
        "socket": "connect",
        "category": "socketio_connect",
        "t_ms": 2827,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 11,
        "engine": "message",
        "socket": "connect",
        "namespace": "/plugins",
        "category": "socketio_connect",
        "t_ms": 2869,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 9,
        "engine": "message",
        "socket": "connect",
        "namespace": "/pulse",
        "category": "socketio_connect",
        "t_ms": 2869,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 19,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "security_handshake",
        "t_ms": 2917,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 432,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "security_handshake",
        "t_ms": 2917,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 17,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "security_handshake",
        "t_ms": 2917,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 430,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "security_handshake",
        "t_ms": 2917,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 21,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "event:listen",
        "t_ms": 2971,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 26,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "event:register",
        "t_ms": 2972,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 19,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "event:listen",
        "t_ms": 2972,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 24,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "event:register",
        "t_ms": 2972,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 23,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "event:register",
        "t_ms": 3035,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 70,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "event:_registerEvent",
        "t_ms": 3035,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 21,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "event:register",
        "t_ms": 3036,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 66,
        "engine": "message",
        "socket": "event",
        "namespace": "/pulse",
        "category": "event:_registerEvent",
        "t_ms": 3036,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 65,
        "engine": "message",
        "socket": "event",
        "namespace": "/plugins",
        "category": "event:other",
        "t_ms": 3134,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 10,
        "engine": "message",
        "socket": "connect",
        "namespace": "/pivot2",
        "category": "socketio_connect",
        "t_ms": 6001,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 10,
        "engine": "message",
        "socket": "connect",
        "namespace": "/pivot2",
        "category": "socketio_connect",
        "t_ms": 6128,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 18,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "security_handshake",
        "t_ms": 6141,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 431,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "security_handshake",
        "t_ms": 6142,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 20,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "event:listen",
        "t_ms": 6197,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 25,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "event:register",
        "t_ms": 6197,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 22,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "event:register",
        "t_ms": 6258,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 68,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "event:_registerEvent",
        "t_ms": 6258,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 12898,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_query",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "t_ms": 6318,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 8602,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_query",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "t_ms": 6318,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1141,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_headers",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7611,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 120,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_metadata",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7645,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 3090,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_data",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7647,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 113,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_dataFinish",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7649,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 111,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_totalRows",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7649,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 70,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_finish",
        "guid": "id-2fff285bfc",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 7650,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 69,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_headers",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9002,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 180,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_grand",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9003,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 120,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_metadata",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9003,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 2055,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_data",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9003,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 113,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_dataFinish",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9003,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 111,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_totalRows",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9004,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 70,
        "engine": "message",
        "socket": "event",
        "namespace": "/pivot2",
        "category": "pivot_finish",
        "guid": "id-2738331b37",
        "correlation_format": "opaque",
        "envelope": "event_name",
        "t_ms": 9004,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 27828,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 27880,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 52911,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 52969,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 77976,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 78030,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 103045,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 103096,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 128100,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 128161,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 153162,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 153223,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 178239,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 178291,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 203304,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 203366,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 228380,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 228433,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 253442,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 253503,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 278517,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 278576,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 303591,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 303642,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 328654,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 328713,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 353717,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 353777,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 378781,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 378837,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 403842,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 403900,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 428916,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 428972,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 453981,
        "path": "/gateway/"
      },
      {
        "direction": "received",
        "kind": "text",
        "size": 1,
        "engine": "pong",
        "category": "engineio_pong",
        "t_ms": 454043,
        "path": "/gateway/"
      },
      {
        "direction": "sent",
        "kind": "text",
        "size": 1,
        "engine": "ping",
        "category": "engineio_ping",
        "t_ms": 479045,
        "path": "/gateway/"
      }
    ],
    "websocket_frames_recorded": 95,
    "websocket_frames_not_recorded": 0,
    "pivot2_queries_observed": 2,
    "pivot2_response_chains": {
      "id-2fff285bfc": {
        "message_types": {
          "headers": 1,
          "metadata": 1,
          "data": 1,
          "dataFinish": 1,
          "totalRows": 1,
          "finish": 1
        },
        "order": [
          "headers",
          "metadata",
          "data",
          "dataFinish",
          "totalRows",
          "finish"
        ],
        "frames": 6,
        "bytes": 4645,
        "first_ms": 7611,
        "last_ms": 7650,
        "envelopes": {
          "event_name": 6
        },
        "correlation_formats": [
          "opaque"
        ],
        "binary_attachment_frames": 0
      },
      "id-2738331b37": {
        "message_types": {
          "headers": 1,
          "grand": 1,
          "metadata": 1,
          "data": 1,
          "dataFinish": 1,
          "totalRows": 1,
          "finish": 1
        },
        "order": [
          "headers",
          "grand",
          "metadata",
          "data",
          "dataFinish",
          "totalRows",
          "finish"
        ],
        "frames": 7,
        "bytes": 2718,
        "first_ms": 9002,
        "last_ms": 9004,
        "envelopes": {
          "event_name": 7
        },
        "correlation_formats": [
          "opaque"
        ],
        "binary_attachment_frames": 0
      }
    },
    "events_ignored_after_stop": 0,
    "websocket_frames_after_stop": 0
  }
}
Pivot2 WebSocket transport (sanitized)
{
  "transport": {
    "protocol": "Socket.IO over WebSocket",
    "websocket_paths": [
      "/gateway/"
    ],
    "namespaces": [
      "/pivot2",
      "/plugins",
      "/pulse"
    ]
  },
  "queries_observed": 2,
  "breakdown_query": {
    "query_id": "id-2fff285bfc",
    "t_ms": 6318,
    "namespace": "/pivot2",
    "attribution": "CONFIRMED_BY_WIDGET_ID",
    "attribution_reasons": [
      "query widget reference equals the verified widget id"
    ],
    "response_attribution": {
      "state": "RESPONSE_ATTRIBUTED_COMPLETE",
      "query_observed": true,
      "response_envelope_observed": true,
      "response_attributed": true,
      "headers_observed": true,
      "data_structure_observed": true,
      "grand_total_structure_observed": false,
      "completion_observed": true,
      "unknown_message_types": 0,
      "response_before_query": false
    },
    "selected_because": "latest confirmed query with a complete attributed response",
    "definition": {
      "dashboard": {
        "id": "670e6d8923e43f0033fa7ffd",
        "title": "EDE Detail"
      },
      "widget": {
        "id": "67212f5223e43f0033fbd3a2",
        "title": "Breakdown of Enrollments by EDE and Issuer"
      },
      "datasource": {
        "id": "localhost_aMAIN",
        "title": "MAIN",
        "fullname": "localhost/MAIN",
        "live": false
      },
      "top_level_keys": [
        "by",
        "count",
        "dashboard",
        "datasource",
        "format",
        "grandTotals",
        "isMaskedResult",
        "m2mThresholdFlag",
        "metadata",
        "offset",
        "widget",
        "widgetType",
        "xTenantId"
      ],
      "query_options": {
        "format": "pivot",
        "by": "widget",
        "count": -1,
        "offset": 0,
        "isMaskedResult": true,
        "m2mThresholdFlag": 0,
        "grandTotals": {
          "title": "Grand Total"
        }
      },
      "dimensions": [
        {
          "index": 0,
          "role": "dimension",
          "panel": "rows",
          "jaql": {
            "table": "enrollment_partners",
            "column": "business_name",
            "dim": "[enrollment_partners.business_name]",
            "datatype": "text",
            "title": "EDE Business Name"
          }
        },
        {
          "index": 1,
          "role": "dimension",
          "panel": "columns",
          "jaql": {
            "table": "enrollment",
            "column": "insurer_name",
            "dim": "[enrollment.insurer_name]",
            "datatype": "text",
            "title": "Issuer Name"
          }
        }
      ],
      "measures": [
        {
          "index": 2,
          "role": "measure",
          "panel": "measures",
          "jaql": {
            "table": "enrollment",
            "column": "id",
            "dim": "[enrollment.id]",
            "datatype": "numeric",
            "title": "Enrollment Count",
            "agg": "count",
            "identifier_field": true
          }
        }
      ],
      "filters": [
        {
          "index": 3,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollment",
            "column": "benefit_effective_date",
            "dim": "[enrollment.benefit_effective_date (Calendar)]",
            "datatype": "datetime",
            "level": "years",
            "title": "Benefit Effective Date",
            "isDashboardFilter": true,
            "filter": {
              "level": "years",
              "explicit": true,
              "multiSelection": true,
              "members": [
                "2027-01-01T00:00:00"
              ]
            }
          }
        },
        {
          "index": 4,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollment_partners",
            "column": "business_name",
            "dim": "[enrollment_partners.business_name]",
            "datatype": "text",
            "title": "EDE Business Name",
            "isDashboardFilter": true,
            "filter": {
              "explicit": false,
              "multiSelection": true,
              "all": true
            }
          }
        },
        {
          "index": 5,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollment",
            "column": "insurance_type_description",
            "dim": "[enrollment.insurance_type_description]",
            "datatype": "text",
            "title": "Insurance Type",
            "isDashboardFilter": true,
            "filter": {
              "explicit": true,
              "multiSelection": true,
              "members": [
                "Dental",
                "Health"
              ]
            }
          }
        },
        {
          "index": 6,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "cmr_household",
            "column": "id",
            "dim": "[cmr_household.id]",
            "datatype": "numeric",
            "title": "CMR Household ID",
            "isDashboardFilter": true,
            "filter": {
              "explicit": false,
              "multiSelection": true,
              "all": true
            },
            "identifier_field": true
          }
        },
        {
          "index": 7,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "ssap_applications",
            "column": "application_status",
            "dim": "[ssap_applications.application_status]",
            "datatype": "text",
            "title": "Application Status",
            "isDashboardFilter": true,
            "filter": {
              "explicit": true,
              "multiSelection": true,
              "members": {
                "redacted": true,
                "member_count": 1
              }
            },
            "identifier_field": true
          }
        },
        {
          "index": 8,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "ssap_applications",
            "column": "id",
            "dim": "[ssap_applications.id]",
            "datatype": "numeric",
            "title": "Application ID",
            "isDashboardFilter": true,
            "filter": {
              "explicit": false,
              "multiSelection": true,
              "all": true
            },
            "identifier_field": true
          }
        },
        {
          "index": 9,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollment",
            "column": "id",
            "dim": "[enrollment.id]",
            "datatype": "numeric",
            "title": "Enrollment ID",
            "isDashboardFilter": true,
            "filter": {
              "explicit": false,
              "multiSelection": true,
              "all": true
            },
            "identifier_field": true
          }
        },
        {
          "index": 10,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollment",
            "column": "enrollment_status_description",
            "dim": "[enrollment.enrollment_status_description]",
            "datatype": "text",
            "title": "Enrollment Status",
            "isDashboardFilter": true,
            "filter": {
              "explicit": true,
              "multiSelection": true,
              "members": [
                "Enrolled",
                "Pending"
              ]
            }
          }
        },
        {
          "index": 11,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollee",
            "column": "exchg_indiv_identifier",
            "dim": "[enrollee.exchg_indiv_identifier]",
            "datatype": "text",
            "title": "Exchange Individual ID",
            "isDashboardFilter": true,
            "filter": {
              "explicit": false,
              "multiSelection": true,
              "all": true
            },
            "identifier_field": true
          }
        },
        {
          "index": 12,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "enrollee",
            "column": "enrollee_status_description",
            "dim": "[enrollee.enrollee_status_description]",
            "datatype": "text",
            "title": "Enrollee Status",
            "isDashboardFilter": true,
            "filter": {
              "explicit": true,
              "multiSelection": true,
              "members": [
                "Enrolled",
                "Pending"
              ]
            }
          }
        },
        {
          "index": 13,
          "role": "filter",
          "panel": "scope",
          "disabled": false,
          "jaql": {
            "table": "partner_permissions",
            "column": "status",
            "dim": "[partner_permissions.status]",
            "datatype": "text",
            "title": "Parner Permission Status",
            "isDashboardFilter": true,
            "filter": {
              "explicit": true,
              "multiSelection": true,
              "members": [
                "ACTIVE",
                "INACTIVE"
              ],
              "filter": {
                "turnedOff": true,
                "exclude": {
                  "members": [
                    "INACTIVE"
                  ]
                }
              }
            }
          }
        }
      ],
      "item_count": 14
    },
    "identifier_usage": [
      {
        "dim": "[enrollment.id]",
        "usage": "AGGREGATE_MEASURE",
        "agg": "count",
        "formula": null,
        "consumer_level_output": false
      },
      {
        "dim": "[cmr_household.id]",
        "usage": "FILTER",
        "agg": null,
        "formula": null,
        "consumer_level_output": false
      },
      {
        "dim": "[ssap_applications.application_status]",
        "usage": "FILTER",
        "agg": null,
        "formula": null,
        "consumer_level_output": false
      },
      {
        "dim": "[ssap_applications.id]",
        "usage": "FILTER",
        "agg": null,
        "formula": null,
        "consumer_level_output": false
      },
      {
        "dim": "[enrollment.id]",
        "usage": "FILTER",
        "agg": null,
        "formula": null,
        "consumer_level_output": false
      },
      {
        "dim": "[enrollee.exchg_indiv_identifier]",
        "usage": "FILTER",
        "agg": null,
        "formula": null,
        "consumer_level_output": false
      }
    ],
    "response": {
      "received": true,
      "message_order": [
        "headers",
        "metadata",
        "data",
        "dataFinish",
        "totalRows",
        "finish"
      ],
      "message_types": {
        "headers": 1,
        "metadata": 1,
        "data": 1,
        "dataFinish": 1,
        "totalRows": 1,
        "finish": 1
      },
      "frames": 6,
      "bytes": 4645,
      "duration_ms": 39,
      "finished": true,
      "error_received": false,
      "envelopes": {
        "event_name": 6
      },
      "correlation_formats": [
        "opaque"
      ],
      "binary_attachment_frames": 0,
      "structure": {
        "headers": {
          "type": "object",
          "key_count": 3,
          "unlisted_keys": 0,
          "keys": {
            "children": {
              "type": "array",
              "length": 16,
              "first_item": {
                "type": "object",
                "key_count": 2,
                "unlisted_keys": 0,
                "keys": {
                  "value": "string",
                  "index": "number"
                }
              }
            },
            "totalColumnsCount": "number",
            "columnsCount": "number"
          }
        },
        "metadata": {
          "type": "object",
          "key_count": 2,
          "unlisted_keys": 0,
          "keys": {
            "value": "string",
            "isSingleBranchTree": "boolean"
          }
        },
        "data": {
          "type": "object",
          "key_count": 2,
          "unlisted_keys": 0,
          "keys": {
            "value": "string",
            "data": {
              "type": "array",
              "length": 19,
              "first_item": {
                "type": "object",
                "key_count": 3,
                "unlisted_keys": 0,
                "keys": {
                  "value": "string",
                  "size": "number",
                  "data": {
                    "type": "array",
                    "length": 16,
                    "first_item": "string"
                  }
                }
              }
            }
          }
        },
        "dataFinish": {
          "type": "object",
          "key_count": 2,
          "unlisted_keys": 0,
          "keys": {
            "value": "string",
            "rowsCount": "number"
          }
        },
        "totalRows": {
          "type": "object",
          "key_count": 2,
          "unlisted_keys": 0,
          "keys": {
            "value": "string",
            "rowsCount": "number"
          }
        },
        "finish": "string"
      },
      "schema_profile": {
        "headers": {
          "messages": 1,
          "undecodable": 0,
          "expected_row_length": 16,
          "indexes_contiguous": true,
          "root": "object",
          "root_has_children": true,
          "root_marker": false,
          "root_grand_total_index": false,
          "column_counts_present": true,
          "max_depth": 1,
          "leaf_nodes": 16,
          "leaves_with_integer_index": 16,
          "distinct_leaf_indexes": 16,
          "leaves_with_text_label": 16,
          "non_object_nodes": 0,
          "unrecognized_node_keys": 0,
          "partial_nodes": 0
        },
        "metadata": {
          "messages": 1,
          "undecodable": 0
        },
        "data": {
          "messages": 1,
          "undecodable": 0,
          "wrapped": 1,
          "arrays": 1,
          "unusable_messages": 0,
          "row_nodes": 19,
          "end_markers": 0,
          "non_object_nodes": 0,
          "rows_with_text_label": 19,
          "rows_with_children": 0,
          "rows_with_data_array": 19,
          "partial_nodes": 0,
          "unrecognized_node_keys": 0,
          "min_data_length": 16,
          "max_data_length": 16,
          "cell_kinds": {
            "integer": 0,
            "integral_float": 0,
            "fractional": 0,
            "negative": 0,
            "null": 63,
            "string": 241,
            "boolean": 0,
            "object": 0
          },
          "cell_formats": {
            "null": 63,
            "integer": 0,
            "integral_float": 0,
            "string_ascii_unsigned_integer": 241,
            "integer_out_of_range": 0,
            "fractional": 0,
            "negative": 0,
            "non_finite_number": 0,
            "boolean": 0,
            "object": 0,
            "string_integer_out_of_range": 0,
            "string_leading_zero_integer": 0,
            "string_formatted_integer": 0,
            "string_integral_decimal": 0,
            "string_fractional_numeric": 0,
            "string_negative_numeric": 0,
            "string_signed_positive": 0,
            "string_scientific_notation": 0,
            "string_non_finite": 0,
            "string_empty": 0,
            "string_whitespace_only": 0,
            "string_surrounding_whitespace": 0,
            "string_non_ascii_digits": 0,
            "string_non_numeric": 0,
            "string_unsupported_numeric_format": 0
          }
        },
        "dataFinish": {
          "messages": 1,
          "undecodable": 0,
          "rows_count_present": true,
          "rows_count": 19,
          "limit_reached": null,
          "query_rows_count_present": false
        },
        "totalRows": {
          "messages": 1,
          "undecodable": 0,
          "rows_count_present": true,
          "rows_count": 19,
          "limit_reached": null,
          "query_rows_count_present": false
        },
        "finish": {
          "messages": 1,
          "undecodable": 0
        }
      },
      "schema_profile_messages_skipped": 0,
      "schema_conformance": {
        "status": "SCHEMA_MATCHES_SUPPORTED_LAYOUT",
        "issues": [],
        "observations": [
          "LIMIT_REACHED_NOT_REPORTED"
        ],
        "rejected_cell_formats": {},
        "truncation_check": "ROW_COUNTS_COMPARED",
        "row_totals_source_reported": false,
        "column_totals_source_reported": false,
        "contract": "@sisense/sdk-pivot-query-client 2.37.0 (DataService, AbstractDataLoadService, tree-structure)"
      },
      "values_recorded": false
    },
    "extraction_readiness": {
      "extraction": "DISABLED_PENDING_APPROVAL",
      "eligible_for_approval": true,
      "definition_fingerprint": "sha256:fe4b3e399bdbb5f72df1024bdfdc267c6a08cecb7435af1bac3d371bf4383e3e",
      "plan_year_filters": [
        {
          "dim": "[enrollment.benefit_effective_date (Calendar)]",
          "years": [
            "2027"
          ],
          "member_count": 1,
          "turned_off": false,
          "exclusion": false
        }
      ],
      "filters_preserved": 11,
      "filters_turned_off": 1
    },
    "repeat_queries_with_same_attribution": 1,
    "additional_attributed_queries": [
      {
        "query_id": "id-2738331b37",
        "t_ms": 6318,
        "attribution": "PROBABLE_BY_FIELD_OVERLAP",
        "response_state": "RESPONSE_AMBIGUOUS_QUERY_NOT_CONFIRMED",
        "definition_identical_to_selected": false
      }
    ]
  },
  "other_queries": [],
  "note": "Queries are the dashboard's own pivot2 messages, observed passively. Response values are not recorded; only message types, sizes, type structure and value-free schema counts are reported.",
  "response_envelopes": {
    "chains_observed": 2,
    "chains_without_matching_query": 0,
    "unknown_type_messages": 0
  },
  "status": "PIVOT2_WEBSOCKET_QUERY_CONFIRMED"
}
Business filter review
Status: BREAKDOWN_FILTERS_CAPTURED_FROM_PIVOT2_QUERY

PLAN_YEAR_UNVERIFIED [breakdown_pivot2_query] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
PERMISSION_STATUS_INCLUDES_NON_ACTIVE [breakdown_pivot2_query] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
PERMISSION_FILTER_NESTED_EXCLUSION [breakdown_pivot2_query] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
PERMISSION_FILTER_TURNED_OFF [breakdown_pivot2_query] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
PLAN_YEAR_UNVERIFIED [ede_details_observed_jaql] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
PERMISSION_STATUS_INCLUDES_NON_ACTIVE [ede_details_observed_jaql] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
PERMISSION_FILTER_NESTED_EXCLUSION [ede_details_observed_jaql] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
PERMISSION_FILTER_TURNED_OFF [ede_details_observed_jaql] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
PLAN_YEAR_UNVERIFIED [dashboard_definition] [enrollment.benefit_effective_date (Calendar)]: Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared.
PERMISSION_STATUS_INCLUDES_NON_ACTIVE [dashboard_definition] [partner_permissions.status]: Members include ['INACTIVE'] in addition to/instead of ACTIVE.
PERMISSION_FILTER_NESTED_EXCLUSION [dashboard_definition] [partner_permissions.status]: The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense.
PERMISSION_FILTER_TURNED_OFF [dashboard_definition] [partner_permissions.status]: The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied.
{
  "status": "BREAKDOWN_FILTERS_CAPTURED_FROM_PIVOT2_QUERY",
  "rules": {
    "expected_plan_year": null,
    "expected_permission_status": "ACTIVE"
  },
  "breakdown_observed_jaql_filters": [
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "title": "Benefit Effective Date",
      "level": "years",
      "datatype": "datetime",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "2027-01-01T00:00:00"
      ],
      "exclude_members": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollment_partners.business_name]",
      "title": "EDE Business Name",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": null,
      "exclude_members": null,
      "condition_keys": [
        "all"
      ]
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollment.insurance_type_description]",
      "title": "Insurance Type",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Dental",
        "Health"
      ],
      "exclude_members": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[cmr_household.id]",
      "title": "CMR Household ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[ssap_applications.application_status]",
      "title": "Application Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": 1
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[ssap_applications.id]",
      "title": "Application ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollment.id]",
      "title": "Enrollment ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollment.enrollment_status_description]",
      "title": "Enrollment Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollee.exchg_indiv_identifier]",
      "title": "Exchange Individual ID",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[enrollee.enrollee_status_description]",
      "title": "Enrollee Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "breakdown_pivot2_query",
      "origin": "scope",
      "dim": "[partner_permissions.status]",
      "title": "Parner Permission Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": true,
      "identifier_field": false,
      "members": [
        "ACTIVE",
        "INACTIVE"
      ],
      "exclude_members": [
        "INACTIVE"
      ]
    }
  ],
  "breakdown_definition_filters": [],
  "dashboard_filters": [
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "title": "Benefit Effective Date",
      "level": "years",
      "datatype": "datetime",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "2027-01-01T00:00:00"
      ],
      "exclude_members": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollment_partners.business_name]",
      "title": "EDE Business Name",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": null,
      "exclude_members": null,
      "condition_keys": [
        "all"
      ]
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollment.insurance_type_description]",
      "title": "Insurance Type",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Dental",
        "Health"
      ],
      "exclude_members": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[cmr_household.id]",
      "title": "CMR Household ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[ssap_applications.application_status]",
      "title": "Application Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": 1
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[ssap_applications.id]",
      "title": "Application ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollment.id]",
      "title": "Enrollment ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollment.enrollment_status_description]",
      "title": "Enrollment Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollee.exchg_indiv_identifier]",
      "title": "Exchange Individual ID",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[enrollee.enrollee_status_description]",
      "title": "Enrollee Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "dashboard_definition",
      "origin": "dashboard_filter",
      "dim": "[partner_permissions.status]",
      "title": "Parner Permission Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": true,
      "identifier_field": false,
      "members": [
        "ACTIVE",
        "INACTIVE"
      ],
      "exclude_members": [
        "INACTIVE"
      ]
    }
  ],
  "ede_details_observed_jaql_filters": [
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "title": "Benefit Effective Date",
      "level": "years",
      "datatype": "datetime",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "2027-01-01T00:00:00"
      ],
      "exclude_members": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollment_partners.business_name]",
      "title": "EDE Business Name",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": null,
      "exclude_members": null,
      "condition_keys": [
        "all"
      ]
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollment.insurance_type_description]",
      "title": "Insurance Type",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Dental",
        "Health"
      ],
      "exclude_members": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[cmr_household.id]",
      "title": "CMR Household ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[ssap_applications.application_status]",
      "title": "Application Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": 1
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[ssap_applications.id]",
      "title": "Application ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollment.id]",
      "title": "Enrollment ID",
      "level": null,
      "datatype": "numeric",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollment.enrollment_status_description]",
      "title": "Enrollment Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollee.exchg_indiv_identifier]",
      "title": "Exchange Individual ID",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": true,
      "member_count": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[enrollee.enrollee_status_description]",
      "title": "Enrollee Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": false,
      "identifier_field": false,
      "members": [
        "Enrolled",
        "Pending"
      ],
      "exclude_members": null
    },
    {
      "source": "ede_details_observed_jaql",
      "origin": "scope",
      "dim": "[partner_permissions.status]",
      "title": "Parner Permission Status",
      "level": null,
      "datatype": "text",
      "disabled": false,
      "turned_off": true,
      "identifier_field": false,
      "members": [
        "ACTIVE",
        "INACTIVE"
      ],
      "exclude_members": [
        "INACTIVE"
      ]
    }
  ],
  "flags": [
    {
      "code": "PLAN_YEAR_UNVERIFIED",
      "source": "breakdown_pivot2_query",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "detail": "Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared."
    },
    {
      "code": "PERMISSION_STATUS_INCLUDES_NON_ACTIVE",
      "source": "breakdown_pivot2_query",
      "dim": "[partner_permissions.status]",
      "detail": "Members include ['INACTIVE'] in addition to/instead of ACTIVE."
    },
    {
      "code": "PERMISSION_FILTER_NESTED_EXCLUSION",
      "source": "breakdown_pivot2_query",
      "dim": "[partner_permissions.status]",
      "detail": "The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense."
    },
    {
      "code": "PERMISSION_FILTER_TURNED_OFF",
      "source": "breakdown_pivot2_query",
      "dim": "[partner_permissions.status]",
      "detail": "The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied."
    },
    {
      "code": "PLAN_YEAR_UNVERIFIED",
      "source": "ede_details_observed_jaql",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "detail": "Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared."
    },
    {
      "code": "PERMISSION_STATUS_INCLUDES_NON_ACTIVE",
      "source": "ede_details_observed_jaql",
      "dim": "[partner_permissions.status]",
      "detail": "Members include ['INACTIVE'] in addition to/instead of ACTIVE."
    },
    {
      "code": "PERMISSION_FILTER_NESTED_EXCLUSION",
      "source": "ede_details_observed_jaql",
      "dim": "[partner_permissions.status]",
      "detail": "The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense."
    },
    {
      "code": "PERMISSION_FILTER_TURNED_OFF",
      "source": "ede_details_observed_jaql",
      "dim": "[partner_permissions.status]",
      "detail": "The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied."
    },
    {
      "code": "PLAN_YEAR_UNVERIFIED",
      "source": "dashboard_definition",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "detail": "Year filter members ['2027']; EDE_EXPECTED_PLAN_YEAR is not set, so it was not compared."
    },
    {
      "code": "PERMISSION_STATUS_INCLUDES_NON_ACTIVE",
      "source": "dashboard_definition",
      "dim": "[partner_permissions.status]",
      "detail": "Members include ['INACTIVE'] in addition to/instead of ACTIVE."
    },
    {
      "code": "PERMISSION_FILTER_NESTED_EXCLUSION",
      "source": "dashboard_definition",
      "dim": "[partner_permissions.status]",
      "detail": "The filter also excludes ['INACTIVE']; the effective permission scope must be confirmed in Sisense."
    },
    {
      "code": "PERMISSION_FILTER_TURNED_OFF",
      "source": "dashboard_definition",
      "dim": "[partner_permissions.status]",
      "detail": "The filter carries turnedOff=true (nested); confirm in Sisense whether it is applied."
    }
  ],
  "observed_plan_years": {
    "breakdown_pivot2_query": [
      "2027"
    ],
    "dashboard_definition": [
      "2027"
    ],
    "ede_details_observed_jaql": [
      "2027"
    ]
  },
  "breakdown_vs_ede_details": [],
  "note": "EDE Details filters are reported for comparison only and are not assumed to apply to the Breakdown widget. No dashboard filter was changed.",
  "breakdown_dashboard_filter_inheritance": [
    {
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "title": "Benefit Effective Date",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollment_partners.business_name]",
      "title": "EDE Business Name",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollment.insurance_type_description]",
      "title": "Insurance Type",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[cmr_household.id]",
      "title": "CMR Household ID",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[ssap_applications.application_status]",
      "title": "Application Status",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[ssap_applications.id]",
      "title": "Application ID",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollment.id]",
      "title": "Enrollment ID",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollment.enrollment_status_description]",
      "title": "Enrollment Status",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollee.exchg_indiv_identifier]",
      "title": "Exchange Individual ID",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[enrollee.enrollee_status_description]",
      "title": "Enrollee Status",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    },
    {
      "dim": "[partner_permissions.status]",
      "title": "Parner Permission Status",
      "cascading_levels": 0,
      "status": "EXPECTED_INHERITED"
    }
  ]
}
Dashboard filters (definition)
[
  {
    "disabled": false,
    "jaql": {
      "table": "enrollment",
      "column": "benefit_effective_date",
      "dim": "[enrollment.benefit_effective_date (Calendar)]",
      "datatype": "datetime",
      "level": "years",
      "title": "Benefit Effective Date",
      "isDashboardFilter": true,
      "filter": {
        "level": "years",
        "explicit": true,
        "multiSelection": true,
        "members": [
          "2027-01-01T00:00:00"
        ]
      }
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollment_partners",
      "column": "business_name",
      "dim": "[enrollment_partners.business_name]",
      "datatype": "text",
      "title": "EDE Business Name",
      "isDashboardFilter": true,
      "filter": {
        "explicit": false,
        "multiSelection": true,
        "all": true
      }
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollment",
      "column": "insurance_type_description",
      "dim": "[enrollment.insurance_type_description]",
      "datatype": "text",
      "title": "Insurance Type",
      "isDashboardFilter": true,
      "filter": {
        "explicit": true,
        "multiSelection": true,
        "members": [
          "Dental",
          "Health"
        ]
      }
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "cmr_household",
      "column": "id",
      "dim": "[cmr_household.id]",
      "datatype": "numeric",
      "title": "CMR Household ID",
      "isDashboardFilter": true,
      "filter": {
        "explicit": false,
        "multiSelection": true,
        "all": true
      },
      "identifier_field": true
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "ssap_applications",
      "column": "application_status",
      "dim": "[ssap_applications.application_status]",
      "datatype": "text",
      "title": "Application Status",
      "isDashboardFilter": true,
      "filter": {
        "explicit": true,
        "multiSelection": true,
        "members": {
          "redacted": true,
          "member_count": 1
        }
      },
      "identifier_field": true
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "ssap_applications",
      "column": "id",
      "dim": "[ssap_applications.id]",
      "datatype": "numeric",
      "title": "Application ID",
      "isDashboardFilter": true,
      "filter": {
        "explicit": false,
        "multiSelection": true,
        "all": true
      },
      "identifier_field": true
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollment",
      "column": "id",
      "dim": "[enrollment.id]",
      "datatype": "numeric",
      "title": "Enrollment ID",
      "isDashboardFilter": true,
      "filter": {
        "explicit": false,
        "multiSelection": true,
        "all": true
      },
      "identifier_field": true
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollment",
      "column": "enrollment_status_description",
      "dim": "[enrollment.enrollment_status_description]",
      "datatype": "text",
      "title": "Enrollment Status",
      "isDashboardFilter": true,
      "filter": {
        "explicit": true,
        "multiSelection": true,
        "members": [
          "Enrolled",
          "Pending"
        ]
      }
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollee",
      "column": "exchg_indiv_identifier",
      "dim": "[enrollee.exchg_indiv_identifier]",
      "datatype": "text",
      "title": "Exchange Individual ID",
      "isDashboardFilter": true,
      "filter": {
        "explicit": false,
        "multiSelection": true,
        "all": true
      },
      "identifier_field": true
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "enrollee",
      "column": "enrollee_status_description",
      "dim": "[enrollee.enrollee_status_description]",
      "datatype": "text",
      "title": "Enrollee Status",
      "isDashboardFilter": true,
      "filter": {
        "explicit": true,
        "multiSelection": true,
        "members": [
          "Enrolled",
          "Pending"
        ]
      }
    }
  },
  {
    "disabled": false,
    "jaql": {
      "table": "partner_permissions",
      "column": "status",
      "dim": "[partner_permissions.status]",
      "datatype": "text",
      "title": "Parner Permission Status",
      "isDashboardFilter": true,
      "filter": {
        "explicit": true,
        "multiSelection": true,
        "members": [
          "ACTIVE",
          "INACTIVE"
        ],
        "filter": {
          "turnedOff": true,
          "exclude": {
            "members": [
              "INACTIVE"
            ]
          }
        }
      }
    }
  }
]
Scrolling
{
  "max_steps": 12,
  "step_pixels": 700,
  "min_wait_per_step_ms": 3000,
  "quiet_ms": 2500,
  "target_widget_elements_found": 2,
  "target_widget_ids_scrolled_into_view": [
    "67212f5223e43f0033fbd3a2",
    "670e6d8923e43f0033fa7fff"
  ],
  "page_vertical_position": 1645,
  "page_vertical_max": 1645,
  "page_container_visible_height": 624,
  "page_container_horizontal_overflow": false,
  "steps": 2,
  "stop_reason": "END_OF_PAGE",
  "scroll_mode": "container",
  "scroll_container": "div",
  "quiet_waits_timed_out": 0,
  "elapsed_seconds": 9.5,
  "widget_scroll": {
    "performed": true,
    "widget_found": true,
    "widget_located_by": "widget_id",
    "candidates_rejected_as_excluded": 0,
    "page_scroll_containers": [
      {
        "key": "page-4",
        "tag": "div",
        "classes": [
          "content"
        ],
        "x": false,
        "y": true,
        "client_width": 799,
        "client_height": 624,
        "scroll_width": 799,
        "scroll_height": 2269,
        "scroll_left": 0,
        "scroll_top": 1645,
        "left": 240,
        "top": 96
      },
      {
        "key": "page-5",
        "tag": "div",
        "classes": [
          "pivot-scroller__view"
        ],
        "x": true,
        "y": false,
        "client_width": 784,
        "client_height": 596,
        "scroll_width": 1034,
        "scroll_height": 596,
        "scroll_left": 0,
        "scroll_top": 0,
        "left": 248,
        "top": -1261
      },
      {
        "key": "page-1",
        "tag": "div",
        "classes": [
          "tags-inner-container",
          "content"
        ],
        "x": false,
        "y": true,
        "client_width": 240,
        "client_height": 624,
        "scroll_width": 240,
        "scroll_height": 1839,
        "scroll_left": 0,
        "scroll_top": 0,
        "left": 0,
        "top": 97
      },
      {
        "key": "page-2",
        "tag": "div",
        "classes": [
          "content"
        ],
        "x": false,
        "y": true,
        "client_width": 241,
        "client_height": 605,
        "scroll_width": 241,
        "scroll_height": 1306,
        "scroll_left": 0,
        "scroll_top": 0,
        "left": 1040,
        "top": 97
      },
      {
        "key": "page-3",
        "tag": "div",
        "classes": [
          "content"
        ],
        "x": false,
        "y": true,
        "client_width": 191,
        "client_height": 72,
        "scroll_width": 191,
        "scroll_height": 78,
        "scroll_left": 0,
        "scroll_top": 0,
        "left": 1065,
        "top": 176
      }
    ],
    "widget_scroll_containers": [
      {
        "key": "widget-0",
        "tag": "div",
        "classes": [
          "pivot-scroller__view"
        ],
        "x": true,
        "y": false,
        "client_width": 784,
        "client_height": 559,
        "scroll_width": 4431,
        "scroll_height": 559,
        "scroll_left": 0,
        "scroll_top": 0,
        "left": 248,
        "top": 149
      }
    ],
    "sweeps": [
      {
        "axis": "horizontal",
        "container": "widget-0",
        "steps": 11,
        "steps_moved": 10,
        "stop_reason": "END_OF_CONTAINER",
        "mode": "scroll_position",
        "quiet_waits_timed_out": 0,
        "final_position": 3647,
        "max_position": 3647,
        "visible_size": 784,
        "content_size": 4431,
        "requests_during_sweep": {
          "jaql_requests_started": 0,
          "same_host_tracked_requests": 7,
          "websocket_frames_sent": 1,
          "websocket_frames_received": 1,
          "sent_frames_mentioning_targets": 0
        },
        "effect": "TRIGGERED_OTHER_REQUESTS",
        "seconds": 36.6
      }
    ],
    "pivot_dom_probe": {
      "before_widget_scroll": {
        "found": true,
        "elements": 2286,
        "text_leaf_elements": 390,
        "tables": 4,
        "tags": [
          {
            "name": "div",
            "count": 1651
          },
          {
            "name": "td",
            "count": 419
          },
          {
            "name": "span",
            "count": 54
          },
          {
            "name": "tr",
            "count": 47
          },
          {
            "name": "col",
            "count": 40
          },
          {
            "name": "button",
            "count": 15
          },
          {
            "name": "svg",
            "count": 15
          },
          {
            "name": "use",
            "count": 15
          },
          {
            "name": "li",
            "count": 5
          },
          {
            "name": "table",
            "count": 4
          },
          {
            "name": "colgroup",
            "count": 4
          },
          {
            "name": "tbody",
            "count": 4
          }
        ],
        "classes": [
          {
            "name": "table-grid__cell",
            "count": 380
          },
          {
            "name": "table-grid__cell--new",
            "count": 380
          },
          {
            "name": "table-grid__cell-corner",
            "count": 380
          },
          {
            "name": "table-grid__content",
            "count": 380
          },
          {
            "name": "table-grid__content__wrapper",
            "count": 380
          },
          {
            "name": "table-grid__content__inner",
            "count": 380
          },
          {
            "name": "table-grid__cell--data",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-level-first",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-level-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-level-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-root-sibling-first",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-root-sibling-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-parent-sibling-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-sibling-even",
            "count": 160
          },
          {
            "name": "table-grid__cell--col-sibling-even",
            "count": 152
          },
          {
            "name": "table-grid__cell--col-sibling-odd",
            "count": 152
          },
          {
            "name": "table-grid__cell--row-sibling-odd",
            "count": 144
          },
          {
            "name": "table-grid__cell--level-last",
            "count": 74
          },
          {
            "name": "table-grid__row",
            "count": 47
          },
          {
            "name": "table-grid__cell--level-first",
            "count": 44
          },
          {
            "name": "table-grid__cell--col-0",
            "count": 42
          },
          {
            "name": "table-grid__column",
            "count": 40
          },
          {
            "name": "table-grid__cell-anchor",
            "count": 39
          },
          {
            "name": "table-grid__cell-anchor-content",
            "count": 39
          },
          {
            "name": "table-grid__cell--fixed-width",
            "count": 39
          }
        ],
        "attributes": [
          {
            "name": "data-ng-class",
            "count": 10
          },
          {
            "name": "data-icon-name",
            "count": 10
          },
          {
            "name": "data-ng-href",
            "count": 10
          },
          {
            "name": "data-ng-click",
            "count": 6
          },
          {
            "name": "aria-hidden",
            "count": 6
          },
          {
            "name": "data-translate",
            "count": 4
          },
          {
            "name": "data-ng-show",
            "count": 4
          },
          {
            "name": "data-testid",
            "count": 4
          },
          {
            "name": "data-ng-hide",
            "count": 3
          },
          {
            "name": "data-ng-if",
            "count": 3
          },
          {
            "name": "data-ng-style",
            "count": 2
          },
          {
            "name": "data-persistent-placeholder",
            "count": 1
          },
          {
            "name": "data-placeholder-title",
            "count": 1
          },
          {
            "name": "data-placeholder-class",
            "count": 1
          },
          {
            "name": "data-model",
            "count": 1
          },
          {
            "name": "data-in-edit",
            "count": 1
          },
          {
            "name": "data-deferred-blur",
            "count": 1
          },
          {
            "name": "data-can-be-empty",
            "count": 1
          },
          {
            "name": "data-on-change",
            "count": 1
          },
          {
            "name": "data-save-on-blur",
            "count": 1
          },
          {
            "name": "data-transput-placeholder-text",
            "count": 1
          },
          {
            "name": "data-transput-placeholder-title",
            "count": 1
          },
          {
            "name": "data-dblclick-handling",
            "count": 1
          },
          {
            "name": "data-ng-dblclick",
            "count": 1
          },
          {
            "name": "data-translate-attr-title",
            "count": 1
          }
        ],
        "roles": [
          {
            "name": "button",
            "count": 74
          },
          {
            "name": "combobox",
            "count": 1
          }
        ],
        "numeric_attributes": []
      },
      "after_horizontal_scroll": {
        "found": true,
        "elements": 2286,
        "text_leaf_elements": 390,
        "tables": 4,
        "tags": [
          {
            "name": "div",
            "count": 1651
          },
          {
            "name": "td",
            "count": 419
          },
          {
            "name": "span",
            "count": 54
          },
          {
            "name": "tr",
            "count": 47
          },
          {
            "name": "col",
            "count": 40
          },
          {
            "name": "button",
            "count": 15
          },
          {
            "name": "svg",
            "count": 15
          },
          {
            "name": "use",
            "count": 15
          },
          {
            "name": "li",
            "count": 5
          },
          {
            "name": "table",
            "count": 4
          },
          {
            "name": "colgroup",
            "count": 4
          },
          {
            "name": "tbody",
            "count": 4
          }
        ],
        "classes": [
          {
            "name": "table-grid__cell",
            "count": 380
          },
          {
            "name": "table-grid__cell--new",
            "count": 380
          },
          {
            "name": "table-grid__cell-corner",
            "count": 380
          },
          {
            "name": "table-grid__content",
            "count": 380
          },
          {
            "name": "table-grid__content__wrapper",
            "count": 380
          },
          {
            "name": "table-grid__content__inner",
            "count": 380
          },
          {
            "name": "table-grid__cell--data",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-level-first",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-level-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-level-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-root-sibling-first",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-root-sibling-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--col-parent-sibling-last",
            "count": 304
          },
          {
            "name": "table-grid__cell--row-sibling-even",
            "count": 160
          },
          {
            "name": "table-grid__cell--col-sibling-even",
            "count": 152
          },
          {
            "name": "table-grid__cell--col-sibling-odd",
            "count": 152
          },
          {
            "name": "table-grid__cell--row-sibling-odd",
            "count": 144
          },
          {
            "name": "table-grid__cell--level-last",
            "count": 74
          },
          {
            "name": "table-grid__row",
            "count": 47
          },
          {
            "name": "table-grid__cell--level-first",
            "count": 44
          },
          {
            "name": "table-grid__cell--col-0",
            "count": 42
          },
          {
            "name": "table-grid__column",
            "count": 40
          },
          {
            "name": "table-grid__cell-anchor",
            "count": 39
          },
          {
            "name": "table-grid__cell-anchor-content",
            "count": 39
          },
          {
            "name": "table-grid__cell--fixed-width",
            "count": 39
          }
        ],
        "attributes": [
          {
            "name": "data-ng-class",
            "count": 10
          },
          {
            "name": "data-icon-name",
            "count": 10
          },
          {
            "name": "data-ng-href",
            "count": 10
          },
          {
            "name": "data-ng-click",
            "count": 6
          },
          {
            "name": "aria-hidden",
            "count": 6
          },
          {
            "name": "data-translate",
            "count": 4
          },
          {
            "name": "data-ng-show",
            "count": 4
          },
          {
            "name": "data-testid",
            "count": 4
          },
          {
            "name": "data-ng-hide",
            "count": 3
          },
          {
            "name": "data-ng-if",
            "count": 3
          },
          {
            "name": "data-ng-style",
            "count": 2
          },
          {
            "name": "data-persistent-placeholder",
            "count": 1
          },
          {
            "name": "data-placeholder-title",
            "count": 1
          },
          {
            "name": "data-placeholder-class",
            "count": 1
          },
          {
            "name": "data-model",
            "count": 1
          },
          {
            "name": "data-in-edit",
            "count": 1
          },
          {
            "name": "data-deferred-blur",
            "count": 1
          },
          {
            "name": "data-can-be-empty",
            "count": 1
          },
          {
            "name": "data-on-change",
            "count": 1
          },
          {
            "name": "data-save-on-blur",
            "count": 1
          },
          {
            "name": "data-transput-placeholder-text",
            "count": 1
          },
          {
            "name": "data-transput-placeholder-title",
            "count": 1
          },
          {
            "name": "data-dblclick-handling",
            "count": 1
          },
          {
            "name": "data-ng-dblclick",
            "count": 1
          },
          {
            "name": "data-translate-attr-title",
            "count": 1
          }
        ],
        "roles": [
          {
            "name": "button",
            "count": 74
          },
          {
            "name": "combobox",
            "count": 1
          }
        ],
        "numeric_attributes": []
      }
    },
    "horizontal_scroll_effect": "TRIGGERED_OTHER_REQUESTS",
    "nested_vertical_scroll_effect": "NO_SCROLLABLE_CONTAINER",
    "requests_during_widget_scroll": {
      "jaql_requests_started": 0,
      "same_host_tracked_requests": 7,
      "websocket_frames_sent": 1,
      "websocket_frames_received": 1,
      "sent_frames_mentioning_targets": 0
    },
    "elapsed_seconds": 42.6
  },
  "interactive_window_used": true,
  "ended_by": "TIMEOUT",
  "seconds": 600.1,
  "jaql_requests_during_window": 0,
  "observation_timeline": {
    "initial_quiet_reached": true,
    "jaql_after_initial_observation": 2,
    "target_widget_ids_in_definition": {
      "Breakdown of Enrollments by EDE and Issuer": [
        "67212f5223e43f0033fbd3a2"
      ],
      "EDE Details": [
        "670e6d8923e43f0033fa7fff"
      ]
    },
    "jaql_after_scroll": 2,
    "jaql_after_widget_scroll": 2,
    "final_quiet_reached": true,
    "jaql_at_stop": 2
  }
}
Breakdown of Enrollments by EDE and Issuer
Status: OBSERVED_VIA_PIVOT2_WEBSOCKET_PENDING_REVIEW · Widget id: 67212f5223e43f0033fbd3a2 · Queries: · HTTP: · Response: NOT_READ (pivot2 response values are not read during discovery)

Dashboard definition metadata (type pivot2, subtype pivot2)
Definition metadata as stored on the dashboard; the dashboard's runtime JAQL request is authoritative for the executed query scope.

Panel: rows
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
0		EDE Business Name	[enrollment_partners.business_name]	text				False		
Panel: values
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
0		Enrollment Count	[enrollment.id]	numeric		count		False	yes	
Panel: columns
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
0		Issuer Name	[enrollment.insurer_name]	text				False		
Panel: filters
none

EDE Details
Status: OBSERVED · Widget id: 670e6d8923e43f0033fa7fff · Queries: 1 · HTTP: {'200': 1} · Response: NOT_READ

Definition sha256:9aabc007b830d2e613db7d907d50baa2536c46d97bce6b6883a156c0ea565411
Endpoint: /api/datasources/MAIN/jaql · Datasource: MAIN · Requests: 1 · Settings: {'count': 220, 'offset': 0, 'isMaskedResult': True, 'format': 'json'}

Datasource identity: {'id': 'localhost_aMAIN', 'title': 'MAIN', 'fullname': 'localhost/MAIN', 'live': False} · Query options: {'format': 'json', 'by': 'widget', 'count': 220, 'offset': 0, 'isMaskedResult': True, 'm2mThresholdFlag': 0, 'ungroup': True}

Dimensions
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
0		Business Name	[enrollment_partners.business_name]	text						
1		Default Broker NPN	[enrollment_partners.default_broker_npn]	text						
2	rows	HIOS Issuer ID	[enrollment_partners.hios_issuer_id]	text						
3	rows	Status	[partner_permissions.status]	text				False		
4	measures	External HH Case ID	[partner_permissions.external_household_case_id]	text				False	yes	
5		CMR Household ID	[cmr_household.id]	numeric					yes	
6		Application ID	[ssap_applications.id]	numeric				False	yes	
7		Enrollment ID	[enrollment.id]	numeric				False	yes	
8		EDE Level	[enrollment_partners.ede_level]	numeric						
Measures
none

Filters
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
9	scope	Benefit Effective Date	[enrollment.benefit_effective_date (Calendar)]	datetime	years			False		
{
  "level": "years",
  "explicit": true,
  "multiSelection": true,
  "members": [
    "2027-01-01T00:00:00"
  ]
}
10	scope	EDE Business Name	[enrollment_partners.business_name]	text				False		
{
  "explicit": false,
  "multiSelection": true,
  "all": true
}
11	scope	Insurance Type	[enrollment.insurance_type_description]	text				False		
{
  "explicit": true,
  "multiSelection": true,
  "members": [
    "Dental",
    "Health"
  ]
}
12	scope	CMR Household ID	[cmr_household.id]	numeric				False	yes	
{
  "explicit": false,
  "multiSelection": true,
  "all": true
}
13	scope	Application Status	[ssap_applications.application_status]	text				False	yes	
{
  "explicit": true,
  "multiSelection": true,
  "members": {
    "redacted": true,
    "member_count": 1
  }
}
14	scope	Application ID	[ssap_applications.id]	numeric				False	yes	
{
  "explicit": false,
  "multiSelection": true,
  "all": true
}
15	scope	Enrollment ID	[enrollment.id]	numeric				False	yes	
{
  "explicit": false,
  "multiSelection": true,
  "all": true
}
16	scope	Enrollment Status	[enrollment.enrollment_status_description]	text				False		
{
  "explicit": true,
  "multiSelection": true,
  "members": [
    "Enrolled",
    "Pending"
  ]
}
17	scope	Exchange Individual ID	[enrollee.exchg_indiv_identifier]	text				False	yes	
{
  "explicit": false,
  "multiSelection": true,
  "all": true
}
18	scope	Enrollee Status	[enrollee.enrollee_status_description]	text				False		
{
  "explicit": true,
  "multiSelection": true,
  "members": [
    "Enrolled",
    "Pending"
  ]
}
19	scope	Parner Permission Status	[partner_permissions.status]	text				False		
{
  "explicit": true,
  "multiSelection": true,
  "members": [
    "ACTIVE",
    "INACTIVE"
  ],
  "filter": {
    "turnedOff": true,
    "exclude": {
      "members": [
        "INACTIVE"
      ]
    }
  }
}
Dashboard definition metadata (type tablewidget, subtype tablewidget)
Definition metadata as stored on the dashboard; the dashboard's runtime JAQL request is authoritative for the executed query scope.

Panel: columns
#	Panel	Title	Dim	Datatype	Level	Agg	Formula	Disabled	Identifier	Filter / Context
0		Business Name	[enrollment_partners.business_name]	text				False		
1		Default Broker NPN	[enrollment_partners.default_broker_npn]	text				False		
2		HIOS Issuer ID	[enrollment_partners.hios_issuer_id]	text				False		
3		Status	[partner_permissions.status]	text				False		
4		External HH Case ID	[partner_permissions.external_household_case_id]	text				False	yes	
5		CMR Household ID	[cmr_household.id]	numeric				False	yes	
6		Application ID	[ssap_applications.id]	numeric				False	yes	
7		Enrollment ID	[enrollment.id]	numeric				False	yes	
8		EDE Level	[enrollment_partners.ede_level]	numeric				False		
9		Is Carrier Partner?	[enrollment_partners.is_carrier_partner]	text				True		
Panel: filters
none

Other widgets observed
Title	Widget id	Queries	HTTP
Pending verification
Reviewer must confirm the Breakdown widget definition, measure, and filter scope before the parser is implemented and before EDE_BREAKDOWN_APPROVED_FINGERPRINT is set.
coverage_year and hios_issuer_id are only populated if they are dimensions of the Breakdown widget.
The EDE Details HIOS ID is not assumed to identify the enrollment issuer.
