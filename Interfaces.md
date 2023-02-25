This chapter defines all interfaces of the ScanHub platform to communicate with devices, UI's and databases.

## 1. Scan Control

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

**Response:** 
```
201 CREATED
{
   "planId": "recordId",
}
```


## 2. Acquisition Control

**Endpoint:** ```POST /```

**Payload:**
```
{
   "id": "#",
   "command": "start/stop"
}
```

**Response:**
```
200 OK
{
}
```


## 3. Acquisition Status/Progress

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

## 4. Acquisition Complete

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

## 5. Post-Processing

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