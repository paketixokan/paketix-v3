# Logistics Module

## Core Features
- VROOM/ORS integration
- Multi-stop route optimization
- Real-time tracking
- Bundling algorithm
- SLA management

## Optimization Engine
\`\`\`javascript
{
  "engine": "VROOM",
  "constraints": {
    "timeWindows": true,
    "capacity": true,
    "skills": true
  },
  "objectives": {
    "primary": "minimize_duration",
    "secondary": "balance_workload"
  }
}
\`\`\`

## Events
- CourierAssigned
- RouteOptimized
- LocationUpdated
- DeliveryCompleted
