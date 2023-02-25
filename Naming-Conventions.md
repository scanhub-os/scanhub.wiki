# Docker Container

**Format**

_modality_-_type_-_name_

Modality and types are defined below, the name should be meaningful and short

**Modalities**
* mri
* meg
* ct
* ...

If the the container is generic, we use the acronym _sh_ for ScanHub.

**Types**
* srvc: Services are defined as a small functional unit of ScanHub
* mngr: Managers are core-services of ScanHub and control/observe services
* db: Database 


# Data Description

### Exam

Each patient contains a number of exams, which are specific per patient and cannot be shared with other patients. 
An exam contains a number of procedures, which are specific for an exam and is the highest entity organizing acquired data. 

Attributes:
- id
- date
- patient_id
- description

### Procedure

A procedure describes a series of records and defines an entity of the parent exam. When a procedure is started, all records associated are executed.

Attributes:
- id
- date
- exam_id
- description
- modality

### Record

Each record specifies a target device, instructions (like a pulse sequence) and an optional post-processing step.

Attributes:
- date
- procedure_id
- sequence_id
- device_id
- postprocess_id (optional)
- record_id (only set once recorded)
