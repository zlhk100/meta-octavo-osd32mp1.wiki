```mermaid
graph LR
    subgraph Secure Device Manufacturing
        A[Manufacturing Process] --> B(Inventory Service)
        B --> C[Secure Device]
        C -- EK & Credentials --> B
    end

    subgraph Supply Chain
        B --> D[Distributor]
        D --> E[Reseller]
        E --> F[End User]
    end

    subgraph Security Operations
        B --> G[Remote Attestation Service]
        B --> H[Secure Communication Channel]
        F --> G
        F --> H
    end

    subgraph External Systems
        B --> I[Certificate Authority]
        B --> J[Auditing System]
    end

    style B fill:#ccf,stroke:#888,stroke-width:2px

    classDef manufacturing fill:#eef,stroke:#888
    class A,C manufacturing

    classDef supplychain fill:#f8f8f8,stroke:#888
    class D,E,F supplychain

    classDef securityops fill:#f0fff0,stroke:#888
    class G,H securityops

    classDef external fill:#fff0f0,stroke:#888
    class I,J external

    linkStyle 0,2 stroke:#00f,stroke-width:2px
    linkStyle 3,4,5 stroke:#080
    linkStyle 6,7 stroke:#a00
    linkStyle 8,9 stroke:#808

    click B href "Inventory Service Details" "Inventory Service Details"

    %% EK provisioning  <-- Comments moved to separate lines
    %% Device movement
    %% Security operations
    %% External systems
