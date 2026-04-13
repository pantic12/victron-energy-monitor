# ⚡ Victron Energy & Weather Monitor

A comprehensive, production-ready energy monitoring platform that integrates **Victron BLE devices**, **InfluxDB**, **Grafana**, and **OpenWeatherMap** to deliver real-time insights, solar forecasting, and intelligent alerts.

Designed for reliability and scalability, this project provides a complete observability stack for off-grid, marine, and renewable energy systems.

---

## 🚀 Features

### 🔋 Energy Monitoring

* Real-time data from Victron SmartShunt and SmartSolar MPPT via BLE
* Battery voltage, current, and State of Charge (SoC)
* Solar generation and daily yield tracking

### 🌤️ Weather Integration

* Live weather data from OpenWeatherMap
* Temperature, wind speed, pressure, and cloud cover
* Environmental insights for energy optimization

### ☀️ Solar Forecasting

* Predictive solar output based on weather forecasts
* Estimated irradiance and future energy production
* Intelligent planning for power usage

### 📊 Visualization & Analytics

* Grafana dashboards with real-time updates
* Solar vs. cloud cover correlation
* Historical and predictive performance trends

### 🔔 Alerts & Notifications

* Grafana alert rules for critical conditions
* Pushover notifications for system events
* Proactive monitoring and fault detection

### ⚙️ Automation & Reliability

* Systemd services for continuous operation
* Cron jobs for weather and solar forecasting
* Resilient, production-grade architecture

---

## 🏗️ System Architecture

```
Victron BLE Devices
        │
        ▼
Victron BLE Monitor (Python)
        │
        ▼
      InfluxDB
        │
        ▼
      Grafana
        │
        ├── Weather Data (OpenWeatherMap)
        ├── Solar Predictions
        └── Alerts (Pushover)
```

---

## 📁 Project Structure

```
victron-energy-monitor/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── .env.example
├── scripts/
│   ├── victron_monitor.py
│   ├── weather_to_influx.py
│   └── solar_prediction.py
├── systemd/
│   └── victron-ble.service
├── cron/
│   └── crontab.txt
├── grafana/
│   ├── dashboards/
│   │   └── victron_energy_weather_dashboard.json
│   └── provisioning/
│       ├── dashboards/
│       │   └── dashboard.yml
│       └── datasources/
│           └── datasource.yml
├── influxdb/
│   └── setup.sh
└── docs/
    └── architecture.md
```

---

## 🛠️ Requirements

### Hardware

* Victron SmartShunt (BLE)
* Victron SmartSolar MPPT (BLE)
* Linux-based system (Raspberry Pi, NUC, or server)
* Bluetooth adapter

### Software

* Python 3.10+
* InfluxDB 2.x
* Grafana 10+
* OpenWeatherMap API key
* Pushover account (optional)

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/victron-energy-monitor.git
cd victron-energy-monitor
```

### 2. Create a Virtual Environment

```bash
python3 -m venv ~/victron-env
source ~/victron-env/bin/activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
nano .env
```

Example configuration:

```env
INFLUX_URL=http://localhost:8086
INFLUX_TOKEN=your_influxdb_token
INFLUX_ORG=victron
INFLUX_BUCKET=energy

OPENWEATHER_API_KEY=your_openweather_api_key

PUSHOVER_USER_KEY=your_user_key
PUSHOVER_API_TOKEN=your_api_token
```

---

## ▶️ Running the Scripts

### Victron BLE Monitor

```bash
python scripts/victron_monitor.py
```

### Weather Logging

```bash
python scripts/weather_to_influx.py
```

### Solar Prediction

```bash
python scripts/solar_prediction.py
```

---

## ⏰ Automation

### Cron Jobs

```bash
crontab -e
```

```cron
*/10 * * * * /home/pantic/victron-env/bin/python /home/pantic/scripts/weather_to_influx.py
0 */6 * * * /home/pantic/victron-env/bin/python /home/pantic/scripts/solar_prediction.py
```

### Systemd Service

```bash
sudo cp systemd/victron-ble.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable victron-ble
sudo systemctl start victron-ble
```

---

## 📊 Grafana Dashboard

Import the dashboard:

1. Open Grafana.
2. Navigate to **Dashboards → Import**.
3. Upload:

   ```
   grafana/dashboards/victron_energy_weather_dashboard.json
   ```

The dashboard includes:

* Battery metrics
* Solar generation
* Weather conditions
* Solar predictions
* Solar vs. cloud cover correlation

---

## 🔔 Alerts

Configure alerts in Grafana for:

* Low battery voltage
* Low state of charge
* High temperature
* Poor solar production
* Severe weather conditions

Optional integrations:

* Pushover
* Email
* Slack
* Webhooks

---

## 📈 Example Measurements in InfluxDB

| Measurement        | Description                 |
| ------------------ | --------------------------- |
| `victron`          | Battery and solar telemetry |
| `weather`          | Live weather conditions     |
| `solar_prediction` | Forecasted solar output     |

---

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Submit a pull request

---

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## 👨‍💻 Author

Developed and maintained by **Daniel Pantic**.

---

## 🌟 Acknowledgments

* Victron Energy
* InfluxData
* Grafana Labs
* OpenWeatherMap
* The open-source community

---

## ⭐ Support

If you find this project useful, please consider giving it a star on GitHub!
