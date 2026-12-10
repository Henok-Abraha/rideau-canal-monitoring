# Real-Time Monitoring System for Rideau Canal Skateway

## Student Information

- Name: Henok Abraha
- Student ID: 41292622
- Course: CST8916 - Remote Data and Real-time Applications
- Semester: Fall 2026
- Institution: Algonquin College

## 1. Project Overview

This project is a real-time monitoring system for the Rideau Canal Skateway in Ottawa. The system uses simulated IoT sensors to monitor ice conditions at three different locations.

The collected data is sent to Azure IoT Hub, processed using Azure Stream Analytics, stored in Azure Cosmos DB and archived in Azure Blob Storage.

A web dashboard displays the sensor readings, safety status and historical trends.

This is an educational simulation and does not provide official skating safety information.

## 2. Scenario Overview

The Rideau Canal Skateway requires monitoring of ice and weather conditions to ensure the safety of skaters.

The objective of this project is to develop a cloud-based solution that collects, processes, stores and displays sensor data automatically.

The three monitoring locations are:

- Dow's Lake
- Fifth Avenue
- NAC

Each sensor collects:

- Ice thickness
- Surface temperature
- Snow accumulation
- External temperature

## 3. System Architecture

![System Architecture](architecture/architecture-diagram.png)

### Data Flow

1. Python simulates three IoT sensors.
2. Each sensor sends JSON telemetry approximately every 10 seconds.
3. Azure IoT Hub receives the sensor messages.
4. Azure Stream Analytics processes the data using 5-minute tumbling windows.
5. Processed data is stored in Azure Cosmos DB.
6. Historical data is sent to Azure Blob Storage.
7. The Node.js backend retrieves data from Cosmos DB.
8. The dashboard displays readings and historical charts.
9. GitHub Actions automates deployment to Azure App Service.

## 4. Technologies Used

- Python
- Azure IoT SDK
- Azure IoT Hub
- Azure Stream Analytics
- Azure Cosmos DB
- Azure Blob Storage
- Azure App Service
- Node.js
- Express.js
- HTML
- CSS
- JavaScript
- Chart.js
- GitHub Actions
- Azure CLI
- Mermaid

## 5. Implementation

### 5.1 IoT Sensor Simulation

The Python simulator generates random sensor readings for the three locations and sends them to Azure IoT Hub.

Each device uses its own connection string stored in an environment variable.

Repository:
https://github.com/Henok-Abraha/rideau-canal-sensor-simulation

### 5.2 Azure IoT Hub

IoT Hub name: rideau-canal-iot-41292622

Registered devices:

- dows-lake
- fifth-avenue
- nac

Azure IoT Hub receives JSON telemetry from the Python simulator.

### 5.3 Azure Stream Analytics

Job name: rideau-canal-analytics

Input:

- IoTHubInput

Outputs:

- CosmosDBOutput
- BlobStorageOutput

The job uses 5-minute tumbling windows to calculate:

- Average, minimum and maximum ice thickness
- Average, minimum and maximum surface temperature
- Maximum snow accumulation
- Average external temperature
- Reading count

The complete SQL query is available here:

[Stream Analytics Query](stream-analytics/query.sql)

### Safety Classification

| Status | Ice Thickness | Surface Temperature |
|---|---|---|
| Safe | >= 30 cm | <= -2C |
| Caution | >= 25 cm | <= 0C |
| Unsafe | All other conditions | All other conditions |

The Safe condition is evaluated first, followed by Caution.

### 5.4 Azure Cosmos DB

- Account: rideau-canal-db-41292622
- Database: RideauCanalDB
- Container: SensorAggregations
- Partition key: /location
- Document ID: location-timestamp

Cosmos DB stores the aggregated sensor readings and provides data to the dashboard through the REST API.

### 5.5 Azure Blob Storage

- Storage account: rideaucanal41292622
- Container: historical-data
- Path: aggregations/{date}/{time}
- Format: Line-separated JSON

Blob Storage is configured to archive historical sensor aggregations.

### 5.6 Web Dashboard

The dashboard was developed using Node.js, Express, HTML, CSS, JavaScript and Chart.js.

Features include:

- Three location cards
- Safety status indicators
- Automatic refresh every 30 seconds
- Historical charts for the last hour
- Overall system status
- Stale data detection
- Database connection status

API endpoints:

- GET /api/health
- GET /api/latest
- GET /api/history

Repository:
https://github.com/Henok-Abraha/rideau-canal-dashboard

### 5.7 Azure App Service

- Application: rideau-canal-dashboard-41292622
- Region: Mexico Central
- Operating system: Linux
- Runtime: Node.js 22 LTS
- Pricing tier: Basic B1
- Startup command: npm start

The application is deployed automatically using GitHub Actions.

Cosmos DB credentials are configured using App Service environment variables instead of storing them in the source code.

## 6. Repository Links

