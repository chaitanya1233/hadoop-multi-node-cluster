# Hadoop Multi-Node Cluster with Docker

A hands-on implementation of a **multi-node Apache Hadoop cluster** using Docker Compose. This project demonstrates distributed storage with HDFS, NameNode and DataNode architecture, block replication, and fault tolerance.

## Overview

This project sets up a Hadoop cluster consisting of:

- **1 NameNode** – Manages HDFS metadata, namespace, and block locations.
- **2 DataNodes** – Store actual HDFS data blocks and handle read/write operations.
- **Docker Compose** – Runs and manages the Hadoop services.
- **Docker Volumes** – Persist NameNode and DataNode storage independently.

The cluster uses Apache Hadoop **3.5.0**.

## Architecture

```text
                 Hadoop Cluster
                       |
                Docker Network
                hadoop-network
                       |
              +----------------+
              |    NameNode    |
              |   Port: 9000   |
              |   Web: 9870    |
              +----------------+
                       |
             Block Metadata & Heartbeats
                  /          \
                 /            \
       +---------------+  +---------------+
       |   DataNode 1  |  |   DataNode 2  |
       |               |  |               |
       |  HDFS Blocks  |  |  HDFS Blocks  |
       +---------------+  +---------------+
```

### Components

| Component | Responsibility |
|---|---|
| NameNode | Maintains filesystem metadata and block locations |
| DataNode 1 | Stores HDFS data blocks |
| DataNode 2 | Stores replicated HDFS data blocks |
| HDFS | Distributed storage layer |
| Docker Compose | Container orchestration |

## Project Structure

```text
hadoop-multi-node-cluster/
│
├── docker-compose.yml
├── README.md
├── sample.txt
│
├── config/
├── data/
│   ├── input/
│   └── output/
│
├── docs/
├── scripts/
└── tests/
```

## Technologies Used

- Apache Hadoop 3.5.0
- Hadoop Distributed File System (HDFS)
- Docker
- Docker Compose
- Ubuntu on WSL
- Linux command line

## Prerequisites

Make sure you have:

- Windows with WSL2 enabled
- Ubuntu installed in WSL
- Docker Desktop or a working Docker Engine
- Docker Compose

Verify Docker:

```bash
docker --version
docker compose version
```

## Setup and Installation

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd hadoop-multi-node-cluster
```

### 2. Create the Docker network

The Compose configuration uses an external network named `hadoop-network`.

Create it if it does not already exist:

```bash
docker network create hadoop-network
```

If the network already exists, do not recreate it.

### 3. Start the Hadoop cluster

```bash
docker compose up -d
```

### 4. Verify running containers

```bash
docker ps
```

Expected services:

```text
namenode
datanode1
datanode2
```

### 5. Check container logs

```bash
docker logs namenode
docker logs datanode1
docker logs datanode2
```

## Access the NameNode Web UI

Open the following URL in your browser:

**http://localhost:9870**

The NameNode dashboard provides information about:

- Live DataNodes
- Dead DataNodes
- HDFS capacity
- Block information
- Cluster health
- Storage utilization

## Working with HDFS

### 1. Check DataNode status

```bash
docker exec namenode hdfs dfsadmin -report
```

### 2. Create an HDFS directory

```bash
docker exec namenode hdfs dfs -mkdir -p /project/input
```

### 3. Upload a file into HDFS

Copy the sample file into the NameNode container:

```bash
docker cp sample.txt namenode:/tmp/sample.txt
```

Upload it to HDFS:

```bash
docker exec namenode hdfs dfs -put -f /tmp/sample.txt /project/input/
```

### 4. List HDFS files

```bash
docker exec namenode hdfs dfs -ls /project/input
```

### 5. Read file contents

```bash
docker exec namenode hdfs dfs -cat /project/input/sample.txt
```

### 6. Check filesystem health

```bash
docker exec namenode hdfs fsck /project/input
```

### 7. Check HDFS configuration

Check block size:

```bash
docker exec namenode hdfs getconf -confKey dfs.blocksize
```

Check replication factor:

```bash
docker exec namenode hdfs getconf -confKey dfs.replication
```

## HDFS Configuration

The current Docker Compose configuration specifies:

| Configuration | Value |
|---|---|
| Hadoop Version | 3.5.0 |
| NameNode Port | 9000 |
| NameNode Web UI | 9870 |
| Replication Factor | 2 |
| Block Size | 128 MiB (observed default) |
| DataNodes | 2 |

The replication factor of 2 means HDFS aims to maintain two copies of each data block.

## Fault Tolerance Experiment

One of the main objectives of this project is to understand how HDFS handles DataNode failures.

### Experiment: Simulating DataNode failure

Stop one DataNode:

```bash
docker stop datanode1
```

Check the cluster status:

```bash
docker exec namenode hdfs dfsadmin -report
```

Read the file from HDFS:

```bash
docker exec namenode hdfs dfs -cat /project/input/sample.txt
```

Even when one DataNode becomes unavailable, HDFS can serve the file from another available replica, provided a valid replica remains accessible.

### Observe under-replication

After the NameNode detects the failed DataNode, check:

```bash
docker exec namenode hdfs fsck /project/input
```

A block with fewer replicas than its configured replication factor is considered under-replicated.

### Restart the DataNode

```bash
docker start datanode1
```

Check the cluster again:

```bash
docker exec namenode hdfs dfsadmin -report
```

HDFS can restore the desired replication level after the DataNode rejoins and the NameNode coordinates recovery.

## Useful Docker Commands

Start the cluster:

```bash
docker compose up -d
```

Stop containers:

```bash
docker compose stop
```

Restart containers:

```bash
docker compose restart
```

View running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop and remove containers:

```bash
docker compose down
```

**Important:** Docker volumes preserve HDFS data when containers are stopped or removed using `docker compose down`. Avoid `docker compose down -v` unless you intentionally want to delete the persistent HDFS data.

## Learning Objectives

Through this project, I explored:

- Distributed systems and cluster architecture
- Hadoop architecture and HDFS
- NameNode and DataNode responsibilities
- HDFS blocks and block replication
- Heartbeats and DataNode failure detection
- Fault tolerance and data availability
- Under-replicated and missing blocks
- HDFS filesystem commands
- Docker-based multi-node deployment

## Future Scope

The cluster can be extended to explore:

- Apache YARN for resource management
- MapReduce for distributed data processing
- Apache Hive for SQL-based data analysis
- Apache Spark for distributed processing
- Monitoring and performance analysis

## Author

**Chaitanya Kale**

B.Tech Information Technology  
Walchand College of Engineering, Sangli

---

*Built as a practical learning project to understand distributed storage and data engineering fundamentals.*