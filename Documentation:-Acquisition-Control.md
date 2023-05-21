# FastAPI
## Version: 0.1.0

### /api/v1/mri/acquisitioncontrol/start-scan

#### POST
##### Summary:

Start Scan

##### Description:

Receives a job. Create a record id, trigger scan with it and returns it

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/mri/acquisitioncontrol/forward-status

#### POST
##### Summary:

Forward Status

##### Description:

Receives status for a job. Forwards it to the ui and returns ok.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |
