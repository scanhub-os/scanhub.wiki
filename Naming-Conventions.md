# Docker Container

Docker container names start with a prefix which describes the modality (e.g. mri, meg, eeg, ct, etc.) of the corresponding service/container. If a service is generic and independent of a certain modality, it is designated by the prefix "sh" for ScanHub. 
Database container have another tag "db" which follows the modality prefix.

The prefix section is followed by a meaningful and short container/service name. If a service/container controls other services, it is designated by a "manager" appendix. 

In total there are four requirements: Modality tag, database tag if applicable, name and manager tag if applicable

```<modality>-<db(optional)>-<name>-<manager(optional)>```

### Examples

MRI scanner control container:
```mri-<scan>-manager```

ScanHub device controller:
```sh-<device>-manager```

Database for MRI records:
```mri-db-<records>```

A specific MRI reconstruction:
```mri-<cartesian-reco>```


# Description of Entities

### Exam

Each patient contains a number of exams, which are specific per patient and cannot be shared with other patients. 
An exam contains a number of procedures, which are specific for an exam and is the highest entity organizing acquired data. 

Attributes:
```
id
date
patient_id
description
```

### Procedure

A procedure describes a series of records and defines an entity of the parent exam. When a procedure is started, all records associated are executed.

Attributes:
```
id
date
exam_id
description
modality
```

### Record

Each record specifies a target device, instructions (like a pulse sequence) and an optional post-processing step.

Attributes:
```
date
procedure_id
sequence_id
device_id
postprocess_id (optional)
record_id (only set once the recording is completed)
```