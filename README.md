# Proyecto DataExplorer - SO

Proyecto de sistemas operativos con Vagrant, Ansible, Nginx, Prometheus y Grafana.

## Requisitos

- Vagrant
- VirtualBox
- Git

## Estructura del Proyecto

- **VM1 (webserver)**: Nginx + Node Exporter
- **VM2 (monitoring)**: Prometheus + Grafana

## Instalación

```bash
vagrant up
```

## Accesos

- **Nginx**: http://localhost:8080
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000 (admin/admin)
- **Node Exporter**: http://localhost:9100/metrics

## SSH

```bash
vagrant ssh webserver
vagrant ssh monitoring
```
