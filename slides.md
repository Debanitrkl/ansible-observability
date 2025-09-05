---
title: "Tracing the Playbook: Streaming Ansible Telemetry into Parseable"
author: Debabrata Panigrahi • Founding Engineer, Parseable
date: "September 2024"
theme:
  override:
    footer:
      style: template
      left:
        image: parseable-logo.png
      center: '**Ansible Meetup** - <span class="noice">Parseable</span> _Telemetry_'
      right: "{date} • {current_slide} / {total_slides}"
      height: 3
    palette:
      classes:
        noice:
          foreground: red
---

`$WHOAMI`
---

<!-- alignment: center -->

![image:width:30%](speaker.jpeg)

- `k8s` contributor, part of release team v1.24-1.26
- Moderator k8s dev mailing list
- LFX Mentee `ChaosMesh` Project, added the aws chaos experiment. 
- Other Open source contributions:
  - `backstage`
  - `harness-oss`

<!-- alignment: center -->

## Thinks more about Sustainable Open Source than the meaning of life


<!-- end_slide -->

Agenda
---
- Why trace Ansible playbooks?
- Data flow: Ansible -> OpenTelemetry -> Parseable
- OpenTelemetry 101 (traces, spans, attributes)
- Instrumentation options for Ansible
- OTel Collector config for Parseable
- Live demo
- Q&A

<!-- end_slide -->

Why trace Ansible Playbooks?
---
- Faster RCA: see which task/host changed what, and when
- Performance: task- and host-level timing insights
- Compliance/Auditing: who ran what, where, with outcome
- Correlate infra changes with app/service signals

<!-- end_slide -->

Data Flow: Ansible -> OpenTelemetry -> Parseable
---

![image:width:100%](data-flow.png)

Key:
- Ansible emits spans/events (task start/ok/failed, timings, host, module)
- Collector receives via OTLP, enriches, batches
- Collector exports to Parseable (configure endpoint/auth)

<!-- end_slide -->

What is Parseable?
---

![image:width:100%](parseable-architecture.png)

- Open-source, cloud-native unified observability platform
- Fast attribute search and time-range queries
- Simple operations, low resource footprint
- S3-compatible object storage support options
- Use cases: central telemetry storage, troubleshooting, audit, long-term retention

<!-- end_slide -->

What is OpenTelemetry?
---

OpenTelemetry is an observability framework and toolkit designed to facilitate the:
- **Generation**
- **Export** 
- **Collection**

of `telemetry data such as traces, metrics, and logs`.

**Key characteristics:**
- Open source, vendor- and tool-agnostic
- Works with broad variety of observability backends (Jaeger, Prometheus, commercial offerings)
- **Not an observability backend itself** - focuses on instrumentation
- Enables easy instrumentation regardless of programming language, infrastructure, runtime
- Backend (storage) and frontend (visualization) are intentionally left to other tools

![image:width:50%](otel-collector.png)

<!-- end_slide -->

Telemetry 101: Logs
---

Logs are discrete records with rich context, perfect for debugging and audit:

- **Structured data**: JSON format with timestamps, levels, and contextual fields
- **Event-driven**: Capture specific moments in application execution
- **Rich context**: Include request IDs, user info, error details
- **Searchable**: Query by any field for troubleshooting
- **Audit trail**: Track who did what, when, and where

Use cases: Error investigation, compliance auditing, user behavior analysis

<!-- end_slide -->

Telemetry 101: Metrics
---

Metrics are `numeric time series data` for monitoring system health:

- **Counters**: Always increasing values (requests served, errors occurred)
- **Gauges**: Point-in-time measurements (CPU usage, memory consumption)
- **Histograms**: Distribution of values (response times, request sizes)
- **Summaries**: Statistical summaries with quantiles (P50, P95, P99)

Use cases: SLOs/SLIs, capacity planning, alerting, trend analysis

![image:width:100%](time-series-2000-opt.png)

<!-- end_slide -->

Telemetry 101: Traces
---

At a fundamental level, a trace represents a tree of spans, capturing the full journey of a request as it moves through different components of a distributed system.

Each trace starts with a root span, representing the initial entry point, for example, a user request hitting an API Gateway. Every subsequent span records an operation triggered during the processing of that request: database queries, service-to-service calls, cache lookups, and more.

In pure graph theory terms, a trace is a `directed acyclic graph (DAG)`:
- **Single Root**: Exactly one starting point with no parent
- **Directed Edges**: Child spans point back to their parents  
- **Acyclic Nature**: No loops allowed

```text
trace_id | span_id | parent_span_id | service_name | operation_name
abc123   | 1       | NULL          | API Gateway  | GET /login
abc123   | 2       | 1             | Auth Service | Validate Token
abc123   | 3       | 1             | User Service | Fetch Profile
abc123   | 4       | 3             | DB Service   | SQL Query
```

<!-- end_slide -->

Trace anatomy (Ansible example)
---

```text
Trace: playbook run (trace_id=abc123)
└─ span: play "site.yml"
   ├─ span: task "ping" host=a [module=ping, status=ok]
   │   └─ event: stdout "pong"
   └─ span: task "copy file" host=b [module=copy, status=changed]
       └─ event: stdout "Hello from Ansible Meetup!"

Span attributes (examples): task.name, task.action, inventory.host, ansible.status, duration.ms
```

