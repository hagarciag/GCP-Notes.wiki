# Selecting Appropriate Storage Technologies

## Stages of data lifecycle: ingestion, storage, process and analyze, and explore and visualize.

## Technical Aspects of Data:
### Volume
| **Cloud Storage** | **Cloud BigTable** |
| -- | -- |
| Individual element in cloud storage up to _5 TB_.<br/> No limit in read or write operations. | Store up to 8 TB per node when using HDD (hard disk drives).<br/>It can store up to 2.5 TB per node when using SSD.<br/>*  Each bigtable instance can have up to 1000 tables. |


, Velocity, Variation, Access, and Security.

Limits

Cloud Storage, are designed to store large volumes of data, including petabyte scales,
whereas others are limited to smaller volumes.
BigQuery, the managed data warehouse and analytics database.
Cloud Bigtable, which is used for telemetry data and large-volume analytics applications.







<table cellspacing="0" cellpadding="0">
  <caption>This is a table caption</caption>
  <thead>
    <tr>
      <th>Table Header 1</th><th>Table Header 2</th><th>Table Header 3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Division 1</td><td>Division 2</td><td>Division 3</td>
    </tr>
    <tr class="even">
      <td>Division 1</td><td>Division 2</td><td>Division 3</td>
    </tr>
    <tr>
      <td>Division 1</td><td>Division 2</td><td>Division 3</td>
    </tr>
    <tr>
      <td colspan="3">A row with a cell spanning all 3 columns</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>Table Footer 1</th><th>Table Footer 2</th><th>Table Footer 3</th>
    </tr>
  </tfoot>
</table>






Chapter 1 Selecting Appropriate Storage Technologies 1
From Business Requirements to Storage Systems 2
Ingest 3
Store 5
Process and Analyze 6
Explore and Visualize 8
Technical Aspects of Data: Volume, Velocity, Variation,
Access, and Security 8
Volume 8
Velocity 9
Variation in Structure 10
Data Access Patterns 11
Security Requirements 12
Types of Structure: Structured, Semi-Structured, and
Unstructured 12
Structured: Transactional vs. Analytical 13
Semi-Structured: Fully Indexed vs. Row Key Access 13
Unstructured Data 15
Google’s Storage Decision Tree 16
Schema Design Considerations 16
Relational Database Design 17
NoSQL Database Design 20
Exam Essentials 23
Review Questions 24
Chapter 2 Building and Operationalizing Storage Systems 29
Cloud SQL 30
Configuring Cloud SQL 31
Improving Read Performance with Read Replicas 33
Importing and Exporting Data 33
Cloud Spanner 34
Configuring Cloud Spanner 34
Replication in Cloud Spanner 35
Database Design Considerations 36
Importing and Exporting Data 36

xvi Contents

Cloud Bigtable 37
Configuring Bigtable 37
Database Design Considerations 38
Importing and Exporting 39
Cloud Firestore 39
Cloud Firestore Data Model 40
Indexing and Querying 41
Importing and Exporting 42
BigQuery 42
BigQuery Datasets 43
Loading and Exporting Data 44
Clustering, Partitioning, and Sharding Tables 45
Streaming Inserts 46
Monitoring and Logging in BigQuery 46
BigQuery Cost Considerations 47
Tips for Optimizing BigQuery 47
Cloud Memorystore 48
Cloud Storage 50
Organizing Objects in a Namespace 50
Storage Tiers 51
Cloud Storage Use Cases 52
Data Retention and Lifecycle Management 52
Unmanaged Databases 53
Exam Essentials 54
Review Questions 56
Chapter 3 Designing Data Pipelines 61
Overview of Data Pipelines 62
Data Pipeline Stages 63
Types of Data Pipelines 66
GCP Pipeline Components 73
Cloud Pub/Sub 74
Cloud Dataflow 76
Cloud Dataproc 79
Cloud Composer 82
Migrating Hadoop and Spark to GCP 82
Exam Essentials 83
Review Questions