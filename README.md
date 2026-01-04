# Prometheus & Grafana Monitoring Stack

Complete monitoring and alerting solution for infrastructure and applications using Prometheus, Grafana, and Alertmanager.

## 🎯 What This Does

- **Prometheus:** Collects and stores metrics every 15 seconds
- **Grafana:** Visualizes metrics with beautiful dashboards
- **Node Exporter:** Exposes system metrics (CPU, memory, disk, network)
- **Alertmanager:** Routes and sends alert notifications via email
- **Alerts:** Automatic notifications when thresholds are breached

## 📊 Metrics Monitored

### System Metrics
- CPU usage (per core and total)
- Memory usage and availability
- Disk space and I/O
- Network traffic (in/out)
- System load and uptime

### Alert Rules
- **HighCPUUsage:** Fires when CPU > 80% for 5 minutes
- **HighMemoryUsage:** Fires when available memory < 10%
- **LowDiskSpace:** Fires when disk space < 15%
- **InstanceDown:** Fires when any monitored service stops responding

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Linux server (tested on Scaleway/Ubuntu)
- SMTP credentials for email alerts (Gmail recommended)

### Installation

1. **Clone the repository:**
```bash
git clone <your-repo-url>
cd monitoring-stack
```

2. **Configure environment:**
```bash
cp .env.example .env
# Edit .env and set:
# - Grafana credentials (GRAFANA_ADMIN_USER, GRAFANA_ADMIN_PASSWORD)
# - SMTP settings (SMTP_HOST, SMTP_USERNAME, SMTP_PASSWORD)
# - Alert recipient email (ALERT_EMAIL)
```

3. **Configure Alertmanager:**
```bash
cp alertmanager/alertmanager.yml.example alertmanager/alertmanager.yml
# Config uses environment variables from .env - no manual editing needed!
```

4. **Start the stack:**
```bash
docker-compose up -d
```

5. **Verify services:**
```bash
docker-compose ps
```

All 4 services should show "Up":
- prometheus
- grafana
- node-exporter
- alertmanager

## 📡 Access Dashboards

- **Grafana:** http://YOUR-SERVER-IP:3000
  - Default: admin/admin (change on first login)
- **Prometheus:** http://YOUR-SERVER-IP:9090
- **Alertmanager:** http://YOUR-SERVER-IP:9093
- **Node Exporter:** http://YOUR-SERVER-IP:9100/metrics

## 🎨 Setting Up Grafana

