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

The caller only needs to request a token from the IdP using the supplied client id and client credentials.

All claims are managed on the system side when the caller requests a token from the IdP.

# Endpoints

| Environment | IdP | Endpoint | Swagger | Usage |
| ------ | ------ | ------ | ----- | ----- |
| UDV | https://log-in.test.miljoeportal.dk | https://b0907-udv-publicanalyze-app.azurewebsites.net/ | https://b0907-udv-publicanalyze-app.azurewebsites.net/swagger/index.html | Internal development environment (temporary URL) |
| TEST | https://log-in.test.miljoeportal.dk | https://b0907-test-publicanalyze-app.azurewebsites.net/ | https://b0907-test-publicanalyze-app.azurewebsites.net/swagger/index.html | Internal test environment (temporary URL) |
| DEMO | https://log-in.test.miljoeportal.dk | https://eatools.demo.miljoeportal.dk/publicanalyze/ | https://eatools.demo.miljoeportal.dk/publicanalyze/swagger/index.html | External test environment. E.g. for operators to test integrations. |
| PROD | https://log-in.miljoeportal.dk | https://eatools.miljoeportal.dk/publicanalyze/ | https://eatools.miljoeportal.dk/publicanalyze/swagger/index.html | Used for production |

# Use Cases

## Survey a Project in a specific geographic location

As a caller I know the `project type` and `geometry` of my `project` and I want to `survey` what the environmental impact of that `project` is, in a specific geographic location.

[![](https://mermaid.ink/img/pako:eNptkkFPg0AQhf8K2auttVSrctAYsdEYo2kTD4qH6e4Aa4HF3dkm2vS_O4CtJsiJme-9F4aZjZBGoYiEww-PlcRYQ2ahTKqAH_BkKl8u0XZ1DZa01DVUFMzCAFxws4hv-yzuYPzw1AqCq6e7vmjxfL0T3ZsqLfSK3Fp2ulk4vLg44JgoeFyjLaCeY20sdTTuMAf8i7nPeNh3v779-lnRCmbG8nioAgUEf-OHDZ2j8wUBBYWuVr1P29NVAfayZ37nvJ7nFnl0-2PsWb50zZA8_28xECXaErTi7WwaZSIoxxITEfGrwhQ4IxGDDpXaWmOvJBnrGkUKhcOk2nJMs8XFZyVFRNbjQFjjs1xErWIgfM2T79a-7_KGXoz5rVFpTn7obqU9mZ3zpiV7YWFAIZcbQZ91I860IxZLXrHOmr63BbdzotpFo1GDDzNNuV8eSlOOnFY5H0m-Pp-OpuH0DMIJTk8ncDKZKLkcn5-l4fE4VadH4xDEdrv9Bv3l36U?type=png)](https://mermaid.live/edit#pako:eNptkkFPg0AQhf8K2auttVSrctAYsdEYo2kTD4qH6e4Aa4HF3dkm2vS_O4CtJsiJme-9F4aZjZBGoYiEww-PlcRYQ2ahTKqAH_BkKl8u0XZ1DZa01DVUFMzCAFxws4hv-yzuYPzw1AqCq6e7vmjxfL0T3ZsqLfSK3Fp2ulk4vLg44JgoeFyjLaCeY20sdTTuMAf8i7nPeNh3v779-lnRCmbG8nioAgUEf-OHDZ2j8wUBBYWuVr1P29NVAfayZ37nvJ7nFnl0-2PsWb50zZA8_28xECXaErTi7WwaZSIoxxITEfGrwhQ4IxGDDpXaWmOvJBnrGkUKhcOk2nJMs8XFZyVFRNbjQFjjs1xErWIgfM2T79a-7_KGXoz5rVFpTn7obqU9mZ3zpiV7YWFAIZcbQZ91I860IxZLXrHOmr63BbdzotpFo1GDDzNNuV8eSlOOnFY5H0m-Pp-OpuH0DMIJTk8ncDKZKLkcn5-l4fE4VadH4xDEdrv9Bv3l36U)


# Errors 

The API follows standard conventions for setting HTTP codes according to result.

In general, there are three status code ranges you can expect:
- `2xx` status means success
- `4xx` errors relate to the provided information. E.g. lack of access (roles) or bad data.
- `5xx` errors are typically internal server errors. Something that causes a transaction to fail.

Error objects for each request is defined above.

# Defined Concepts

**`Geometry`** a geographically bound polygon defining the geographic area affected by the planned `project`.

**`Observation`** the data relating to an overlap between the supplied geometry and an object on a specific layer. Observations are only identified for layers exposed as WFS service, where the data on the layer is described as geometry with describing attributes.

**`Project`** the planned activity that should be `surveyed` for it's environmental impact.

**`Project Type`** defines the `project` and is used to define which list of layers a survey should be performed with. The type typically describes a specific construction project, such as solar farm, wind, , etc.

**`Survey`** the process of finding overlaps between the supplied geomtry and a list of one or more predefinede layers.

**`Survey Template`** a template for how to perform a `survey` that defines the specific parameters for the `survey` including the list of predefined layers, how much buffer (padding) to add to the supplied geometry, etc.

**`Survey Template Id`** the id of the `survey template` to use to perform the `survey`. The id depends on the `project type`.

