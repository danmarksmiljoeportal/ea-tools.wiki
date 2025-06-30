# Overview

This API provides capabilities for `surveying` the environmental impacts of a planned `survey` within a defined geographical area.

- Perform a `survey` using a specific `survey template`
- Get detailed `observations` (objects) about what environmental data the planned `survey` overlaps
- Create a PDF report with all detailed findings from the `survey`.

Given a `geometry` (polygon) and a specific `survey template` the API will perform a `survey` of existing, relevant `observations` the `geometry` overlaps and return all the specific `observation` (object).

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
| UDV | https://log-in.test.miljoeportal.dk | https://eatools.udv.miljoeportal.dk/publicanalyze/ | https://eatools.udv.miljoeportal.dk/publicanalyze/swagger/index.html | Internal development environment |
| TEST | https://log-in.test.miljoeportal.dk | https://eatools.test.miljoeportal.dk/publicanalyze/ | https://eatools.test.miljoeportal.dk/publicanalyze/swagger/index.html | Internal test environment |
| DEMO | https://log-in.test.miljoeportal.dk | https://eatools.demo.miljoeportal.dk/publicanalyze/ | https://eatools.demo.miljoeportal.dk/publicanalyze/swagger/index.html | External test environment. E.g. for operators to test integrations. |
| PROD | https://log-in.miljoeportal.dk | https://eatools.miljoeportal.dk/publicanalyze/ | https://eatools.miljoeportal.dk/publicanalyze/swagger/index.html | Used for production |

# Use Cases

## Survey a Survey in a specific geographic location

As a caller I know the `survey template` and `geometry` of my `survey` and I want to `survey` what the environmental impact of that `survey` is, in a specific geographic location.

