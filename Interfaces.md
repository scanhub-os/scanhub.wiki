# 1. Scanner Control

Endpoint: ```POST /```

Payload:
```
{
"seq": { 
> "id": "#"
  "parameters": {
   "name": "value"
  }
 }
 "device": {
  "id": "#"
  "command": "start/stop"
  "options": "str"
 }
 "processing": {
  "id": "#"
  "parameters": {
   "name": "value"
  }
 }
}
```
Response: 
```
201 OK
{
 "planId": "recordId"
}
```


### 2. Post Job Return
From scanner control to scanhub-ui
```
code: #
```

### 3. Post Acquisition
From scanner control to acquisition control
```
id: #
command: start/stop
```

### 4. 