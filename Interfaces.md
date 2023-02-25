## 1. Scanner Control

**Endpoint:** ```POST /```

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
201 OK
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
201 OK
{
}
```


## 3. Acquisition Status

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
201 OK
{
}
```

## 4. Scan Progress

**Endpoint:** ```POST /```

**Payload:**
```
{
   "jobId": "#",
   "progress": "value"
}
```

**Response:**
```
201 OK
{
}
```

## 5. Acquisition Complete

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
201 OK
{
}
```

## 6. Post-Processing

**Endpoint:** ```POST /```

**Payload:**
```
{
   "recordId": "#",
}
```

**Response:**
```
201 OK
{
}
```