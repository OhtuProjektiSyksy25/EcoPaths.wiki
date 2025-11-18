# Logging Module

A structured logging system built on top of Python's standard `logging` library.

It provides:

- Dual output: **stdout (human readable)** and **file (JSON)**
- Structured fields (`extra_data`)
- Helpers for common events

---

The logging system consists of three parts:

| File | Purpose |
|------|----------|
| `logger.py` | Provides the `AppLogger` wrapper and shared logger instance |
| `formatters.py` | Custom JSON formatter |
| `conf.py` | Logging configuration (handlers, filters, JSON file output) |

This ensures consistent logging for the whole backend.

# Overview

## 1. Basic Logging
```python
log.info("App started successfully")
log.error("Route failed", endpoint="/api/route")
log.warning("Cache miss", key="user_123")
```

Anything passed as keyword arguments becomes structured JSON:
```json
{
  "level": "WARNING",
  "message": "Cache miss",
  "key": "user_123",
  "filename": "users.py",
  "lineno": 12
}
```

## 2. Log Levels

| Level | Meaning |
|-------|---------|
| DEBUG (10) | Verbose internal details |
| INFO (20) | Normal application events |
| WARNING (30) | Unexpected but non-fatal |
| ERROR (40) | Something failed |
| CRITICAL (50) | System-wide failure |

Use these consistently across code.

## 3. Output Behavior (Console vs File)

Your logger can output to:

| Output | Format | Purpose |
|--------|--------|---------|
| stdout | Human readable | Local debugging, container logs |
| log file | JSON | Filtering, dashboards, log collectors |

Controlled via environment variables:

| Env var | Purpose |
|---------|---------|
| `LOG_LEVEL` | Log level (default INFO) |
| `LOG_JSON=true` | Forces JSON output |
| `LOG_FILE=/path/app.log` | Enables file logging |

## 4. Simple filtering of JSON Logs

### CLI with `jq`
```bash
jq 'select(.level == "ERROR")' app.log
```

### Filter by module
```bash
jq 'select(.filename == "redis_cache.py")' app.log
```