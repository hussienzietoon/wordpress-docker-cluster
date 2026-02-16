# Docker and Virtualization Task

## Docker Compose Setup

This task involves setting up a multi-container Docker application using Docker Compose. The setup includes two WordPress instances, a MySQL database, and an Nginx server for load balancing.

### Services

- **WordPress1 & WordPress2**: Two instances of WordPress using the latest image.
- **Database (db)**: A MySQL database using version 5.7.
- **Nginx**: A web server to manage traffic to the WordPress instances.

### Volumes

- **wordpress_data**: Stores WordPress data.
- **db_data**: Stores MySQL data.

### Dependencies

- WordPress instances depend on the database.
- Nginx depends on both WordPress instances.

## Research Topics

### What is the difference between virtualization and dockerization?

Virtualization involves creating virtual machines that run on a hypervisor, allowing multiple operating systems to run on a single physical machine. Each VM has its own OS and resources, which can lead to overhead.

Dockerization, on the other hand, uses containerization to run applications in isolated environments called containers. Containers share the host OS kernel, making them more lightweight and efficient compared to VMs.

### Types of Docker Networks

1. **Bridge Network**: The default network type for containers. It allows containers to communicate with each other on the same host.
2. **Host Network**: Removes network isolation between the container and the Docker host, using the host's networking directly.
3. **Overlay Network**: Enables communication between containers on different Docker hosts, typically used in Docker Swarm.
4. **Macvlan Network**: Assigns a MAC address to each container, making it appear as a physical device on the network.

### Types of Docker Volumes

1. **Named Volumes**: Managed by Docker and stored in a part of the host filesystem that is managed by Docker.
2. **Anonymous Volumes**: Similar to named volumes but without a specific name, often used for temporary data.
3. **Host Volumes**: Bind mounts that map a host path to a container path, allowing for persistent data storage.

### What is Docker Swarm, and when to use it?

Docker Swarm is a native clustering and orchestration tool for Docker. It allows you to manage a cluster of Docker nodes as a single virtual system. Swarm is used when you need to deploy applications across multiple Docker hosts, ensuring high availability, load balancing, and scaling of services.