1. **Login to Grafana** (http://YOUR-SERVER-IP:3000)
   - Username: admin
   - Password: admin (or from your .env)

2. **Add Prometheus data source:**
   - Go to Configuration → Data Sources
   - Click "Add data source"
   - Select "Prometheus"
   - URL: `http://YOUR-SERVER-IP:9090`
   - Click "Save & Test"

3. **Import Node Exporter dashboard:**
   - Click "+" → Import
   - Enter Dashboard ID: **1860**
   - Select Prometheus data source
   - Click "Import"

You should now see a beautiful dashboard with real-time metrics!

## 🔔 Alert Configuration

Alerts are defined in `prometheus/alert_rules.yml`:
```yaml
groups:
  - name: system_alerts
    interval: 30s
    rules:
      - alert: HighCPUUsage
        expr: cpu > 80
        for: 5m
        annotations:
          summary: "High CPU detected"
```

**To modify alerts:**

1. Edit `prometheus/alert_rules.yml`
2. Reload Prometheus configuration:
```bash
curl -X POST http://localhost:9090/-/reload
```

## 📧 Email Notifications (Alertmanager)

Alertmanager handles alert routing and notifications.

**Access Alertmanager:** http://YOUR-SERVER-IP:9093

### Configuration

Email notifications are configured via environment variables in `.env`:
- **SMTP_HOST**: Your SMTP server (e.g., smtp.gmail.com:587)
- **SMTP_USERNAME**: Your email username
- **SMTP_PASSWORD**: Gmail App Password (not regular password!)
- **ALERT_EMAIL**: Recipient email address
- Alerts grouped by name
- 1-hour repeat interval to avoid spam

### Alert Flow
```
Prometheus detects issue
    ↓
Alert rule triggers (after threshold duration)
    ↓
Prometheus sends to Alertmanager
    ↓
Alertmanager routes to email
    ↓
You receive notification 📧
```

### Supported Notification Channels
- ✅ Email (configured)
- Slack (add webhook URL)
- PagerDuty (for on-call teams)
- Webhooks (custom integrations)
- SMS (via third-party services)

### Testing Alerts

**Trigger high CPU alert:**
```bash
sudo apt install stress -y
stress --cpu 12 --timeout 400s
```

**What happens:**
- Minute 0-5: CPU spikes, alert pending
- Minute 5: Alert fires 🚨
- Email sent: "🚨 Alert: HighCPUUsage"
- Minute 6-7: Stress stops, CPU normalizes
- Email sent: "✅ Resolved: HighCPUUsage"

## 📂 Project Structure
```
monitoring-stack/
├── prometheus/
│   ├── prometheus.yml       # Prometheus configuration
│   └── alert_rules.yml      # Alert rule definitions
├── alertmanager/
│   └── alertmanager.yml     # Alert routing and notifications
├── docker-compose.yml       # Container orchestration (4 services)
├── .env                     # Environment variables (SMTP, credentials)
├── .gitignore              # Protect secrets
└── README.md               # This file
```

## 🛠️ Tech Stack

- **Prometheus:** v2.x - Metrics collection and alerting engine
- **Grafana:** v10.x - Visualization and dashboards
- **Node Exporter:** v1.x - System metrics exporter
- **Alertmanager:** v0.26.x - Alert routing and notifications
- **Docker Compose:** Container orchestration

## 📈 What This Demonstrates

✓ Production-grade monitoring setup  
✓ Time-series data collection and storage  
✓ Alert rule configuration and management  
✓ Multi-channel notification system  
✓ Data visualization best practices  
✓ Containerized observability stack  
✓ Infrastructure monitoring at scale  

## 🔧 Troubleshooting

### Grafana can't connect to Prometheus
**Solution:** Use server IP instead of hostname
```yaml
# In Grafana data source:
URL: http://YOUR-SERVER-IP:9090
```

### No metrics showing in Grafana
**Check:**
```bash
# Verify Node Exporter is running
curl http://localhost:9100/metrics

# Check Prometheus targets
# Visit: http://YOUR-IP:9090/targets
# All should show "UP"
```

### Alerts not firing
**Check:**
```bash
# Verify alert syntax
# Visit: http://YOUR-IP:9090/alerts

# Check Prometheus logs
docker logs prometheus

# Verify alert evaluation interval
# Check prometheus.yml: evaluation_interval
```

### Email alerts not received
**Check:**
```bash
# View Alertmanager logs
docker logs alertmanager

# Verify SMTP configuration
# Check your .env file for correct SMTP settings

# Test Alertmanager is connected
# Visit: http://YOUR-IP:9090/status
# Look for "Alertmanagers" section
```

**Gmail users:** Use App Password, not regular password
- Go to Google Account → Security
- Enable 2FA
- Generate App Password
- Add it to SMTP_PASSWORD in your .env file

## 🔒 Security Notes

- ⚠️ Change default Grafana password immediately (in .env)
- ⚠️ Never commit `.env` or `alertmanager.yml` to version control (both are gitignored)
- ⚠️ Always use `.env.example` and `alertmanager.yml.example` for documentation
- ⚠️ Use Gmail App Passwords in SMTP_PASSWORD, not your actual password
- ⚠️ Rotate SMTP credentials regularly
- ⚠️ Use firewall rules to restrict dashboard access
- ⚠️ Consider HTTPS for production deployments

## 🚀 Production Enhancements

For production use, consider adding:

1. **HTTPS/TLS:**
   - Add Nginx reverse proxy
   - Use Let's Encrypt certificates

2. **Authentication:**
   - OAuth integration for Grafana
   - Prometheus basic auth

3. **High Availability:**
   - Multiple Prometheus instances
   - Alertmanager clustering
   - External storage (Thanos/Cortex)

4. **More Exporters:**
   - MySQL/PostgreSQL exporters
   - Application-specific exporters
   - Blackbox exporter (URL monitoring)

5. **Advanced Dashboards:**
   - Application performance monitoring
   - Business metrics tracking
   - SLA/SLO dashboards

## 📚 Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Alertmanager Guide](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Community Dashboards](https://grafana.com/grafana/dashboards/)

## 👨‍💻 Author

**Rida Boutskaouin** - DevOps & Cloud Engineering Student  
Master's at École PMN, Paris

## 📝 License

MIT License