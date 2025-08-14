# System Resource Monitoring with Netdata
This project demonstrates how to use Netdata, a lightweight, open-source monitoring tool, to visualize system and application performance metrics in real-time. The entire setup is containerized using Docker.

## Objective
The primary goal is to install Netdata, generate a synthetic load using a PostgreSQL database, and observe the impact on system resources like CPU, memory, and disk I/O directly from the Netdata dashboard.

## Tools Used
1. *Netdata*: For real-time performance monitoring.
2. *Docker*: To run Netdata and PostgreSQL in isolated containers.
3. *PostgreSQL*: To act as a sample application and generate a database load.


## Step 1: Running Netdata via Docker
First, we launch the Netdata container. The command maps port *19999* for dashboard access and mounts the Docker socket to allow Netdata to monitor other containers.

```sh
docker run -d --name=netdata -p 19999:19999 -v /var/run/docker.sock:/var/run/docker.sock:ro netdata/netdata
```
Successful Container Run:
![Netdata Dashboard](public/netdata.png)

## Step 2: Generating a Load with PostgreSQL
To see meaningful metrics, we need an application to be active. We start a PostgreSQL container and then use its built-in benchmarking tool, pgbench, to simulate a heavy load.

### 1. Run PostgreSQL Container:

```sh
docker run -d --name postgres -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=postgres -p 5434:5432 postgres:15
```

![](public/db-container.png)

### 2. Initialize and Run Load Test:
This command simulates 100 clients making requests to the database for 60 seconds.

```sh
# Initialize the test database with a larger dataset (scale factor 50)
docker exec postgres-2344 pgbench -i -s 50 -U admin postgres

# Run the high-load test
docker exec postgres-2344 pgbench -c 100 -j 4 -T 60 -U admin postgres
```

![](public/test-container.png)

---
## Step 3: Monitoring System Metrics Under Load
With the load test running, we can observe the live impact on our system through the Netdata dashboard at *http://localhost:19999*.

### System Load:
---
The system load average increased, indicating that the CPU was under heavy load due to the database operations.
![](public/system.png)

### CPU Utilization:
---
The CPU usage spiked significantly as pgbench executed complex queries, demonstrating Netdata's ability to catch real-time processing load.

![](public/cpu.png)

### Memory Usage:
---
Memory consumption increased as PostgreSQL cached data to handle the concurrent client requests.

![](public/memory.png)


### Storage Utilization:
---
As the load test progressed, we observed increased disk space usage due to PostgreSQL's write-ahead logging and temporary file creation.

![](public/storage.png)

### Docker Container Metrics:
Netdata automatically discovered the postgres-2344 container and provided a dedicated dashboard showing its specific resource consumption.
![](public/docker.png)


## Step 4: Exploring Alerts and Logs
1. *Alerts*: Active alerts can be viewed by clicking the bell icon in the Netdata UI. This is useful for setting up notifications for events like low disk space or high CPU usage.

2. *Logs*: The internal logs for the Netdata container can be checked from the terminal, which is essential for troubleshooting the monitoring agent itself.

```sh
docker logs netdata
```

## Outcome and Conclusion
This assignment successfully demonstrated the power and simplicity of Netdata for real-time, high-granularity monitoring. Unlike tools like Grafana, which excel at long-term, aggregated dashboards, Netdata's strength lies in its zero-configuration setup and immediate value for troubleshooting live performance issues on a single node. It's an incredibly effective "diagnostic tool" for understanding what's happening on a server right now.