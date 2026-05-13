```mermaid
graph TD
    subgraph External
        OpenClaw["OpenClaw / User"]
    end

    subgraph Rollout System [rollout.py & api_server.py]
        API["FastAPI Proxy Server"]
        Queue[("Output Queue")]
    end

    subgraph Trainer System [trainer.py & scorers.py & data_formatter.py]
        Train["Trainer Loop"]
        Scorer["Scorers"]
        Formatter["Data Formatter"]
    end

    subgraph Tinker Cloud
        TinkerS["Sampling Client<br>(Policy/Teacher)"]
        TinkerT["Training Client<br>(LoRA Updates)"]
    end

    %% Interaction Flow
    OpenClaw -->|1. Chat Request| API
    API -->|2. Forward Prompt| TinkerS
    TinkerS -->|3. Generate Tokens| API
    API -->|4. Stream Response| OpenClaw
    
    %% Data Collection Flow
    API -->|5. Buffer Trajectory| API
    API -->|6. Push Completed Session| Queue
    
    %% Training Flow
    Queue -->|7. Poll Data| Train
    Train -->|8. Evaluate| Scorer
    Scorer -->|9. Scored Samples| Train
    Train -->|10. Convert to Datums| Formatter
    Formatter -->|11. Tinker Datums| Train
    Train -->|12. Gradient Step| TinkerT
    
    %% Synchronization
    TinkerT -.->|13. Update Weights| TinkerS

```