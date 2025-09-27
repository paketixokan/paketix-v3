# ADR-002: Event-Driven Architecture

## Status
Accepted

## Context
Need real-time updates across services and complete audit trail.

## Decision
Implement event sourcing with Kafka as message bus.

## Consequences
### Positive
- Complete audit log
- Real-time updates
- Loose coupling
- Event replay capability

### Negative
- Eventual consistency
- Complex debugging
- Storage requirements
