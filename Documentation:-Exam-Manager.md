# Exam Manager
## Version: 0.1.0

### /api/v1/exam/

#### POST
##### Summary:

Exam Create

##### Description:

Create exam endpoint.

Parameters
----------
payload
    Exam pydantic input model.

Returns
-------
    Exam pydantic output moddel.

Raises
------
HTTPException
    404: Creation unsuccessful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/{exam_id}

#### GET
##### Summary:

Exam Get

##### Description:

Get exam endpoint.

Parameters
----------
exam_id
    Id of requested exam entry

Returns
-------
    Exam pydantic output model.

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| exam_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### PUT
##### Summary:

Exam Update

##### Description:

Update exam.

Parameters
----------
exam_id
    Id of the exam to be updated
payload
    Exam pydantic input model

Returns
-------
    Exam pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| exam_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Exam Delete

##### Description:

Delete exam by id.

Parameters
----------
exam_id
    Id of the exam to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| exam_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/all/{patient_id}

#### GET
##### Summary:

Exam Get All

##### Description:

Get all exams of a patient endpoint.

Parameters
----------
patient_id
    Id of parent

Returns
-------
    List of exam pydantic output models

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| patient_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/procedure

#### POST
##### Summary:

Procedure Create

##### Description:

Procedure post endpoint.

Parameters
----------
payload
    Pydantic input model

Returns
-------
    Pydantic output model

Raises
------
HTTPException
    404: Creation not succesful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/procedure/{procedure_id}

#### GET
##### Summary:

Procedure Get

##### Description:

Procedure get endpoint.

Parameters
----------
procedure_id
    Id of entry to return

Returns
-------
    Pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| procedure_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### PUT
##### Summary:

Proceedure Update

##### Description:

Update procedure endpoint.

Parameters
----------
procedure_id
    Id of procedure to be updated
payload
    Pydantic input model

Returns
-------
    Pydantic output model

Raises
------
HTTPException
    404: Entry not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| procedure_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Procedure Delete

##### Description:

Delete procedure endpoint.

Parameters
----------
procedure_id
    Id of entry to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| procedure_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/procedure/all/{exam_id}

#### GET
##### Summary:

Procedure Get All

##### Description:

Get all procedures of a parent endpoint.

Parameters
----------
exam_id
    Id of the parent object

Returns
-------
    List of pydantic output models

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| exam_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/job

#### POST
##### Summary:

Job Create

##### Description:

Create new job endpoint.

Parameters
----------
payload
    Job pydantic input model

Returns
-------
    Job pydantic output model

Raises
------
HTTPException
    404: Creation unsuccessful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/job/{job_id}

#### GET
##### Summary:

Job Get

##### Description:

Get job endpoint.

Parameters
----------
job_id
    Id of the job to be returned

Returns
-------
    Job pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| job_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### PUT
##### Summary:

Job Update

##### Description:

Update job endpoint.

Parameters
----------
job_id
    Id of the job to be updated
payload
    Job pydantic indput model

Returns
-------
    Job pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| job_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Job Delete

##### Description:

Delete job endpoint.

Parameters
----------
job_id
    Id of the job to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| job_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/job/all/{procedure_id}

#### GET
##### Summary:

Job Get All

##### Description:

Get all jobs of a procedure endpoint.

Parameters
----------
procedure_id
    Id of parent procedure

Returns
-------
    List of job pydantic output model

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| procedure_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/record

#### POST
##### Summary:

Record Create

##### Description:

Create record endpoint.

Parameters
----------
payload
    Record pydantic input model

Returns
-------
    Record pydantic output model

Raises
------
HTTPException
    404: Creation unsuccessful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/record/{record_id}

#### GET
##### Summary:

Record Get

##### Description:

Get single record endpoint.

Parameters
----------
record_id
    Id of the record to return

Returns
-------
    Record pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| record_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Record Delete

##### Description:

Delete record endpoint.

Parameters
----------
record_id
    Id of the record to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| record_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/record/all/{job_id}

#### GET
##### Summary:

Record Get All

##### Description:

Get all records of a job endpoint.

Parameters
----------
job_id
    Id of parental job

Returns
-------
    List of record pydantic output model

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| job_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/exam/health/readiness

#### GET
##### Summary:

Readiness

##### Description:

Readiness health endpoint.

Returns
-------
    Status dictionary

Raises
------
HTTPException
    500: Any of the exam-tree tables does not exist

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |



***


# Workflow Manager
## Version: 0.1.0

### /api/v1/workflow/

#### GET
##### Summary:

Get Workflow List

##### Description:

Get all workflows endpoint.

Returns
-------
    List of workflow pydantic output models, might be empty

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |

#### POST
##### Summary:

Create Workflow

##### Description:

Create new workflow endpoint.

Parameters
----------
payload
    Workflow pydantic base model

Returns
-------
    Workflow pydantic output model

Raises
------
HTTPException
    404: Creation unsuccessful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/workflow/{workflow_id}

#### GET
##### Summary:

Get Workflow

##### Description:

Get workflow endpoint.

Parameters
----------
workflow_id
    Id of the workflow object to be returned

Returns
-------
    Workflow pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| workflow_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Delete Workflow

##### Description:

Delete workflow endpoint.

Parameters
----------
workflow_id
    Id of workflow to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| workflow_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |

### /api/v1/workflow/{workflow_id}/

#### PUT
##### Summary:

Update Workflow

##### Description:

Update existing workflow endpoint.

Parameters
----------
workflow_id
    Id of the workflow to be updated
payload
    Data to be updated, workflow pydantic base model

Returns
-------
    Workflow pydantic output model.

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| workflow_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

### /api/v1/workflow/health/readiness

#### GET
##### Summary:

Readiness

##### Description:

Readiness health endpoint.

Inspects sqlalchemy engine and check if workflow table exists.

Returns
-------
    Status docstring

Raises
------
HTTPException
    500: Workflow table does not exist

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |



***



# Device Manager
## Version: 0.1.0

### /api/v1/device/health/readiness

#### GET
##### Summary:

Readiness

##### Description:

Readiness health endpoint.

Inspects sqlalchemy engine and check if workflow table exists.

Returns
-------
    Status docstring

Raises
------
HTTPException
    500: Workflow table not found

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |

### /api/v1/device/

#### GET
##### Summary:

Get Devices

##### Description:

Get all devices endpoint.

Returns
-------
    List of device pydantic output models

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |

#### POST
##### Summary:

Create Device

##### Description:

Create new device endpoint.

Parameters
----------
payload
    Device pydantic base model

Returns
-------
    Device pydantic output model

Raises
------
HTTPException
    404: Creation unsuccessful

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Successful Response |
| 422 | Validation Error |

### /api/v1/device/{device_id}

#### GET
##### Summary:

Get Device

##### Description:

Get device endpoint.

Parameters
----------
device_id
    Id of requested device

Returns
-------
    Device pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| device_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### PUT
##### Summary:

Update Device

##### Description:

Update device endpoint.

Parameters
----------
device_id
    Id of device to be updated
payload
    New device pydantic base model, contains new data

Returns
-------
    Updated device pydantic output model

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| device_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Successful Response |
| 422 | Validation Error |

#### DELETE
##### Summary:

Delete Device

##### Description:

Delete device endpoint.

Parameters
----------
id
    Id of device to be deleted

Raises
------
HTTPException
    404: Not found

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| device_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | Successful Response |
| 422 | Validation Error |
