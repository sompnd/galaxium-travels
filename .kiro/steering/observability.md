---
inclusion: auto
name: observability
description: Observability conventions including structured JSON logging format, trace correlation, CloudWatch metrics, health check requirements, alerting patterns, and what NOT to log. Use when generating logging, monitoring, or alerting code.
---

# Observability Standards

> **Steering file -- loaded on every Kiro interaction.**
> These are the platform's observability conventions. Kiro must follow these patterns when generating logging, monitoring, tracing, or alerting code.

---

## Observability Stack

- **CloudWatch** -- metrics, logs, alarms, and dashboards
- **AWS X-Ray** -- distributed tracing for serverless and cloud-native workloads
- **Structured JSON logging** -- required for all services

---

## Structured Logging

All applications must emit **structured JSON logs**. This enables centralized log aggregation, search, and alerting.

### Required Log Fields

```json
{
  "timestamp": "2025-05-08T12:34:56.789Z",
  "level": "INFO",
  "service": "booking-service",
  "environment": "production",
  "trace_id": "123e4567-e89b-12d3-a456-426614174000",
  "message": "Descriptive log message"
}
```

### Recommended Additional Fields

- `context.userId` -- user ID (never full PII)
- `context.endpoint` -- API endpoint being accessed
- `context.method` -- HTTP method
- `context.statusCode` -- HTTP status code
- `context.durationMs` -- request duration in milliseconds
- `error.code` -- error code for ERROR level logs
- `error.message` -- error description
- `error.stackTrace` -- stack trace (ERROR level only, server-side only)

### Log Levels

| Level | When to Use |
|-------|-------------|
| ERROR | Failures requiring attention. Include error code, message, and stack trace. |
| WARN | Unexpected conditions that are handled but may indicate issues. |
| INFO | Significant business or operational events (request received, processing complete). |
| DEBUG | Detailed diagnostic information. Disabled in production unless sampling. |

---

## What NOT to Log

- Passwords, tokens, API keys, or secrets
- Full credit card numbers, SSNs, or other PII
- Request/response bodies containing sensitive customer data
- Internal hostnames or IP addresses in production logs
- Stack traces in user-facing API responses (log server-side only)

---

## Lambda Logging

Use **AWS Lambda Powertools** for all Lambda function logging. Powertools standardizes structured logging across Python, Java, and TypeScript runtimes.

```python
from aws_lambda_powertools import Logger
logger = Logger(service="booking-service")
```

```typescript
import { Logger } from '@aws-lambda-powertools/logger';
const logger = new Logger({ serviceName: 'booking-service' });
```

---

## Health Checks

Every service must expose a health endpoint:

- Respond within 3 seconds
- Return HTTP 200 only when the service can handle requests
- Check critical dependencies (database connectivity)
- Do NOT perform expensive operations in health checks
- Health endpoints must not require authentication

---

## Essential Metrics

### Lambda
- Duration (avg, p99), Errors, Invocations, Throttles, Cold starts

### API Gateway
- 4xx errors, 5xx errors, Request count, Latency (avg, p99)

### Containers
- CPU/memory utilization, request count, error rate, response time

---

## Alerting Best Practices

- Alert on symptoms (error rate, latency), not causes (CPU alone)
- Use anomaly detection for metrics with variable baselines
- Route critical alerts to on-call, warnings to team channels
- Set meaningful thresholds based on your workload, not copied defaults