[![](https://mermaid.ink/img/pako:eNplkc1uwjAQhF_F8rWBlKQNkAMVUqDtARXBrcrFxJvEamK7_kFKEe9eOyn0EJ-8883MYfeCC0EBp1jDtwVeQMZIpUibc-QesUZw255ADbMkyrCCScIN2kaIaLQ5Zm9jlg0w2-17A1rv3wfTNpqsVg8Op-jjDKoh8gBSKDPQrMcTTw-gbWNQw_jXwBohJLLcsAYpILQb9f0levgy6utAh1wMMnA6Sr-Cj_qGUfSHyZzjALegWsKo29XFe3Jsamghx6n7UiiJz-JgQC1TSqh1YYTS3lGSRkPOr67G7_TY8QKnRlkIsBK2qnHaOwJsJSXmdoS76pb6KcT_DJS55t1wuf6At-SmJ3djIwgFN16w6aQ3V0wbZy4EL1nldasaJ9fGSJ2GocfTipnanqaFaEPNaO3uWp-XSZhEyYJEMSTzmDzHMS1Os-WijJ5mJZ0_ziKCr9frL7Ryu40?type=png)](https://mermaid.live/edit#pako:eNplkc1uwjAQhF_F8rWBlKQNkAMVUqDtARXBrcrFxJvEamK7_kFKEe9eOyn0EJ-8883MYfeCC0EBp1jDtwVeQMZIpUibc-QesUZw255ADbMkyrCCScIN2kaIaLQ5Zm9jlg0w2-17A1rv3wfTNpqsVg8Op-jjDKoh8gBSKDPQrMcTTw-gbWNQw_jXwBohJLLcsAYpILQb9f0levgy6utAh1wMMnA6Sr-Cj_qGUfSHyZzjALegWsKo29XFe3Jsamghx6n7UiiJz-JgQC1TSqh1YYTS3lGSRkPOr67G7_TY8QKnRlkIsBK2qnHaOwJsJSXmdoS76pb6KcT_DJS55t1wuf6At-SmJ3djIwgFN16w6aQ3V0wbZy4EL1nldasaJ9fGSJ2GocfTipnanqaFaEPNaO3uWp-XSZhEyYJEMSTzmDzHMS1Os-WijJ5mJZ0_ziKCr9frL7Ryu40)

# Project Types and Survey Templates

The following table defines which external identifier to use for a specific `Project Type`. This is the identifier to use in the api call to perform a `survey`.

| Project Type              | Template External Identifier |
|---------------------------|------------------------------|
| Kabelanlæg på land        |                              | 
| Søkabel                   |                              |
| Luftledning               |                              |
| Rørledning                |                              |
| Stationsanlæg (el og gas) |                              |
| Skovrejsning              |                              |
| Fældning af skov          |                              |
| Hydrologiprojekter        |                              |
| Lavbundsprojekter         |                              |
| Demontering/nedrivning    |                              |
| Andet                     |                              |

# Public Analyze API – Tilgængelige metoder

## Account

### `GET /account/claims`
Returnerer claims (roller/identitet) for den aktuelle bruger.

- **Authentication:** Påkrævet
- **Response:** Liste af brugerens claims (`claimType`, `value`, osv.)

---

## Survey – Opret overlaprapporter

### `POST /survey/template/{id}/create-overlap-report`
Starter generering af overlaprapport på baggrund af en eksisterende skabelon.

- **Path-param:** `id` (template ID eller externalRef)
- **Body (JSON):**
  - `geometry`: WKT-geometri (POLYGON, MULTIPOLYGON, LINESTRING, POINT)
  - `buffer`: Bufferafstand (meter)
  - `title`, `comment`, `name`
  - `outputFormat`: 0–3 (se nedenfor)
  - `language`: `"da"` eller `"en"`
- **Response:** Rapport ID (UUID)

---

### `POST /survey/template/{id}/create-overlap-report-with-shape-file`
Samme som ovenstående, men med shapefil upload (form-data).

- **Form fields:**
  - `shapeFile`: ZIP eller SHP
  - `Buffer`, `Title`, `Comment`, `Name`
  - `OutputFormat`, `Language`
- **Response:** Rapport ID (UUID)

---

## Survey – Hent status og output

### `GET /survey/template/overlap-report/{id}/get-status`
Returnerer status for tidligere oprettet rapport.

- **Path-param:** Rapport ID
- **Statuskoder:**
  - `0`: Afventer
  - `1`: I gang
  - `2`: Klar
  - `3`: Fejlet

---

### `GET /survey/template/overlap-report/{id}/get-output`
Henter færdig rapport og returnerer download-URL.

- **Path-param:** Rapport ID
- **Response:**
  - `downloadUrl`: Link til ZIP/PDF
  - `outputFormat`: 0–3

---

## Survey Templates

### `GET /survey/template/get-list`
Returnerer en pagineret liste over tilgængelige skabeloner.

- **Query-parametre:**
  - `Skip`, `Take`, `SortField`, `SortOrder`

---

### `GET /survey/template/{id}/get-detail`
Returnerer detaljer for en enkelt skabelon.

- **Path-param:** Template ID eller externalRef
- **Response:** Metadata + geometrier + datasæt

---

## Outputformater (`outputFormat`)
- `0`: **Report** – PDF
- `1`: **Data** – ZIP med JSON
- `2`: **ReportAndData** – ZIP med PDF + data
- `3`: **ShapeFile** – ZIP med shapefiler og overlapresultater

---

# Errors 

The API follows standard conventions for setting HTTP codes according to result.

In general, there are three status code ranges you can expect:
- `2xx` status means success
- `4xx` errors relate to the provided information. E.g. lack of access (roles) or bad data.
- `5xx` errors are typically internal server errors. Something that causes a transaction to fail.

# Defined Concepts

**`Buffer`** padding that is added to a `Geometry` when the `Survey` is performed to ensure that adjacent `observations` are included in the result of the `survey`.

**`Geometry`** a geographically bound polygon defining the geographic area affected by the planned `survey`. `Geometry` is specified as geoJSON in the API.

**`Observation`** the data relating to an overlap between the supplied geometry and an `observation` (object) on a specific layer. Observations are only identified for layers exposed as WFS service, where the data on the layer is described as geometry with describing attributes.

**`Project`** the activity the caller wants to perform a `survey` for.

**`Project Type`** categorizes the `project` the caller wants to perform a `survey` for. This is a predefined list of specific types, and each type maps to a specific `survey template` that is used to perform the `survey` with.

**`Survey`** the process of finding overlaps between the supplied geometry and a list of one or more predefined layers as defined by the `survey template` being used.

**`Survey Template`** a template for how to perform a `survey` that defines the specific parameters for the `survey` including the list of predefined layers, how much buffer (padding) to add to the supplied geometry, etc.

**`Survey Template Id`** the id of the `survey template` to use to perform the `survey`.

# Overlap report output
## Request of API
Endpoint: https//b0907-<env>-publicanalyze-app.azurewebsites.net/Survey/Template/overlap-report/{id}/get-output
- {id}: A reference to the request that was made. 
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
         "observationDefinition": [                   // Attribute details of feature which get from GeoServer in the layer.
            {
               "attributeName": "<string>",
               "attributeFriendlyName": "<string>"
               "attributeDataType": "<string>"
            }
         ],
         "observationCount": "[int]",                 // Number of observations within the analysis area.
         "observations": [{ ... }],                   // Overlap observations with attributes, ordered as specified in `observationDefinition`.
         "closestObservationDistanceInMeter": "[int]", // Distance to the closest observation if no overlaps are found; otherwise `null`. Only execute when setup in dataset of survey template
         "mapImageFile": "[image]",              // File name for the map image of the layer.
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

4. Observation Definitions
   - Includes attribute metadata (attributeName and attributeFriendlyName) as defined by the datacatalogue.
   - Adheres to proposed display order and visibility rules, if specified by the datacatalogue.

5. Observations and Closest Features
   - If observationCount is 0, the system performs a distance analysis to find the closest observation.
   - The closest observation is extracted and placed in the observations array. If no distance analysis is performed, the value is null. Only execute when setup in dataset of survey template

6. Map Images
   - Map images are GUID-named and included in the ZIP package. The relevant image GUID is referenced in mapImageFile.

7. Error Messages
   - If WMS or WFS services return errors (similar to errors shown in EA tools), they are included in wmsErrorMessage or wfsErrorMessage.

8. Completion Time
   - The created field indicates the datetime when report was completed

## PDF file
A PDF file containing a complete overlap result, including an image that illustrates how the dataset's geometry overlaps with the main geometry.
- Sample: [Sample.pdf](https://github.com/danmarksmiljoeportal/ea-tools/blob/master/12-OverlapSurvey-EN-a541a41d-168a-4efa-bb40-e79424abc339.pdf)