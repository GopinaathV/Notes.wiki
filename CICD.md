In a CI/CD pipeline, artifacts flow through different stages:

**Code Commit (GitHub)**
* Developer pushes code changes to GitHub.

**Build (Jenkins)**
* Jenkins pulls the latest code.
* Builds the application (e.g., creates a .jar, .war, or .zip).
* Stores artifacts in Jenkins Artifact Repository or AWS S3/Nexus/Artifactory.

**Deploy (UDeploy)**
* UrbanCode Deploy picks up the artifact from the repository.
* Deploys it to test, staging, or production environments.

### Feature Implementation
* **Code**
Developers write code on their local machines to implement an app’s functionality.

* **Commit**
Once developers complete a code change, they commit it to the shared source code repository.

* **Continuous Integration**
    * **Build**
    Source code from the repository is compiled into a new build called an “artifact.”

    * **Unit Testing**
    A unit test suite runs to check the input and output of every method and function (unit) in code.

    * **Static Code Analysis**
    Automated static code analysis runs in parallel with unit testing to examine code for syntax errors, duplications, violations of coding guidelines, security problems, or excessive code complexity.


* **Continuous Delivery**
    * **Deployment to QA**
    This stage includes two steps. First, the build is published to the artifact repository. Then it is deployed from the artifact repository to the QA environment so that the QA team can conduct testing activities.

    * **Automated Testing**
    During this stage, all other types of automated tests are executed against the build on the QA environment. For example:

        * Integration tests
        * Regression tests
        * UI tests

    * **Deployment to Staging**
    The same artifact that was deployed to the QA environment is deployed to the staging environment from the artifact repository. Usually, a development team manually initiates deployment to staging once a QA team is satisfied with the quality of the product. Deployment to staging is needed for the business users/clients to verify the product. This stage might also include the following processes:

        * Collecting metrics of the application performance, latency
        * Sending metrics to the monitoring systems
        * Sending logs to the logging system
        * Scanning logs for errors
        * Comparing metrics with goal performance

    * **Deployment to Production** 
    Deploying to production is initiated manually once the client is satisfied with the quality of the release. This stage might also include the same processes as deploying to staging.



![image](https://github.com/user-attachments/assets/5beaffd8-7837-45f1-a588-0432cfe5b14d)
