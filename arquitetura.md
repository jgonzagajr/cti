# Arquitetura do Sistema CTI

## Visão Geral da Arquitetura

```mermaid
graph TD
    %% Fontes Externas e Coleta
    Feeds[🌐 Feeds OSINT / Gov] -->|1. Ingestão Massiva Bruta| MISP
    Axur[🛡️ Plataforma Axur] -->|API: Alertas de Fraude| MISP
    Axur -->|API: Credenciais Vazadas| OpenCTI

    %% Camada de Borda (MISP)
    subgraph Camada_Borda [CAMADA DE BORDA & FILTRAGEM]
        MISP[📥 MISP TIP<br/>'Gateway Frontal']
        WL[📋 Warning Lists / ranges TRT5] -.->|Filtro Anti-Falso Positivo| MISP
    end

    %% Camada de Mensageria e Conectividade
    subgraph Camada_Conectividade [MENSAGERIA & TRADUÇÃO]
        Conn[⚙️ OpenCTI MISP Connector]
        RMQ[🐇 Fila RabbitMQ]
        MISP -->|2. Envio de Eventos| Conn
        Conn -->|Tradução para STIX 2.1| RMQ
    end

    %% Camada Analítica Central (OpenCTI)
    subgraph Camada_Analitica [O CÉREBRO ANALÍTICO CENTRAL]
        OpenCTI[🧠 OpenCTI Platform<br/>'Grafo de Conhecimento']
        RMQ -->|3. Povoamento do Grafo| OpenCTI
        MITRE[🗺️ Mapeamento MITRE ATT&CK] <--> OpenCTI
    end

    %% Camada de Execução e Perímetro (Defesa)
    subgraph Camada_Defesa [CAMADA DE EXECUÇÃO & TELEMETRIA]
        CP[🧱 Firewall Check Point]
        Trend[🔍 Trend Micro XDR / Vision One]
        ELK[📊 SIEM / ELK Stack]
    end

    %% Fluxos de Automação e Feedback Loop
    MISP -->|4. Exportação de Listas CSV/Pull| CP
    CP -->|5. Logs de Bloqueio em Tempo Real| ELK
    Trend -->|Alertas de Endpoint / E-mail| ELK
    ELK -->|6. Enriquecimento Contínuo: Sightings| OpenCTI
    OpenCTI -.->|7. Atualização de Fidelidade| MISP

    %% Customização de Estilos Visuais
    style MISP fill:#1f4e79,stroke:#fff,stroke-width:2px,color:#fff
    style OpenCTI fill:#2e7d32,stroke:#fff,stroke-width:2px,color:#fff
    style CP fill:#c62828,stroke:#fff,stroke-width:1px,color:#fff
    style Trend fill:#ef6c00,stroke:#fff,stroke-width:1px,color:#fff
    style ELK fill:#555,stroke:#fff,stroke-width:1px,color:#fff
    style RMQ fill:#7b1fa2,stroke:#fff,stroke-width:1px,color:#fff
```

## Componentes Principais

### 1. Camada de Borda & Filtragem
- **MISP TIP**: Gateway frontal para ingestão massiva de dados OSINT
- **Warning Lists**: Filtros anti-falso positivo e ranges autorizados

### 2. Mensageria & Tradução
- **OpenCTI MISP Connector**: Tradução de eventos para padrão STIX 2.1
- **RabbitMQ**: Fila de mensagens para processamento assíncrono

### 3. Cérebro Analítico Central
- **OpenCTI Platform**: Grafo de conhecimento centralizado
- **MITRE ATT&CK**: Mapeamento de técnicas e táticas

### 4. Camada de Execução & Telemetria
- **Check Point Firewall**: Bloqueio e aplicação de políticas
- **Trend Micro XDR/Vision One**: Detecção de endpoints
- **SIEM / ELK Stack**: Agregação e análise de logs

## Fluxo de Dados

1. **Ingestão**: Feeds OSINT e APIs externas alimentam o MISP
2. **Filtragem**: Warning Lists eliminam falsos positivos
3. **Tradução**: Connector converte para STIX 2.1
4. **Enriquecimento**: RabbitMQ distribui dados ao OpenCTI
5. **Execução**: Políticas aplicadas em Check Point e Trend Micro
6. **Feedback**: Telemetria retorna ao SIEM para enriquecimento contínuo
7. **Atualização**: Ciclo de retroalimentação para MISP
