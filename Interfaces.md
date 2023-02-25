This chapter defines all interfaces of the ScanHub platform to communicate with devices, UI's and databases.

# Scan Control

## Trigger Scan

**Endpoint:** ```POST /start-procedure```

**Payload:**
```
{
   "sequence": { 
      "id": #,
      "parameters": {
         "name": "value",
      },
   },
   "device": {
      "id": "#",
      "command": "start/stop",
      "options": "str",
   },
   "processing": {
      "id": "#",
      "parameters": {
         "name": "value",
      },
   },
}
```

**Response:** ```201``` 
```
CREATED
{
   "planId": "recordId",
}
```


## Start Record

**Endpoint:** ```POST /start-record```

**Payload:**
```
{
  "id": "string",
  "sequence": {
    "id": "string",
    "parameters": {}
  },
  "device": {
    "id": "string"
  },
  "processing": {
    "id": "string",
    "parameters": {}
  }
```

**Response:** ```201 OK```
```
{
"Record ID"
}
```


## Acquisition Status/Progress

**Endpoint:** ```POST /```

**Payload:**
```
{
   "recordId": "#",
   "progress": "value"
}
```

**Response:**
```
200 OK
{
}
```

**Endpoint:** ```GET /```

**Request:**
```
{
   "jobId": "#",
}
```

**Response:**
```
200 OK
{
   "progress": "value",
}
```

## Acquisition Complete

**Endpoint:** ```POST /```

**Payload:**
```
{
   "recordId": "#",
   "upload": {
      "type": "rawData",
      "data": <rawData>
   }
}
```

**Response:**
```
201 CREATED
{
}
```

## Post-Processing

**Endpoint:** ```POST /```

**Payload:**
```
{
   "recordId": "#",
}
```

**Response:**
```
201 CREATED
{
}
```


# Manager

## Workflow Manager

Endpoints:
* ```GET /workflows/list```: returns a list of all workflows
* ```GET /workflows/<workflowID>```: returns a workflow


## Device Manager

**Endpoints**:
* ```GET /list```: returns a list of all devices
* ```GET /<deviceID>```: returns single device


## MRI Sequence Manager

**Endpoints**:
* ```GET /list```: returns list of modifiable sequences (sequence with parameters)
* ```GET /<sequenceID>```: return sequence with ```<sequenceID>``` that may also contain parameters
* ```GET /compile```: Compile sequence (generate .seq file), parameter definition in record as payload
* ```POST /upload```: Upload .seq file with ```compiled=True``` flag


## Exam Manager

**Endpoints**:
* ```GET /exam/<examID>```: return exam with ```<examID>```
* ```GET /procedure/<examID>/procedures```: return procedure with ```<procedureID>```
* ```GET /record/<proceduresID>/records```: return record with ```<recordID>```

* ```GET /exams/<patientID>```: return all exams for a patient with ```<patientID>```
* ```GET /procedures/<examID>```: return all procedures for an exam with ```<examID>```
* ```GET /records/<procedureID>```: return all records for a procedure with ```<procedureID>```

* ```POST /exam```: create a new exam
* ```POST /procedure```: create a new procedure
* ```POST /record```: create a new record

* ```DELETE /exam/<examID>```: delete exam with ```<examID>```
* ```DELETE /procedure/<procedureID>```: delete procedure with ```<procedureID>```
* ```DELETE /record/<recordID>```: delete record with ```<recordID>```

