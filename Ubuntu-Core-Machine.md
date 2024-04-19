# Ubuntu Core Machine
The Ubuntu Core machine is crucial in the lab setup, serving as the primary system for logging and monitoring.

## Purpose
The Ubuntu Core machine is dedicated to tracking the activities and performance of the other machines and services in the lab. It provides valuable insights into the lab's operations and helps identify any issues that may arise.

## Docker and Services
Docker is installed on this machine to manage and isolate the various services required for logging and monitoring. Here's a brief overview of the Docker services running on the Ubuntu Core machine:

### MongoDB
This is a source-available cross-platform document-oriented database program. It stores various types of data in the lab.
### Node-Exporter
This is a Prometheus exporter with pluggable metric collectors for hardware and OS metrics. It allows for measuring various machine resources such as memory, disk I/O, CPU, network, etc.
### Grafana
This is an open-source platform for monitoring and observability. It allows you to query, visualize, alert, and understand your metrics no matter where they are stored.
### InfluxDB
This is an open-source time series database developed by InfluxData. It is written in Go and optimized for fast, high-availability storage and retrieval of time series data in fields such as operations monitoring, application metrics, Internet of Things sensor data, and real-time analytics.
### Elasticsearch
This is a search engine based on the Lucene library. It provides a distributed, multitenant-capable full-text search engine with an HTTP web interface and schema-free JSON documents.
### Graylog
This leading centralized log management solution is built to open standards for capturing, storing, and enabling real-time analysis of terabytes of machine data.
In addition to these, the machine also runs Portainer for easy Docker management, Jenkins for future CI/CD pipeline implementation, and Glances for cross-platform system monitoring.

## YML config
By putting these services in a yml file and using docker-compose, I can have a high stack availability. Each service has been configured with environment variables, volumes, and networks as needed. This shows an understanding of Docker and how to configure services.
- All services in the stack are on one network, which isolates them from other networks. This is a good practice for security and organization.

- Docker volumes are used for data persistence, which is a best practice.

- The unless-stopped restart policy ensures that the services will always restart unless explicitly stopped by the user.

- The depends_on option is used for service dependency management, which ensures that services start in the correct order.

![image](https://github.com/Phasm22/Wiki/assets/92405484/57eaf427-bd12-4035-b8aa-6e2f057d27dc)


# Results
With this stack, I can create beautiful dashboards.

### OPNSense
![image](https://github.com/Phasm22/Wiki/assets/92405484/ef612d40-cd58-43e2-a08a-d84f4d9731c1)
### PiHole
![image](https://github.com/Phasm22/Wiki/assets/92405484/cbf54b60-f55c-4ba3-a9dc-f529fb0b9a8b)
### Node Exporter
- It just gives you all hardware and OS metrics
![image](https://github.com/Phasm22/Wiki/assets/92405484/54b4e503-4656-4847-8b94-253a4ff6212c)
### Personalized Dashboard Based off Node Exporter
- The key is dialing down the noise only to view what's necessary for you.
![image](https://github.com/Phasm22/Wiki/assets/92405484/df55ad5b-ed0e-4653-81d2-e0d3c92f4749)
