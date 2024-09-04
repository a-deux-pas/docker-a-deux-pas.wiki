Here is the deployment process for the `A deux pas` production environment using Docker Compose. The `docker-compose.test.yml` is used for manual deployment and testing on an AWS EC2 instance. The `docker-compose.yml` is used for automated deployments to an AWS EC2 instance via GitHub Actions, ensuring consistent and streamlined production releases.

## Docker Compose
Docker Compose is used to manage and orchestrate the frontend and backend services. We have two main configurations: one for manual testing in a production-like environment and another for automated production deployments. Both environments share a similar setup, with differences mainly in the Docker image versions used. The configuration connects the frontend and backend services via a custom network to enable communication.
* Frontend and Backend Images: The frontend and backend services use Docker images that are tagged with specific versions, determined by environment variables in `docker-compose.yml` or hardcoded in `docker-compose.test.yml`.
* Networks: services are connected to a custom Docker network (`front-back-network`) to facilitate communication.
* Ports: The frontend is exposed on port `1080` and the backend on port `8081`. These are mapped to ports `80` and `9003` on the host machine, respectively.
* Restart Policy: Both services are configured to always restart if they fail, ensuring high availability.

## Automated Deployment with GitHub Actions
The deployment process to AWS EC2 is fully automated using GitHub Actions. The process is triggered by specific events and involves securely connecting to the EC2 instance, updating the Docker Compose setup, and running the necessary Docker commands.  
The workflow `deploy.yml` is triggered by a `repository_dispatch event`, typically following a new release.
Key Steps:   
* Checkout Code: The workflow begins by checking out the code from the repository.
* Version Management: Depending on whether the frontend or backend is being deployed, the workflow fetches the latest version tags for the respective services.
* SSH Setup: Secure communication with the EC2 instance is established using SSH.
* Docker Permissions: Docker group permissions are set on the EC2 instance to allow the deployment script to execute Docker commands.
* Deployment: The `Docker Compose` file is copied to the EC2 instance, environment variables are set, and the Docker containers are pulled and started using docker-compose.