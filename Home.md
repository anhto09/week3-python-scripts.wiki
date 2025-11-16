flowchart TD

    User[👤 User]

    subgraph Host[🖥️ Docker Host]
        App[🐳 App (Docker Container)]
        Logs[📝 Logs]
        Monitor[📊 Monitoring]
    end

    You[👩‍💻 You]

    User --> App
    App --> Logs
    App --> Monitor
    Monitor --> You

