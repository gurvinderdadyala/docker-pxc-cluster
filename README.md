# Percona XtraDB Cluster (PXC) Docker Compose

This repository contains a `docker-compose.yml` file to quickly provision a 3-node Percona XtraDB Cluster (PXC) version 8.0 using Docker.

## Architecture

The cluster consists of the following containers:
* **pxc-certs**: An initialization container that automatically generates the required SSL certificates for secure intra-cluster communication.
* **pxc-node1**: The Bootstrap node. This node initializes the cluster. It exposes MySQL on port `3306` to the host.
* **pxc-node2** & **pxc-node3**: Joining nodes. They automatically join the cluster via `pxc-node1`.

## Prerequisites

* Docker
* Docker Compose

## Quick Start

1. **Clone or navigate to this directory:**
   Ensure you are in the directory containing the `docker-compose.yml` file.

2. **Create necessary local directories and `.env` file:**
   The compose file uses bind mounts for certificates and configuration. You must also set up your credentials via a `.env` file:
   ```bash
   mkdir cert config
   echo "MYSQL_ROOT_PASSWORD=secure_root_password" > .env
   echo "XTRABACKUP_PASSWORD=secure_backup_password" >> .env
   ```

3. **Start the primary node:**
   ```bash
   docker-compose up -d
   ```
   *Note: The `pxc-certs` container will run first to generate certificates. The primary node (`pxc-node1`) will start afterward.*

4. **Start the joining nodes:**
   Once the primary node is initializing, start the other nodes using the secondary compose file:
   ```bash
   docker-compose -f docker-compose-joiners.yml up -d
   ```

5. **Verify the cluster status:**
   Check the logs of `pxc-node1` to see when it's ready for connections:
   ```bash
   docker logs pxc-node1
   ```

## Credentials

The credentials are configured via the newly created `.env` file:
* **MYSQL_ROOT_PASSWORD**
* **XTRABACKUP_PASSWORD**

## Important Notes

* **Data Persistence:** By default, the named volumes for MySQL data (`pxc_data_node1`, etc.) are commented out in the compose files. If you want data to persist after the containers are removed, uncomment the volume mappings (`- pxc_data_nodeX:/var/lib/mysql`) under the `volumes` section for each node.
* **Configuration:** Custom Percona configuration files can be placed in the `./config` directory, which is mapped to `/etc/percona-xtradb-cluster.conf.d` inside the containers.