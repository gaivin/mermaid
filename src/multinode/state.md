---
config:
  layout: dagre
  theme: redux
---
stateDiagram
  direction TB
  state cluster {
    direction TB
    [*] --> Building_Cluster:POST /managerlet/tasks
    Building_Cluster --> COMPLETED_Cluster:All nodes COMPLETED
    Building_Cluster --> FAILED_Cluster:All nodes FAILED
    Building_Cluster --> Partial_Failed:Some COMPLETED, some FAILED
    COMPLETED_Cluster --> DELETING_Cluster:DELETE received
    FAILED_Cluster --> DELETING_Cluster:DELETE received
    Partial_Failed --> DELETING_Cluster:DELETE received
    DELETING_Cluster --> DELETED_Cluster:All cleanup done
    DELETED_Cluster --> [*]
[*]    Building_Cluster
    COMPLETED_Cluster
    FAILED_Cluster
    Partial_Failed
    DELETING_Cluster
    DELETED_Cluster
[*]  }
  state node {
    direction TB
    [*] --> Building_Node:POST /workerlet/tasks from managerlet
    Building_Node --> COMPLETED_Node:Log collection successful
    Building_Node --> FAILED_Node:Log collection failed
    COMPLETED_Node --> DELETING_Node:DELETE received from managerlet
    FAILED_Node --> DELETING_Node:DELETE received from managerlet
    DELETING_Node --> DELETED_Node:Local cleanup done
    DELETED_Node --> [*]
[*]    Building_Node
    COMPLETED_Node
    FAILED_Node
    DELETING_Node
    DELETED_Node
[*]  }
  Building_Cluster --> Building_Node:Forks subtasks to all worker
  COMPLETED_Node --> Building_Cluster:Node status update
  FAILED_Node --> Building_Cluster:Node status update
  cluster:Cluster Level (Manager)
  Building_Cluster:BUILDING
  COMPLETED_Cluster:COMPLETED
  FAILED_Cluster:FAILED
  Partial_Failed:PARTIAL_FAILED
  DELETING_Cluster:DELETING
  DELETED_Cluster:DELETED
  node:Node Level (Worker)
  Building_Node:BUILDING
  COMPLETED_Node:COMPLETED
  FAILED_Node:FAILED
  DELETING_Node:DELETING
  DELETED_Node:DELETED
  style Building_Cluster,Building_Node fill:#BBDEFB
  style COMPLETED_Cluster,COMPLETED_Node fill:#C8E6C9
  style FAILED_Cluster,FAILED_Node fill:#FF6D00
  style Partial_Failed fill:#FFD600
  style DELETING_Cluster,DELETING_Node fill:#E1BEE7
  style DELETED_Cluster,DELETED_Node fill:#AA00FF
