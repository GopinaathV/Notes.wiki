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