# Production VM Maintenance – 2026-11-27

## Overview
Performed Ubuntu updates, Docker inspection and production VM restart.

## Maintenance
- Updated Ubuntu packages.
- Inspected Docker images, containers and volumes.
- Identified an unused, untagged phpMyAdmin image.
- Preserved both database volumes, including the currently unused older volume.
- Preserved active application, database and cAdvisor images.
- Verified Docker service and container restart policies.
- Rebooted the VM and verified automatic container startup.

## Monitoring
- Central Prometheus and Grafana run on Toolnest.
- Insurance cAdvisor remains active for container metrics.
- Prometheus Node Exporter remains available on port 9100.
- Toolnest Prometheus configuration scrapes Insurance system metrics at `10.0.0.38:9100`.

## Post-reboot verification
- Docker: active
- Containers: 4/4 running
- cAdvisor: healthy
- Disk usage: 30% (32 GB available)

## Result
Insurance VM successfully updated and rebooted.
Insurance application, database, phpMyAdmin and monitoring exporters are running.
Database volumes were preserved.