<!-- end_slide -->

Metrics anatomy (Ansible context)
---

Examples you might emit/derive:
- ansible.tasks.total (counter)
- ansible.tasks.changed (counter)
- ansible.task.duration.ms (histogram)
- host.cpu.utilization (gauge)

How to read them:
- Counters grow over time (rate = per-second changes)
- Gauges are instantaneous levels
- Histograms show latency distribution (P50/P95/P99)

<!-- end_slide -->

Logs anatomy (Ansible event)
---

```json
{
  "ts": "2025-09-04T16:45:00Z",
  "level": "info",
  "service.name": "ansible",
  "playbook.name": "demo/playbook.yml",
  "task.name": "Create a file",
  "task.action": "copy",
  "inventory.host": "localhost",
  "ansible.status": "changed",
  "ansible.changed": true,
  "message": "created /tmp/ansible_meetup.txt"
}
```

Tips:
- Prefer structured JSON for easy querying in Parseable
- Add correlation IDs (trace_id/span_id) when available

<!-- end_slide -->


Instrumenting Ansible (Callback plugin)
---

```python
# callback_plugins/otel_callback.py
from ansible.plugins.callback import CallbackBase
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
import os

provider = TracerProvider()
provider.add_span_processor(
    BatchSpanProcessor(
        OTLPSpanExporter(
            endpoint=os.getenv("OTEL_EXPORTER_OTLP_ENDPOINT", "http://localhost:4318/v1/traces")
        )
    )
)
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("ansible.otel")

class CallbackModule(CallbackBase):
    CALLBACK_VERSION = 2.0
    CALLBACK_TYPE = 'notification'
    CALLBACK_NAME = 'otel'

    def v2_playbook_on_task_start(self, task, is_conditional):
        self._span = tracer.start_span(name=f"task:{task.get_name()}")

    def v2_runner_on_ok(self, result):
        if hasattr(self, "_span"):
            self._span.set_attribute("host", result._host.get_name())
            self._span.set_attribute("task", result.task_name)
            self._span.set_attribute("changed", bool(getattr(result, 'is_changed', lambda: False)()))
            self._span.end()
```

[Note] Enable via `ansible.cfg`: `callback_plugins = ./callback_plugins` and `callbacks_enabled = otel`.

<!-- end_slide -->

OTel Collector config (example)
---

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: {}
exporters:
  # Send OTLP over HTTP to Parseable's ingest endpoint
  otlphttp/parseable:
    endpoint: ${PARSEABLE_OTLP_HTTP_ENDPOINT}  # e.g. https://parseable.example/otlp
    headers:
      Authorization: Bearer ${PARSEABLE_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/parseable]
```

[Note] Adjust endpoint/headers per Parseable’s ingestion docs. If your setup expects logs, consider the logs-based approach (next slide).

<!-- end_slide -->

Security considerations
---

- Avoid sending secrets; scrub env/vars in callback
- Use TLS endpoints and tokens; scope tokens minimally
- Limit PII in attributes; prefer IDs over raw values
- Keep Collector configs in version control with secrets outside

<!-- end_slide -->

Live Demo Plan
---

1) Start OTel Collector with Parseable exporter configured
2) Run playbook with callback enabled (emits spans)
3) Watch data arrive in Parseable (query by trace_id/task/host)

Commands (example):
```bash
otelcol --config collector.yaml
ANSIBLE_CALLBACK_PLUGINS=./callback_plugins \
ANSIBLE_LOAD_CALLBACK_PLUGINS=True \
ANSIBLE_STDOUT_CALLBACK=default \
ansible-playbook -i demo/inventory.ini demo/playbook.yml
```
<!-- end_slide -->

Live Demo: Query Parseable
---

Let's check what datasets are available in Parseable:

```bash +exec
curl -X GET "https://demo.parseable.com/api/v1/logstream" \
  -H "Authorization: Basic YWRtaW46YWRtaW4=" \
  -H "Content-Type: application/json" | jq -r '.[] | "• \(.name)"'
```

<!-- end_slide -->

Live Demo: Query OTel Logs
---

Let's run a SQL query on the otellogs stream to analyze order data:

```bash +exec
curl -X POST "https://demo.parseable.com/api/v1/query" \
  -H "Authorization: Basic YWRtaW46YWRtaW4=" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SELECT COUNT(*) as total_events FROM otellogs LIMIT 5",
    "startTime": "2024-01-01T00:00:00Z",
    "endTime": "2025-12-31T23:59:59Z",
    "streamName": "otellogs"
  }' | jq '.'
```

<!-- end_slide -->

![image:width:30%](a55t0u.gif)

<!-- end_slide -->

Takeaways
---

- Tracing Ansible = visibility into each task/host change and timing
- OTel standardizes telemetry, enabling vendor-neutral pipelines
- Parseable gives fast search and simple ops for telemetry at scale
- Start small (localhost), instrument incrementally, iterate on schema.



<!-- end_slide -->

Before you leave, Star us on GitHub
---

Parseable Repository:
https://github.com/parseablehq/parseable

Scan the QR to open the repo and drop us a ⭐

```bash +exec
curl -s "https://qrenco.de/https://github.com/parseablehq/parseable"
```

<!-- end_slide -->
