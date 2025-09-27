# Data Flow Architecture

## Data Layers

### Operational Data
- **PostgreSQL**: Transactional data
- **Redis**: Cache, session management
- **MongoDB**: Flexible documents

### Analytical Data  
- **ClickHouse**: OLAP queries
- **TimescaleDB**: Time-series data
- **Apache Superset**: Business intelligence

### AI/ML Data
- **Pinecone**: Vector embeddings
- **MinIO**: Model storage
- **MLflow**: Experiment tracking

## Data Pipeline
\`\`\`mermaid
graph LR
  A[Applications] --> B[Kafka]
  B --> C[Spark Streaming]
  C --> D[Data Lake]
  D --> E[ML Pipeline]
  E --> F[Model Serving]
  F --> A
\`\`\`
