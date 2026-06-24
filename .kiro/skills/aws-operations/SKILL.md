---
name: "aws-operations"
description: "AWS operational patterns for CloudWatch logs, metrics, X-Ray tracing, Lambda/ECS/ROSA health checks, and deployment verification. Covers authentication, multi-environment safety, and troubleshooting workflows. Activate when performing AWS operational tasks."
---

# AWS Operations Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides AWS operational patterns for observability, deployment verification, and troubleshooting.

---

## Authentication

### AWS SSO (Preferred)

```bash
aws sso login --profile <profile-name>
aws sts get-caller-identity --profile <profile-name>
```

### Named Profiles

Profiles are configured in `~/.aws/config`. Always use `--profile` explicitly.

### Environment Variables (Fallback)

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...  # if using temporary credentials
```

---

## Environment Safety

| Environment | Read | Write | Notes |
|-------------|------|-------|-------|
| DEV | Allowed | With explicit approval | Always confirm before modifying |
| SI (Staging) | Allowed | FORBIDDEN | Changes via CI/CD pipeline only |
| Production | Allowed | FORBIDDEN | Changes via CI/CD pipeline only |

---

## CloudWatch Logs

### Log Insights Query

```bash
QUERY='fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 50'

aws logs start-query \
  --log-group-name "/aws/lambda/<function-name>" \
  --start-time $(date -d '1 hour ago' +%s) \
  --end-time $(date +%s) \
  --query-string "$QUERY" \
  --profile <profile> --region us-east-1

# Get results (wait a few seconds for query to complete)
aws logs get-query-results --query-id <query-id> --profile <profile> --region us-east-1
```

### Common Log Patterns

| Purpose | Filter |
|---------|--------|
| Errors | `filter @message like /ERROR/` |
| Slow requests | `filter @duration > 5000` |
| Cold starts | `filter @message like /INIT_START/` |
| Specific trace | `filter @message like /<trace-id>/` |
| Timeouts | `filter @message like /Task timed out/` |

---

## CloudWatch Metrics

### Essential Lambda Metrics

```bash
# Error count over last hour
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=<function-name> \
  --start-time $(date -d '1 hour ago' -u +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 --statistics Sum \
  --profile <profile> --region us-east-1
```

| Metric | Namespace | Key Dimensions |
|--------|-----------|----------------|
| Lambda errors | AWS/Lambda | FunctionName |
| Lambda duration | AWS/Lambda | FunctionName |
| API Gateway 5xx | AWS/ApiGateway | ApiName, Stage |
| API Gateway latency | AWS/ApiGateway | ApiName, Stage |
| ECS CPU | AWS/ECS | ClusterName, ServiceName |
| ALB target response | AWS/ApplicationELB | TargetGroup |

### Check Active Alarms

```bash
aws cloudwatch describe-alarms --state-value ALARM --profile <profile> --region us-east-1
```

---

## X-Ray Distributed Tracing

### Get Trace Summaries

```bash
aws xray get-trace-summaries \
  --start-time $(date -d '30 minutes ago' +%s) \
  --end-time $(date +%s) \
  --filter-expression 'service("<service-name>") AND responsetime > 2' \
  --profile <profile> --region us-east-1
```

### Get Full Trace

```bash
aws xray batch-get-traces --trace-ids <trace-id> --profile <profile> --region us-east-1
```

### Common Filter Expressions

| Purpose | Expression |
|---------|------------|
| Slow requests | `responsetime > 2` |
| Errors only | `error = true` |
| Specific service | `service("<name>")` |
| Faults (5xx) | `fault = true` |

---

## Deployment Verification

### Lambda

```bash
aws lambda get-function-configuration --function-name <name> --profile <profile> --region us-east-1
aws lambda list-event-source-mappings --function-name <name> --profile <profile> --region us-east-1
```

### ECS Service

```bash
aws ecs describe-services --cluster <cluster> --services <service> --profile <profile> --region us-east-1
aws ecs list-tasks --cluster <cluster> --service-name <service> --profile <profile> --region us-east-1
```

### ROSA / OpenShift (via oc CLI)

```bash
oc login --token=<token> --server=<cluster-url>
oc get pods -n <namespace>
oc get deployments -n <namespace>
oc logs deployment/<name> -n <namespace> --tail=100
```

### API Gateway

```bash
aws apigateway get-rest-apis --profile <profile> --region us-east-1
aws apigateway get-deployments --rest-api-id <id> --profile <profile> --region us-east-1
```

---

## Troubleshooting Workflow

1. **Scope**: Identify affected service, environment, time window
2. **Alarms**: Check for active CloudWatch alarms
3. **Logs**: Query CloudWatch Logs Insights for errors in the time window
4. **Metrics**: Check error rates, latency spikes, throttles
5. **Traces**: Use X-Ray to follow failing requests across services
6. **Report**: Summarize findings with root cause, impact, and recommendation

---

## Health Check Patterns

### Service Health

```bash
# Direct endpoint check
curl -s https://<api-url>/health | jq .

# ALB target health
aws elbv2 describe-target-health \
  --target-group-arn <arn> \
  --profile <profile> --region us-east-1
```

### Route 53 Health Checks

```bash
aws route53 get-health-check-status --health-check-id <id> --profile <profile>
```
