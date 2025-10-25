# Guide: Setting Up a Professional CI/CD Pipeline for a Dockerized Application

This guide provides a detailed walkthrough for creating a secure, automated CI/CD pipeline for a project with multiple Dockerized services (e.g., a bot and a web API).

The architecture leverages a hybrid-cloud model, using GitHub Actions for Continuous Integration (CI) and a self-hosted Jenkins server for secure Continuous Deployment (CD) into a private network.

## 🚀 Core Architecture

This pipeline is designed for security, automation, and control. Here's a high-level overview of the workflow:

```mermaid
graph TD
    subgraph "GitHub (Public Cloud)"
        A[Developer pushes to main branch] --> B{GitHub Actions Trigger};
    end

    subgraph "Your Proxmox Network (Private & Secure)"
        direction LR
        C(Self-Hosted GitHub Runner VM);
        D(Jenkins VM);
        E(Application VM);

        C -- "Executes Job Locally" --> F{Test, Build & Push};
        
        %% Corrected Section: Defining the two outputs from the build step %%
        F -- "1. Pushes images" --> G[GitHub Container Registry];
        F -- "2. Triggers Deploy via Tailscale IP" --> D;
        
        D -- "Executes Deploy via SSH" --> E;
    end
    
    B -- "Assigns Job" --> C;
    G -- "Images are pulled by App VM" --> E;

    subgraph "Deployment Steps on Application VM"
        direction TB
        E --> H{1. Jenkins creates .env file};
        H --> I{2. Pull new Docker images};
        I --> J{3. docker-compose up -d};
        J --> K[🚀 New version is live!];
    end
```

### Key Principles:
*   **Security First**: No inbound ports are exposed to the public internet. Communication between the public cloud and your private services is initiated from within your network.
*   **Separation of Concerns**:
    *   **GitHub Actions** handles CI: testing, linting, and building container images.
    *   **Jenkins** handles CD: managing production secrets, orchestrating the deployment, and interacting with the live server.
*   **Infrastructure as Code (IaC)**: The entire process is defined in code (`.github/workflows/ci-cd.yml`, `Jenkinsfile`, `deploy.sh`), making it repeatable, version-controlled, and transparent.

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following:

1.  **A Hypervisor**: A server running **Proxmox** or a similar virtualization platform.
2.  **A Private Network Layer**: **Tailscale** installed on your local machine and configured for your account. This will allow seamless, secure access to your VMs.
3.  **A GitHub Repository**: Your application code hosted on GitHub.
4.  **A Container Registry**: We will use **GitHub Container Registry (GHCR)**.
5.  **Application Structure**:
    *   `Dockerfile`s for each service.
    *   A `docker-compose.prod.yml` file designed for production deployments.
    *   A `deploy.sh` script to orchestrate the final rollout on the server.

---

## Step 1: Prepare the Virtual Machine Infrastructure

On your Proxmox server, create three separate, minimal VMs (or LXCs) running a stable Linux distribution like **Ubuntu 22.04 LTS**.

#### VM 1: The Application Server (`app-vm`)
This is where your application will run in production.
*   **Purpose**: Hosts the live Docker containers.
*   **Software**:
    1.  Install **Docker** and the **Docker Compose V2 Plugin**. (Crucially, use V2: `docker compose`, not the legacy `docker-compose`).
    2.  Install **Tailscale** and connect it to your network. Note its private IP.
    3.  Create a standard user (e.g., `app-user`) that will own the application files and be controlled by Jenkins.

#### VM 2: The Jenkins Server (`jenkins-vm`)
This VM will orchestrate the deployment process.
*   **Purpose**: Runs the Jenkins automation server.
*   **Software**:
    1.  Install **Java (JDK 17)**, as required by modern Jenkins versions.
    2.  Install **Jenkins** by following the official installation guide.
    3.  Install **Tailscale** and connect it to your network. Note its private IP.
    4.  Install `git`.

#### VM 3: The GitHub Runner (`github-runner-vm`)
This VM is the secure bridge between GitHub and your private network.
*   **Purpose**: Runs the self-hosted GitHub Actions runner agent.
*   **Software**:
    1.  Install **Docker** and the **Docker Compose V2 Plugin**. The runner needs Docker to build your images.
    2.  Install **Tailscale** and connect it to your network.
    3.  Create a dedicated user for the runner (e.g., `github-runner`).

---

## Step 2: Configure the Self-Hosted GitHub Runner

