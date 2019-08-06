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
Standard
- Used for high availability and high performance and throughput
- faster retrieval always available
- used for content delivery, gaming and mobile application and big data analytics

Intelligent Tiering
- This is used when we aren't sure about the access patterns of the objects
- Any object which isn't used in 30 days will be moved to infrequent access
- if the object in infrequent tier is accessed then it is moved to frequent access tier
- no charges for access tier changes
- no latency for in frequent access
- small fee for access monitoring
Standard IA
- 
Infrequent Access IA
One Zone Infrequent Access
Glacier
Glacier Deep Archive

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
