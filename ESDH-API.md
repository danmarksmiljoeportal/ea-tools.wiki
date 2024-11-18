# Overview

This API provides capabilities for `surveying` the environmental impacts of a planned `project` within a defined geographical area.

- Perform a `survey` given a specific `project` and `project type`
- Get detailed `observations` about what environmental data the planned `project` overlaps
- Create a PDF report with all detailed findings from the `survey`.

Given a polygon and a specific `project type` the API will perform a `survey` of existing, relevant observations the polygon overlaps and return all the specific observations.

# Authentication & Authorization

The endpoints support authentication using either client credentials or authorization code flow. For system-system integrations, using client credentials is the recommended approach. 

The following claims are necessary, to authenticate and authorize with the API:

| Type | Usage |
| ------ | ------ |
| sub | Unique identifier for the caller |
| name | Name identifying the caller |
| vat | The organizational context |
| role | `miljoe_eatools_esdh` |

All claims are managed on the system side when the caller requests a token from the IdP.

# Endpoints

| Environment | IdP | Endpoint | Swagger | Usage |
| ------ | ------ | ------ | ----- | ----- |
| UDV | https://log-in.test.miljoeportal.dk | https://b0907-udv-publicanalyze-app.azurewebsites.net/ | https://b0907-udv-publicanalyze-app.azurewebsites.net/swagger/index.html | Internal development environment (temporary URL) |
| TEST | https://log-in.test.miljoeportal.dk | https://b0907-test-publicanalyze-app.azurewebsites.net/ | https://b0907-test-publicanalyze-app.azurewebsites.net/swagger/index.html | Internal test environment (temporary URL) |
| DEMO | https://log-in.test.miljoeportal.dk | https://eatools.demo.miljoeportal.dk/publicanalyze/ | https://eatools.demo.miljoeportal.dk/publicanalyze/swagger/index.html | External test environment. E.g. for operators to test integrations. |
| PROD | https://log-in.miljoeportal.dk | https://eatools.miljoeportal.dk/publicanalyze/ | https://eatools.miljoeportal.dk/publicanalyze/swagger/index.html | Used for production |

# Use Cases

## Survey Planned Project in a specific geographic location



# Errors 

The API follows standard conventions for setting HTTP codes according to result.

In general, there are three status code ranges you can expect:
- `2xx` status means success
- `4xx` errors relate to the provided information. E.g. lack of access (roles) or bad data.
- `5xx` errors are typically internal server errors. Something that causes a transaction to fail.

# Defined Concepts

**`Observation`**

**`Project`**

**`Project Type`**

**`Survey`**

**`Surveying`**

**`Survey Template`**