1.  **Register the Runner in GitHub**:
    *   In your GitHub repository, go to `Settings` > `Actions` > `Runners`.
    *   Click `New self-hosted runner`.
    *   Follow the on-screen instructions to download, configure, and link the runner agent to your repository. **Execute these commands on your `github-runner-vm` as the `github-runner` user.**

2.  **Grant Docker Permissions**: The runner needs to be able to use Docker without `sudo`.
    *   Log into `github-runner-vm` with a user that has `sudo` privileges.
    *   Run `sudo usermod -aG docker github-runner` to add the runner user to the `docker` group.

3.  **Run as a `systemd` Service**: To ensure the runner is always active, run the provided `./svc.sh` script or manually create a `systemd` service file. This makes it persistent across reboots.
    ```bash
    # On github-runner-vm, in the runner's directory
    sudo ./svc.sh install
    sudo ./svc.sh start
    ```

4.  **Verify**: Go back to the GitHub Runners settings page. You should see your new runner with a green "Idle" status.

---

## Step 3: Configure Jenkins for Deployment

1.  **Initial Setup**: Access your Jenkins server at `http://<jenkins-vm-tailscale-ip>:8080` and complete the initial setup.

2.  **Install Essential Plugins**: Go to `Manage Jenkins` > `Plugins` and install:
    *   **Credentials Binding Plugin**: To securely inject secrets into your pipeline.
    *   **SSH Agent Plugin**: To manage SSH keys for connecting to the `app-vm`.

3.  **Create SSH Credentials for Deployment**:
    *   On `jenkins-vm`, generate an SSH key pair for the `jenkins` user: `sudo -u jenkins ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/id_ed25519 -N ""`.
    *   Add the public key (`/var/lib/jenkins/.ssh/id_ed25519.pub`) to the `~/.ssh/authorized_keys` file of the `app-user` on your `app-vm`.
    *   In Jenkins, go to `Manage Jenkins` > `Credentials`, click `(global)` > `Add Credentials`.
        *   **Kind**: `SSH Username with private key`.
        *   **ID**: `app-vm-ssh-key`.
        *   **Username**: `app-user`.
        *   **Private Key**: Select `Enter directly` and paste the contents of the *private* key from `/var/lib/jenkins/.ssh/id_ed25519`.

4.  **Store Application Secrets**: For each secret in your `.env` file (`BOT_TOKEN`, etc.):
    *   Go to `Manage Jenkins` > `Credentials`, click `(global)` > `Add Credentials`.
    *   **Kind**: `Secret text`.
    *   **Secret**: Paste the secret value.
    *   **ID**: Give it a descriptive ID (e.g., `PROD_BOT_TOKEN`). You will use this ID in your pipeline script.

---

## Step 4: Define the Application Logic (Files in Repo)

Your repository needs to contain the logic that defines the pipeline and deployment.

#### 1. The GitHub Actions Workflow ([ci-cd.yml](https://github.com/Ackrome/matplobbot/blob/main/.github/workflows/ci-cd.yml))

This file defines the CI part of the pipeline. It builds the images and triggers Jenkins.


#### 2. The Deployment Script ([deploy.sh](https://github.com/Ackrome/matplobbot/blob/main/deploy.sh))

This script runs on the `app-vm` and performs the final rollout.
*Make sure this script is executable (`chmod +x deploy.sh`).*

#### 3. Production Compose File ([docker-compose.prod.yml](https://github.com/Ackrome/matplobbot/blob/main/docker-compose.prod.yml))

This file defines your production stack. Note the use of variables that will be supplied by the `deploy.sh` script.

---

## Step 5: Create the Jenkins Pipeline Job

This is the final piece that connects the CI and CD stages.

1.  **Add Jenkins Secrets in GitHub**:
    *   In your GitHub repository settings (`Settings` > `Secrets and variables` > `Actions`), add the following secrets:
        *   `JENKINS_URL`: `http://<jenkins-vm-tailscale-ip>:8080`
        *   `JENKINS_USER`: Your Jenkins username.
        *   `JENKINS_TOKEN`: An API token generated for your user in Jenkins.

2.  **Create the Jenkins Job**:
    *   In Jenkins, click `New Item`, name it `matplobbot-deploy` (or match the name in your workflow file), and select `Pipeline`.
    *   In the **Pipeline** section, paste the Groovy [script](https://github.com/Ackrome/matplobbot/blob/main/Jenkinsfile).