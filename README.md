# Sample Credit Application

This repository contains a Java 21 compatible app with:

- `credit-ui`: frontend service serving a simple form
- `credit-input`: backend service receiving form data, storing it locally, and calling the policy generator
- `policy-generator`: backend service returning a deterministic application number for a given input

No database is used. All input and logs are written to local files.

## Ports

- `credit-ui`: http://localhost:8080
- `credit-input`: http://localhost:8081
- `policy-generator`: http://localhost:8082
- `traefik`: http://localhost:8088

## Service URL environment variables

The service-to-service URLs are configurable through environment variables:

- `CREDIT_INPUT_APPLY_URL` (used by `credit-ui`, default: `http://localhost:8088/api/credit/apply`)
- `POLICY_GENERATOR_GENERATE_URL` (used by `credit-input`, default: `http://localhost:8088/policy/api/policy/generate`)

`start-all.sh` sets these defaults automatically and exports them before booting the services.

## Run the services

Use the helper script from the repository root:

```bash
./start-all.sh
```

This will start all services in the background and write shell output to `logs/*.shell.log`.

To stop the services, run:

```bash
./stop-all.sh
```

Then open the UI directly at:

```bash
http://localhost:8080
```

## Route All Calls Through Traefik

To capture access logs for both user traffic and inter-service calls:

1. Start services:

```bash
./start-all.sh
```

2. Start Traefik (v3.6.13):

```bash
./traefik --configFile=traefik.toml
```

3. Open the UI through Traefik:

```bash
http://localhost:8088
```

With this setup:

- Browser -> `credit-ui` goes through Traefik.
- `credit-ui` -> `credit-input` goes through Traefik.
- `credit-input` -> `policy-generator` goes through Traefik.

## Local files

- `logs/credit-ui.log`
- `logs/credit-input.log`
- `logs/policy-generator.log`
- `logs/traefik-access.log`
- `data/credit-input-records.jsonl`
- `data/policy-generator-applications.json`

## Notes

- The policy generator returns the same application number for the same input payload.
- Each service logs transaction details locally.
- Envoy inspects request/response payloads in memory, converts PII-like strings into numeric counters, and writes only derived counts to access logs.
- Raw request and response payload bodies are not exported to Envoy access logs, Alloy, or the OpenTelemetry Collector.
- PII metrics count sensitive-looking strings by route/service flow. Aadhaar detection includes valid 12-digit matches plus suspicious 11-14 digit near matches; credit card detection uses Luhn validation.
- No database is used.

## PII Detection Metrics

The proxy-layer PII flow is:

```text
plaintext HTTP payload -> Envoy Lua scan -> derived count fields -> Alloy/OTel metrics
```

The access log contains fields such as:

```text
request_pii_aadhaar_total_count
request_pii_aadhaar_suspicious_count
request_pii_pan_count
request_pii_credit_card_count
request_pii_total_count
response_pii_total_count
```

Alloy exposes counters such as:

```text
pii_aadhar_number_transferred_total
pii_aadhar_suspicious_transferred_total
pii_pan_number_transferred_total
pii_credit_card_number_transferred_total
pii_response_payload_matches_total
```

To send these metrics to Grafana Cloud, set the Prometheus remote-write
credentials before starting Alloy:

```bash
export GRAFANA_CLOUD_PROMETHEUS_REMOTE_WRITE_URL="https://prometheus-prod-<region>.grafana.net/api/prom/push"
export GRAFANA_CLOUD_PROMETHEUS_USERNAME="<grafana-cloud-prometheus-user-id>"
export GRAFANA_CLOUD_PROMETHEUS_PASSWORD="<grafana-cloud-api-token>"
```

Then start Alloy with:

```bash
alloy run --server.http.listen-addr=0.0.0.0:12345 alloy-pii-metrics.alloy
```

Or pass the variables inline:

```bash
GRAFANA_CLOUD_PROMETHEUS_REMOTE_WRITE_URL="https://prometheus-prod-<region>.grafana.net/api/prom/push" \
GRAFANA_CLOUD_PROMETHEUS_USERNAME="<grafana-cloud-prometheus-user-id>" \
GRAFANA_CLOUD_PROMETHEUS_PASSWORD="<grafana-cloud-api-token>" \
alloy run --server.http.listen-addr=0.0.0.0:12345 alloy-pii-metrics.alloy
```
