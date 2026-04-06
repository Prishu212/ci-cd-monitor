# README.md

# CI/CD Monitoring Project

## Technologies Used
- Jenkins
- Docker
- Prometheus
- Grafana
- Alertmanager
- Flask

## Run Flask App

cd app
docker build -t flask-monitoring-app .
docker run -d -p 5000:5000 --name flask-app flask-monitoring-app

## Run Monitoring Stack

docker compose up -d

## URLs

- Flask App: http://localhost:5000
- Metrics: http://localhost:5000/metrics
- Jenkins: http://localhost:8080
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Alertmanager: http://localhost:9093

## Grafana Login

Username: admin
Password: admin