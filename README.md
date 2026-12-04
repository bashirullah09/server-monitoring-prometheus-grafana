# Two-VM Server Monitoring (Prometheus, Grafana & Alertmanager)

- **App VM (`172.31.15.26`):** Runs `prometheus-node-exporter` on port `9100` (firewalled to Monitoring VM + UFW).
- **Monitoring VM (`172.31.44.87`):** Runs Prometheus (`9090`), Alertmanager (`9093`), local `node_exporter` (`9100`), and Grafana (`3000` via Docker host network).
- **Dashboards & Alerts:** Node Exporter Full (`ID 1860`) + 9 host availability, CPU, and memory alert rules.
