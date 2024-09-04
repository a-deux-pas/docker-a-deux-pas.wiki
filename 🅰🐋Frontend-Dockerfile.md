Our frontend Dockerfile, located in the frontend repository of our application available [here](https://github.com/a-deux-pas/front-a-deux-pas/blob/dev/Dockerfile), employs a multi-stage build approach to create an optimized Docker image. This image is then deployed using Docker Compose, which is configured to work seamlessly with our backend services hosted on AWS EC2 and RDS. 

### 1. Build Stage
The first stage, named `build`, is crucial for preparing the Angular application for production. It uses a lightweight Node.js image (`node:20-slim`) as a base. This image is chosen for its small size while providing the necessary Node.js environment to build the application.
In this stage:

We first copy `package.json` and `package-lock.json` into the container. This step is strategically placed before copying the rest of the source code to leverage Docker's cache. If these files haven't changed, Docker can reuse the cache for subsequent layers, speeding up the build process.
We run npm ci. This command is preferred over npm install in CI/CD environments as it ensures a more consistent and reproducible installation of dependencies, strictly based on package-lock.json.
After installing dependencies, we copy all the source code into the container.
Finally, we run `npm run` build with the `--configuration production` option. This step compiles the Angular application, optimizes the code, and generates static files ready for production.

### 2. Production Stage
The second stage, which will be the final image, uses Nginx as a web server to host the compiled Angular application. Using the nginx:alpine image is a wise choice as it provides a performant web server in a very lightweight image, thus reducing the final container size.
Key points of this stage:

We create a non-root user (app). This is an essential security practice in containerization, as it limits the privileges of the process running the application, reducing risks in case of container compromise.
We copy the compiled application files, generated in the build stage, into the appropriate directory of the Nginx container. This multi-stage approach allows us to include only the files necessary for execution in the final image, excluding all build tools and source files, significantly reducing the image size.
We also copy a custom Nginx configuration into the container. This step allows fine-tuning of the web server parameters to optimize the performance and security of the Angular application.
Finally, we expose port `1080`, indicating that this is the port on which Nginx will listen for requests. The final command starts Nginx with the specified configuration, thus launching the web server that will serve your Angular application.

This multi-stage approach demonstrates a deep understanding of Docker best practices, creating a final image that is lightweight, secure, and optimized for production.