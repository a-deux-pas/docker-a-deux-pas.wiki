Our backend Dockerfile, located in the backend repository of our application available [here](https://github.com/a-deux-pas/back-a-deux-pas/blob/dev/Dockerfile), is carefully structured to create an optimized and secure image. This image is then deployed using Docker Compose, which is configured to work seamlessly with our frontend services hosted on AWS EC2 and RDS. Here's a breakdown of the backend Dockerfile key components:

## 1. Base Image
We start with `eclipse-temurin:21-jre` as our base image. Eclipse Temurin is an OpenJDK distribution maintained by the Eclipse Foundation, known for its stability and performance. Choosing the `21 LTS` (Long Term Support) version ensures long-term support and regular security updates. By using the JRE (Java Runtime Environment) instead of the full JDK, we reduce the final image size, including only the components necessary for running the application.

## 2. Environment Configuration
We define several arguments (`APP_NAME`, `APP_VERSION`, `APP_UID`) allowing flexible image customization. This approach is particularly useful in CI/CD contexts, where these values can be easily modified during image build.

## 3. Security and Best Practices
A crucial step is creating a non-root user (app-user). This security practice is essential in containerization as it limits the privileges of the process running the application. In case of container compromise, potential damage is thus limited.
Changing the user (`USER app-user`) and setting the working directory (`WORKDIR /app`) ensure that all subsequent operations are performed with restricted privileges in an appropriate location.

## 4. Application Deployment
We copy the Spring Boot application JAR file using the COPY instruction, ensuring correct permissions are applied (`--chown=${APP_UID}:${APP_UID}`). This approach guarantees that the application is accessible and executable by the non-root user.

## 5. Data Management
Configuring volumes (`VOLUME /app /tmp`) is important for data management. It allows data and temporary files to persist between container restarts, crucial for many Spring Boot applications, especially for storing uploaded files or logs.

## 6. Environment Variables and Execution
We define environment variables `APP_NAME` and `APP_VERSION`, allowing flexibility in application execution and facilitating version management.
The execution command (`CMD`) is configured to launch the Java application with appropriate parameters. Using `sh -c` provides greater flexibility in the startup command, potentially allowing additional parameters to be added at runtime.

## 7. Port Exposure
Finally, the `EXPOSE 8081` instruction indicates that the application will listen on port `8081`. While this instruction is primarily documentary (it doesn't actually open the port), it's useful for image users and certain Docker tools.

This Dockerfile demonstrates a deep understanding of Docker best practices, creating a final image that is secure, optimized, and ready for production use.