# docker-nginx-azure-vm
Custom NGINX container built with a Dockerfile and deployed on an Azure Ubuntu VM with versioned rollouts, port mapping, and cleanup workflows.
## Architecture & Workflow

```mermaid
flowchart LR
    Client["Browser / Client"] -->|"HTTP :8080"| NSG["Azure NSG\n(Inbound Port 8080)"]
    NSG --> VM["Azure Ubuntu VM\n(vm-docker-demo)"]

    subgraph Docker["Docker Engine on VM"]
        PortMap["Host Port 8080 -> Container Port 80"]
        Container["Running Container\n(web-app)"]
        Img10["my-web-app:1.0"]
        Img11["my-web-app:1.1"]
        Base["nginx:alpine"]

        Base --> Img10
        Base --> Img11
        Img10 -.->|"Initial Run / Rollback"| Container
        Img11 -.->|"Version Update"| Container
        Container --> PortMap
    end

    VM --> Docker
```
## Project Setup

1. Create a working directory on the Ubuntu VM:
   ```bash
   mkdir -p ~/docker-web-app && cd ~/docker-web-app
   ```
2. Add your `Dockerfile` (based on `nginx:alpine`) and static site files (such as `index.html`).
3. Ensure inbound TCP port `8080` is allowed on the VM's Network Security Group (NSG) and host firewall if applicable.
## Build, Run, and Version Updates

Build version `1.0` and start the container mapped from host port `8080` to container port `80`:

```bash
docker build -t my-web-app:1.0 .
docker run -d --name web-app --restart unless-stopped -p 8080:80 my-web-app:1.0
```

To roll out version `1.1`, build the updated image, stop and remove the existing `web-app` container, and run a new container from `my-web-app:1.1`:

```bash
docker build -t my-web-app:1.1 .
docker stop web-app
docker rm web-app
docker run -d --name web-app --restart unless-stopped -p 8080:80 my-web-app:1.1
```
## Cleanup & Teardown

Stop and remove any active container before deleting image tags:

```bash
docker ps -a
docker stop web-app
docker rm web-app
docker rmi my-web-app:1.0
docker rmi my-web-app:1.1
docker images
```

When finished experimenting in Azure:

1. Open `vm-docker-demo` in the Azure Portal and select **Delete**, ensuring associated resources (OS disk, network interface, and public IP) are included as needed[cite: 1].
2. Open the parent resource group and remove any leftover VM-specific resources (such as an unused NSG) while keeping shared resources you still want[cite: 1, 2].
