# Ubuntu Core Machine
The Ubuntu Core machine is crucial in the lab setup, serving as the primary system for logging and monitoring.

## Purpose
The Ubuntu Core machine tracks the activities and performance of the other machines and services in the lab. It provides valuable insights into the lab's operations and helps identify any issues that may arise.

## Docker and Services
Docker is installed on this machine to manage and isolate the various services required for logging and monitoring. Here's a brief overview of the Docker services running on the Ubuntu Core machine:


## Overview
The monitoring and analysis stack is composed of multiple containers running on Docker, each serving a specific purpose to ensure a robust and scalable observability solution:

* **Elasticsearch:** This is a powerful search and analytics engine primarily used for storing logs and providing search capabilities for those logs.
  > **Skill Application:** Deployed Elasticsearch as a scalable search and analytics engine within the stack, optimizing it for log storage and enabling 
  quick data retrieval and analysis for system monitoring.

***

* **Grafana:** A leading open-source platform for monitoring and observability that allows querying, visualization, alerting, and understanding of metrics from various data sources like Prometheus, InfluxDB, and Elasticsearch.
  > **Skill Application:** Implemented comprehensive monitoring and observability solutions using Grafana, enabling advanced visualizations and alerting 
  on metrics across multiple environments.

***

* **Prometheus:** This is an open-source systems monitoring and alerting toolkit. Prometheus scrapes and stores metrics from configured targets at set intervals evaluates rule expressions, displays results, and triggers alerts if conditions are met.
  > **Skill Application:** Configured Prometheus to scrape and store metrics from various targets, set up rule expressions, and trigger alerts, ensuring 
  comprehensive monitoring coverage.

***

* **Graylog:** Graylog is a centralized log management tool for collecting, indexing, and analyzing machine logs from various sources. It provides powerful querying and visualization capabilities for analyzing logs.
  > **Skill Application:** Set up and maintained Graylog for centralized log management, enabling the collection, indexing, and analysis of machine logs 
  to support incident response and troubleshooting.

***

* **InfluxDB:** This is an open-source time-series database that handles high write and query loads. It is commonly used with Grafana for time-series analysis and is often employed to store metrics and events.
  > **Skill Application:** Managed InfluxDB to store time-series data and metrics, optimizing it for integration with Grafana for advanced visualizations 
  and historical data analysis.

***

* **MongoDB:** A NoSQL database used by Graylog to store configuration data and log metadata. In this stack, it acts as the backend database for Graylog.
  > **Skill Application:** Administered MongoDB as the backend database for Graylog, ensuring reliable storage and retrieval of configuration data and 
  log metadata.

* **Node Exporter:** A Prometheus exporter for hardware and OS metrics exposed by Unix-like kernels, enabling Prometheus to scrape and monitor system-level metrics from hosts.
  > ** Skill Application:** Integrated Node Exporter with Prometheus to monitor system-level metrics from Linux-based hosts, providing visibility into 
  hardware and OS performance.

## YML config
I can have a high stack availability by putting these services in a yml file and using docker-compose. Each service has been configured with environment variables, volumes, and networks as needed. This shows an understanding of Docker and how to configure services.
- All services in the stack are on one network, which isolates them from other networks. This is a good practice for security and organization.

- Docker volumes are used for data persistence, a best practice.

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
### Personalized Dashboard Based on Node Exporter
- The key is dialing down the noise only to view what's necessary for you.
![image](https://github.com/Phasm22/Wiki/assets/92405484/df55ad5b-ed0e-4653-81d2-e0d3c92f4749)
