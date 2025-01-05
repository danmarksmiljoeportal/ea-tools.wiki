# Health Check Endpoint Documentation

## Overview
This document provides details about the health check endpoint of the application. The endpoint verifies the operational status of various system components and provides relevant metrics.

---

## Endpoint Details

- **HTTP Method:** GET  
- **Route:** `/health`
- **List Application Service Implement**: 
  - https://eatools.udv.miljoeportal.dk/publicanalyze

---

## Response Format
The endpoint returns a JSON array containing the status of different system components. Each object in the array represents a single component with the following properties:

| Field          | Type     | Description                                                  |
|-----------------|----------|--------------------------------------------------------------|
| `type`         | `string` | The name of the component being checked (e.g., `Database`).  |
| `status`       | `string` | The health status of the component (`ok`, `warning`, `fail`).  |
| `responseTime` | `string` | The time taken to check the component (in `hh:mm:ss.fffffff` format). |
| `description`  | `string` | Additional information about the component's status.         |

---

## Sample Response
### Healthy Components
```json
[
  {
    "type": "Database",
    "status": "ok",
    "responseTime": "00:00:02.6808772",
    "description": "Service is fully operational"
  },
  {
    "type": "AzureStorage",
    "status": "warning",
    "responseTime": "00:00:04.7517097",
    "description": "Slow response time detected"
  },
  {
    "type": "ApplicationInsight",
    "status": "ok",
    "responseTime": "00:00:00.0466226",
    "description": "Metrics reporting normally"
  }
]
