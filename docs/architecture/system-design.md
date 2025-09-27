# System Design

## Microservices Architecture

### Core Services

#### POS Service
- **Responsibility**: Point of sale operations, ÖKC integration
- **Database**: PostgreSQL
- **Events**: OrderCreated, PaymentProcessed, TableUpdated

#### Logistics Service  
- **Responsibility**: VROOM/ORS routing, courier management
- **Database**: PostgreSQL + Redis
- **Events**: CourierAssigned, RouteOptimized, DeliveryCompleted

#### Finance Service
- **Responsibility**: Multi-party reconciliation, invoicing
- **Database**: PostgreSQL
- **Events**: InvoiceGenerated, PaymentReconciled

#### AI Orchestrator
- **Responsibility**: Central AI decision making
- **Database**: VectorDB + TimescaleDB
- **Events**: PredictionGenerated, OptimizationCompleted

## Communication Patterns
- **Sync**: REST/GraphQL via API Gateway
- **Async**: Event streaming via Kafka
- **Service Mesh**: Istio for observability
