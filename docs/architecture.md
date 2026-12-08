flowchart TB
    repo[OHIF-AI repository]

    repo --> ohif[Viewers/ - OHIF Viewer source]
    repo --> monai[monai-label/ - MONAI Label source]
    repo --> sam2[sam2/ - SAM2 source]
    repo --> sam3[sam3/ - SAM3 source]
    repo --> models[Model checkpoints]

    ohif --> ohif_image[ohif_viewer image]
    monai --> monai_image[monai_server image]
    sam2 --> monai_image
    sam3 --> monai_image
    models --> monai_image

    classDef source fill:#eef4ff,stroke:#2f5da8,color:#17213a
    classDef runtime fill:#eaf7ef,stroke:#2d7a45,color:#17321f
    class ohif,monai,sam2,sam3,models source
    class ohif_image,monai_image runtime

    subgraph docker_runtime
        direction LR
        browser[Browser]

        subgraph compose [Docker Compose network]
            gateway[ohif_viewer<br/>OHIF static application + Nginx<br/>Host ports 1025 and 1026]
            pacs[orthanc<br/>Orthanc PACS / DICOMweb<br/>Host ports 4242 and 8042]
            inference[monai_server<br/>MONAI Label + SAM models<br/>GPU service on port 8002]

            db[(Orthanc database<br/>bind-mounted volume)]
            predictions[(Predictions, image cache,<br/>checkpoints, apps,<br/>MONAI cache)]
            gpu[Host NVIDIA GPU]

            gateway -->|/pacs/* DICOMweb proxy| pacs
            gateway -->|/monai/* inference proxy| inference
            inference -->|DICOMweb reads| pacs
            inference --- gpu
            pacs --- db
            inference --- predictions
        end

        host_vllm[Optional host vLLM<br/>OpenAI-compatible API<br/>host port 8000]
        providers[External VLM providers<br/>Gemini, OpenAI, Anthropic,<br/>Hugging Face]

        browser -->|HTTP 1026| gateway
        inference -->|host.docker.internal:8000| host_vllm
        inference -->|HTTPS APIs| providers

        classDef browser fill:#fff5d6,stroke:#9b6b00,color:#332400
        classDef service fill:#e9f3ff,stroke:#2563a6,color:#13283f
        classDef storage fill:#f1edff,stroke:#6f52a2,color:#251b36
        classDef external fill:#fff0ec,stroke:#b44b32,color:#3a1c15
        class browser browser
        class gateway,pacs,inference service
        class db,predictions,gpu storage
        class host_vllm,providers external
    end