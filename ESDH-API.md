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

# Overlap report output
## Response of API
- We return a JSON object containing `outputFormat` and `downloadUrl`, which provides a URL for downloading:
  - A ZIP file that includes JSON data, overlap image and a PDF file when the report's outputFormat is set to ReportAndData.
  - A ZIP file containing the data when the report's outputFormat is set to Data.
  - A PDF file when the report's outputFormat is set to Report.

## Json data and overlap image
A JSON file containing a complete overlap result that provides:
- Information about the overlapping features of each dataset.
- The closest feature in case of non-overlap.
- Any errors from GeoServer, if present.

It also includes an image (PNG or JPG file) that illustrates how the dataset's geometry overlaps with the main geometry. 

#### Response detail

### JSON Schema for Overlap Analysis Result  

```json
{
   "geometry": "[geojson]",  // The data the user sent as part of the request.
   "surveyTemplateId": "[GUID]",     // Unique identifier for the survey template sent by the user.
   "buffer": "[int]",        // The buffer radius specified in the request.
   "geometryWithBuffer": "[int]", // The final geometry used for report results (combination of geometry and buffer).
   "layers": [               // Detailed information about each requested layer, including successful and failed ones.
      {
         "datasetId": "<id from datacatalogue>",   // The dataset Id used in the datacatalogue.
         "buffer": "[int]",                      // The override buffer value if applied.
         "objectDefinition": [                   // Attribute details of feature which get from GeoServer in the layer.
            {
               "attributeName": "<string>",
               "attributeFriendlyName": "<string>"
            }
         ],
         "objectCount": "[int]",                 // Number of objects within the analysis area.
         "objects": [{ ... }],                   // Overlap objects with attributes, ordered as specified in `objectDefinition`.
         "closestObjectDistanceInMeter": "[int]", // Distance to the closest object if no overlaps are found; otherwise `null`. Only execute when setup in dataset of survey template
         "mapImageFile": "[image]",              // GUID for the map image of the layer.
         "wmsErrorMessage": "<string>",          // Error from WMS service, if any.
         "wfsErrorMessage": "<string>"           // Error from WFS service, if any.
      }
   ],
   "created": "<datetime>"  // 13: The datetime when report was completed.
}
```

#### Notes
1. Detailed Layer Information
   - Provides details about each requested layer, including successful and failed layers.
   - Failures may occur from WMS (missing map) or WFS (missing data) services.
   - The technical designer can choose to return a single file for all data or individual files per layer, named according to the datasetId in the datacatalogue.

2. Dataset Id
   - The datasetId identifies the dataset in the datacatalogue. External parties are expected to map incoming data using these Ids.
   - Additional dataset details like title and description are not currently included but may be added later.

3. Override Buffer
   - If an override buffer value is applied (e.g., from request configuration), it is displayed in the buffer field of each layer.

4. Object Definitions
   - Includes attribute metadata (attributeName and attributeFriendlyName) as defined by the datacatalogue.
   - Adheres to proposed display order and visibility rules, if specified by the datacatalogue.

5. Objects and Closest Features
   - If objectCount is 0, the system performs a distance analysis to find the closest object.
   - The closest object is extracted and placed in the objects array. If no distance analysis is performed, the value is null. Only execute when setup in dataset of survey template

6. Map Images
   - Map images are GUID-named and included in the ZIP package. The relevant image GUID is referenced in mapImageFile.

7. Error Messages
   - If WMS or WFS services return errors (similar to errors shown in EA tools), they are included in wmsErrorMessage or wfsErrorMessage.

8. Completion Time
   - The created field indicates the datetime when report was completed

## PDF file
A PDF file containing a complete overlap result, including an image that illustrates how the dataset's geometry overlaps with the main geometry.
- Sample: [Sample.pdf](https://github.com/danmarksmiljoeportal/ea-tools/blob/master/12-OverlapSurvey-EN-a541a41d-168a-4efa-bb40-e79424abc339.pdf)

