# FreeRoom — Smart Room & Study Space Finder

Microservices-based IoT platform for real-time room occupancy monitoring, availability notifications, historical occupancy analytics, and automated adaptive lighting.

## Repository Structure

Each microservice and infrastructure component lives in its own dedicated directory with its own configuration and `Dockerfile`:

```text
freeroom/
├── catalog/             # Resource & Service Catalog (CherryPy REST + catalog.json)
├── rpi_connector/       # Physical Raspberry Pi 3B Device Connector (PIR, button, LEDs)
├── sim_connector/       # Simulated Device Connector (virtual rooms & ambient lux)
├── presence_analytics/  # Sliding-window presence & occupancy classification
├── adaptive_lighting/   # Moving-average lux & PWM lighting controller + override
├── influxdb_adaptor/    # MQTT-to-InfluxDB bridge & historical stats REST API
├── telegram_bot/        # Conversational UI & real-time room-freed notifications
├── mosquitto/           # MQTT Message Broker configuration
├── grafana/             # Grafana provisioning & dashboards
└── README.md
```

## Development Setup

1. Install development tools (`ruff` and `pre-commit`):
   ```bash
   pip install -e ".[dev]"
   ```
2. Enable Git pre-commit hooks:
   ```bash
   pre-commit install
   ```
3. Run checks manually at any time:
   ```bash
   ruff check --fix .
   ruff format .
   pre-commit run --all-files
   ```
