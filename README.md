# IoT and Industrial Control Stack

A production-ready microservices platform for IoT device management, telemetry ingestion, alerting, fleet management, and SCADA integration.

## Architecture

### Core Services

1. **Device Provisioning Service** - Secure device onboarding, certificate management, and authentication
2. **Telemetry Ingestion Service** - High-throughput data collection and time-series storage
3. **Alerting & Rules Engine** - Real-time monitoring, configurable rules, and alert management
4. **Fleet Management Service** - Device lifecycle management, remote updates, and configuration
5. **SCADA Integration Service** - Protocol adapters for Modbus, OPC-UA, DNP3

### Technology Stack

- **API Framework**: FastAPI (Python)
- **Message Broker**: MQTT (Eclipse Mosquitto) + Redis Pub/Sub
- **Database**: PostgreSQL + TimescaleDB (time-series extension)
- **Cache**: Redis
- **Containerization**: Docker & Docker Compose
- **Monitoring**: Prometheus + Grafana
- **Security**: TLS/SSL, Certificate-based authentication, OAuth2

## Quick Start

```bash
# Start all services
docker-compose up -d

# Run migrations
docker-compose exec device-provisioning alembic upgrade head
docker-compose exec telemetry-ingestion alembic upgrade head
docker-compose exec fleet-management alembic upgrade head

# Check service health
curl http://localhost:8000/health
```

## Services

### Device Provisioning Service (Port 8001)
- Device registration and onboarding
- Certificate generation and management
- Device authentication

### Telemetry Ingestion Service (Port 8002)
- MQTT message ingestion
- HTTP/HTTPS telemetry endpoints
- Time-series data storage

### Alerting & Rules Engine (Port 8003)
- Rule configuration and management
- Real-time alert processing
- Alert history and notifications

### Fleet Management Service (Port 8004)
- Device inventory and lifecycle
- Remote configuration updates
- Firmware OTA updates

### SCADA Integration Service (Port 8005)
- Modbus TCP/RTU adapter
- OPC-UA client/server
- DNP3 protocol support

### API Gateway (Port 8000)
- Unified API endpoint
- Authentication and authorization
- Request routing and load balancing

## Security Features

- Certificate-based device authentication
- TLS/SSL encryption for all communications
- Role-based access control (RBAC)
- API rate limiting
- Input validation and sanitization
- Audit logging

## Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/

# Format code
black .
isort .

# Type checking
mypy .
```

## Documentation

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed architecture documentation.