- [Main Documentation](https://github.com/Henok-Abraha/rideau-canal-monitoring)
- [Sensor Simulation](https://github.com/Henok-Abraha/rideau-canal-sensor-simulation)
- [Web Dashboard](https://github.com/Henok-Abraha/rideau-canal-dashboard)

## 7. Live Dashboard

[Open Live Dashboard](https://rideau-canal-dashboard-41292622-hvfmgfesfxa9g2bt.mexicocentral-01.azurewebsites.net)

[API Health Check](https://rideau-canal-dashboard-41292622-hvfmgfesfxa9g2bt.mexicocentral-01.azurewebsites.net/api/health)

## 8. Video Demonstration

YouTube video: To be added after recording.

## 9. Setup Instructions

### Prerequisites

- Azure subscription
- Azure CLI
- Python 3
- Node.js 22
- npm
- Git
- GitHub account

### Setup Steps

1. Create an Azure resource group.
2. Create Azure IoT Hub and register three devices.
3. Configure the Python sensor simulator.
4. Create Azure Cosmos DB and its container.
5. Create Azure Blob Storage and its container.
6. Configure Stream Analytics input, outputs and query.
7. Start the Stream Analytics job.
8. Run the Python simulator.
9. Configure and start the dashboard locally.
10. Deploy the dashboard to Azure App Service using GitHub Actions.

Detailed setup instructions are available in the sensor simulation and dashboard repositories.

## 10. Results and Analysis

The system successfully received and processed simulated sensor data from the three locations.

The following results were collected during testing on December 10, 2026.

| Location | Average Ice Thickness | Average Surface Temperature | Safety Status |
|---|---:|---:|---|
| Dow's Lake | 34.05 cm | -5.42C | Safe |
| Fifth Avenue | 26.72 cm | -0.78C | Caution |
| NAC | 21.18 cm | 0.47C | Unsafe |

The results show that the safety classification works for different simulated ice conditions.

Dow's Lake had the highest average ice thickness and lowest average surface temperature.

Fifth Avenue had moderate ice thickness and was classified as Caution.

NAC had the lowest average ice thickness and was classified as Unsafe.

### System Performance

- Sensors send readings approximately every 10 seconds.
- Stream Analytics aggregates readings every 5 minutes.
- The dashboard refreshes every 30 seconds.
- Each complete aggregation window is expected to contain approximately 30 readings per location.
- One observed aggregation contained 27 readings per location.
- The deployed API returned HTTP 200 OK with a healthy database connection.

The dashboard refresh interval is shorter than the aggregation window, so new aggregated readings are normally available every 5 minutes rather than every 30 seconds.

## 11. Screenshots

### IoT Hub Registered Devices

![IoT Hub Devices](screenshots/01-iot-hub-devices.png)

### IoT Hub Metrics

![IoT Hub Metrics](screenshots/02-iot-hub-metrics.png)

### Stream Analytics Query

![Stream Analytics Query](screenshots/03-stream-analytics-query.png)

### Stream Analytics Running

![Stream Analytics Running](screenshots/04-stream-analytics-running.png)

### Cosmos DB Data

![Cosmos DB Data](screenshots/05-cosmos-db-data.png)

### Blob Storage Historical Files

![Blob Storage Files](screenshots/06-blob-storage-files.png)

### Local Dashboard

![Local Dashboard](screenshots/07-dashboard-local.png)

### Azure Dashboard

![Azure Dashboard](screenshots/08-dashboard-azure.png)

## 12. Challenges and Solutions

### Invalid IoT Connection Strings

The simulator initially failed because the environment variables contained incorrect connection strings.

I solved this by retrieving the correct device connection strings using Azure CLI.

### Node.js Version

The Cosmos DB SDK was not compatible with the older Node.js version installed on my computer.

I upgraded Node.js to version 22 and reinstalled the dependencies.

### GitHub Actions Build Failure

The deployment pipeline initially failed because the default npm test command returned an error.

I replaced it with JavaScript syntax checks for server.js and app.js.

### Azure App Service Quota

The Free F1 plan exceeded its quota and returned a 403 error.

I upgraded the App Service plan to Basic B1.

### Azure App Service 503 Error

The application failed during startup because the Cosmos DB endpoint contained placeholder text instead of a valid URI.

I used Azure application logs to identify the problem and Azure CLI to configure the correct Cosmos DB endpoint and read-only key.

After restarting the application, the API returned HTTP 200 OK.

## 13. Security Considerations

- Credentials are stored in environment variables.
- The .env files are excluded from GitHub.
- The dashboard uses a read-only Cosmos DB key.
- Blob Storage is configured as a private container.
- Azure troubleshooting logs are excluded from GitHub.

For a production system, additional authentication, managed identities, private networking and monitoring should be implemented.

## 14. AI Tools Used

- Tool: ChatGPT
- Purpose: Code generation, debugging, architecture design, troubleshooting and documentation.
- Extent: ChatGPT generated initial versions of the Python simulator, Stream Analytics query, dashboard backend, frontend code, architecture diagram code and documentation.

I configured the Azure resources, executed the commands, tested the application, investigated deployment errors, collected screenshots and verified the API responses.

## 15. Conclusion

This project demonstrates how different Azure services can work together to create a real-time data monitoring system.

Through this project, I gained practical experience with IoT communication, stream processing, cloud databases, REST APIs, data visualization and CI/CD deployment.

## 16. References

- Azure IoT Hub: https://learn.microsoft.com/azure/iot-hub/
- Azure Stream Analytics: https://learn.microsoft.com/azure/stream-analytics/
- Azure Cosmos DB: https://learn.microsoft.com/azure/cosmos-db/
- Azure Blob Storage: https://learn.microsoft.com/azure/storage/blobs/
- Azure App Service: https://learn.microsoft.com/azure/app-service/
- Express.js: https://expressjs.com/
- Chart.js: https://www.chartjs.org/
- Python: https://www.python.org/
- Node.js: https://nodejs.org/
- GitHub Actions: https://docs.github.com/actions
- Mermaid: https://mermaid.js.org/
# rideau-canal-monitoring
