S3
* Blob Storage
* Max size is 5 TB and one single object can be 500 GB
* Single upload size is 100 MB
* Suggested to do partitioned upload for bigger files
* Supports encryption at REST
* Supports single page application hosting
* works inherently with existing AWS services and provides data lake capabilities for services like athena, quicksight, redshift
* works with services like kinesis
* provides life cycle management for not deleting the objects
* Provides MFA authentication for some operations 
* Single object operations are atomic

Storage Classes 
 - Standard
 - intelligent tiering
 - Standard IA
 - Infrequent Access IA
 - One Zone Infrequent Access
 - 
Glacier
* Archival service
* Is integrated into S3 for lifecycle management
* Works like a vault
* Is Immutable. Cannot be updated, can only be added or deleted
* It is slow compared to S3
EBS
* Does notsupport Multi availability zone
* Similar to the hard disk storage
* Has snapshot feature which helps in taking backups and restored across availability
