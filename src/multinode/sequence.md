sequenceDiagram
    participant Logmgr
    participant Managerlet
    participant ClusterDB
    participant ClusterCollector
    participant DistributeUtils
    participant Workerlet
    participant NodeDB
    participant NodeCollector

    Note over Logmgr,NodeCollector: Cluster Level Log Collection Process

    Logmgr->>Managerlet: POST /managerlet/tasks
    activate Managerlet
    
    Managerlet->>Managerlet: Validate parameters
    Managerlet->>ClusterDB: Create parent task
    activate ClusterDB
    ClusterDB-->>Managerlet: Task created (parentId)
    deactivate ClusterDB
    
    Managerlet->>ClusterCollector: Submit collection task
    activate ClusterCollector
    
    Managerlet-->>Logmgr: Response with BUILDING state
    deactivate Managerlet

    Note over ClusterCollector,NodeCollector: Distributed Collection Phase
    
    ClusterCollector->>DistributeUtils: Get all node info
    activate DistributeUtils
    DistributeUtils-->>ClusterCollector: Node list
    deactivate DistributeUtils
    
    loop For each node
        ClusterCollector->>Workerlet: POST /workerlet/tasks
        activate Workerlet
        Workerlet->>Workerlet: Validate request
        Workerlet->>NodeDB: Create subtask
        activate NodeDB
        NodeDB-->>Workerlet: Subtask created
        deactivate NodeDB
        Workerlet->>NodeCollector: Submit node collection
        activate NodeCollector
        Workerlet-->>ClusterCollector: Response with BUILDING state
        deactivate Workerlet
        NodeCollector->>NodeCollector: Collect host logs
        NodeCollector->>NodeDB: Update subtask status
        activate NodeDB
        NodeDB-->>NodeCollector: Status updated
        deactivate NodeDB
        deactivate NodeCollector
    end

    Note over ClusterCollector,NodeCollector: Monitoring & Download Phase
    
    loop Monitor all subtasks
        ClusterCollector->>Workerlet: GET /workerlet/tasks/${subTaskId}
        activate Workerlet
        Workerlet->>NodeDB: Query subtask status by ID
        activate NodeDB
        NodeDB-->>Workerlet: Status data
        deactivate NodeDB
        Workerlet-->>ClusterCollector: Status response
        deactivate Workerlet
    end

    loop For each completed subtask
        ClusterCollector->>DistributeUtils: Download logs from node
        activate DistributeUtils
        DistributeUtils->>Workerlet: Fetch log data
        activate Workerlet
        Workerlet-->>DistributeUtils: Log data
        deactivate Workerlet
        DistributeUtils-->>ClusterCollector: Logs downloaded
        deactivate DistributeUtils
        
        ClusterCollector->>Workerlet: DELETE /workerlet/tasks/${subTaskId}
        activate Workerlet
        Workerlet->>NodeDB: Remove subtask by ID
        activate NodeDB
        NodeDB-->>Workerlet: Subtask deleted
        deactivate NodeDB
        Workerlet-->>ClusterCollector: Delete confirmation
        deactivate Workerlet
    end

    ClusterCollector->>ClusterDB: Update parent task status
    activate ClusterDB
    ClusterDB-->>ClusterCollector: Status updated
    deactivate ClusterDB
    deactivate ClusterCollector

    Note over Logmgr,NodeCollector: Final Retrieval & Cleanup
    
    Logmgr->>Managerlet: GET /managerlet/tasks/${parentTaskId}
    activate Managerlet
    Managerlet->>ClusterDB: Query parent task by ID
    activate ClusterDB
    ClusterDB-->>Managerlet: Task status
    deactivate ClusterDB
    Managerlet-->>Logmgr: Status response (COMPLETED)
    deactivate Managerlet

    Logmgr->>Managerlet: Fetch logs from shared mount
    activate Managerlet
    Managerlet-->>Logmgr: Log bundle
    deactivate Managerlet

    Logmgr->>Managerlet: DELETE /managerlet/tasks/${parentTaskId}
    activate Managerlet
    Managerlet->>ClusterDB: Remove parent task by ID
    activate ClusterDB
    ClusterDB-->>Managerlet: Task deleted
    deactivate ClusterDB
    Managerlet-->>Logmgr: Delete confirmation
    deactivate Managerlet
