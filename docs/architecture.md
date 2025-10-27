```mermaid
flowchart TD
 subgraph GPUServer["GPU server Hetzner"]
    direction LR
        S3_Backup["S3 API Backup"]
        VLLM_Embed["VLLM embedding<br>Apache-2.0 license"]
        ComyUI["ComyUI images<br>GPL-3.0 license"]
        Whisper["Whisper STT<br>MIT"]
        Piper["Piper TTS<br>MIT"]
  end
 subgraph RAG["RAG"]
    direction TB
        DoclingTika["Docling/Tika<br>Apache-2.0 license"]
        TextExtraction["Text-extraction"]
        Embedding["Embedding"]
        Qdrant["Qdrant<br>Apache-2.0 license"]
  end
 subgraph LocalLLM["LLM lokal GPU"]
        VLLM_Mistral["vLLM Mistral 3.2 - 24b"]
  end
 subgraph AIPlatform["AI Platform core"]
        OpenWebUI_F["OpenWebUI FRONTEND Svelte<br>Source Available"]
        OpenWebUI_B["OpenWebUI BACKEND FastAPI<br>Source Available"]
        Postgres["Postgres"]
        S3_Data["S3 API Data storage"]
        RAG
        LocalLLM
        LiteLLM_Komp["LiteLLM **MIT**<br>- enterprise komponent<br>anvendes ikke"]
  end
 subgraph OptionalProviders["LLM Optional other providers"]
        direction TB
        LLM_Azure(["Azure"])
        LLM_VLLM["VLLM Henzner"]
        OtherProvider(["Other model provider"])
  end
 subgraph SSO["SSO"]
        SSO_OIDC["OIDC<br>B2C"]
  end
    DoclingTika <--> TextExtraction
    TextExtraction <--> Embedding
    Embedding <--> Qdrant
    OpenWebUI_F <-- Token --> OpenWebUI_B
    OpenWebUI_B --> LiteLLM_Komp & Postgres & RAG
    LLM_VLLM --> OtherProvider
    OtherProvider --> LLM_Azure
    LiteLLM_Komp --> VLLM_Mistral

    Postgres@{ shape: cyl}
     S3_Backup:::ORANGE
     VLLM_Embed:::ORANGE
     ComyUI:::ORANGE
     Whisper:::ORANGE
     Piper:::ORANGE
     DoclingTika:::YRAG
     TextExtraction:::YRAG
     Embedding:::YRAG
     Qdrant:::YRAG
     OpenWebUI_F:::RED
     OpenWebUI_B:::RED
     Postgres:::GRAY
     S3_Data:::LVL
     LiteLLM_Komp:::ORANGE
     LLM_Azure:::Ash
     LLM_VLLM:::Ash
     OtherProvider:::Ash
     SSO_OIDC:::SGRON
    classDef RED fill:#ffe6e6, stroke:#cc0000, stroke-width:2px
    classDef ORANGE fill:#fff2e6, stroke:#ff9900, stroke-width:2px
    classDef YRAG fill:#fffacd, stroke:#cc9900, stroke-width:2px 
    classDef GRAY fill:#e0e0e0, stroke:#666666, stroke-width:2px 
    classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
    classDef LVL fill:#f5e6ff, stroke:#9933cc, stroke-width:2px
    classDef SGRON fill:#e6ffe6, stroke:#006600, stroke-width:2px
    style RAG fill:#FFFFFF,stroke:#757575
    style LocalLLM fill:LightGrey,stroke:#FFFFFF
    style SSO fill:#C8E6C9
    style GPUServer fill:#FFE0B2
    style AIPlatform fill:LightBlue
    style OptionalProviders fill:#FFFFFF
    style VLLM_Mistral fill:#FFFFFF




``` 
