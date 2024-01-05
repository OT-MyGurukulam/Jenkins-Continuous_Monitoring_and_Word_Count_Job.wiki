# Setting up Jenkins Job for Continuous Integration and Deployment

## Introduction

This wiki guides you through setting up a Jenkins Job for continuous integration and deployment for the Salary API repository. The job monitors code changes, runs test cases, and builds the code, displaying the generated artifacts.

- Create a job that will monitor https://github.com/OT-MICROSERVICES/salary-api if there is a code commit and in that case will get executed
- On successful completion of the previous job this job should run the test cases
    - If possible display the test results
- On successful completion of the previous job this job should build the code
    - If possible should show the artefact generated

## Prerequisites

Before setting up the Jenkins Job for continuous integration and deployment for the Salary API repository, ensure you have the following prerequisites:

1. **Jenkins Installed:**
   - Ensure that Jenkins is installed on your server or machine. Follow the official [Jenkins installation guide](https://www.jenkins.io/doc/book/installing/) for detailed instructions.

2. **GitHub Repository Access:**
   - Make sure you have access to the [Salary API GitHub repository](https://github.com/OT-MICROSERVICES/salary-api). Obtain the necessary credentials if the repository is private.

3. **GitHub Webhook Setup:**
   - Set up a webhook on the GitHub repository to trigger Jenkins builds on each new commit. Follow the [GitHub webhook documentation](https://docs.github.com/en/developers/webhooks-and-events/webhooks/creating-webhooks) for guidance.

4. **Test Cases and Build Script:**
   - Ensure that the Salary API repository contains the necessary test cases and build script required for the continuous integration and deployment process.

5. **Jenkins Plugins:**
   - Make sure the following Jenkins plugins are installed:
      - Git Plugin: For integrating with Git repositories.
      - GitHub Plugin: For triggering builds with GitHub webhooks.
      - Email Extension Plugin: If you plan to send email notifications.
      - ArtifactArchiver Plugin: For archiving artifacts.

6. **Artifact Repository:**
   - If you intend to store and manage artifacts, ensure that you have a configured artifact repository.

## Table of Contents

1. [**Add New Jenkins Job**](#add-new-jenkins-job)
2. [**Select Job Details**](#select-job-details)
3. [**Configure Source Code Management**](#configure-source-code-management)
4. [**Set Build Triggers**](#set-build-triggers)
5. [**Build Steps**](#build-steps)
6. [**Post-build Actions**](#post-build-actions)
7. [**Save and Apply**](#save-and-apply)
8. [**Testing the Job**](#testing-the-job)
9. [**Job Results**](#job-results)

## 1. Add New Item

- Navigate to the Jenkins main page.
- Click on "New Item" in the left-hand bar of Jenkins.

![Add New Item](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7eff23db-cd67-4ffe-b51b-4ecfb4632c1b)

## 2. Select Details

- Provide a descriptive Job Name.
- Choose "Freestyle Project" as the job type.

![Select Details](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/750f118f-fc63-44d9-943d-18e6864157b0)

## 3. Source Code Management

- Select "Git" as the version control system.
- Configure repository details:
  - Repository URL: Provide the URL of the repository.
  - Credentials: Provide repository credentials (None for public repositories).
  - Branch Specifier: Specify the branch for the operation.

![Source Code Management](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/51f73f57-945b-4b57-bc64-c8e671f1dfa0)

## 4. Build Trigger

- Choose the trigger option:
  - Build after other projects are built (Select a project for build dependency).
    - Trigger only if the build is stable.
  - Hook Type: Choose GitHub Hook to build on every new commit.

![Build Trigger](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/5873bc10-edd5-4e57-8db2-afc10119a90e)

## 5. Build Steps

- Add a build step:
  - Choose "Execute Shell" for the shell terminal.
  - Add the relevant code inside the shell for your build process.

![Build Steps](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7f13f51a-57ad-46d0-a6f6-59b11c08caad)

## 6. Post-build Actions

- Add post-build action:
  - Choose "Archive the artifacts" to archive the generated artifacts.
  - Files to archive: Provide the package path/pattern.

![Post-build Actions](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/22415169-b9e5-4ec6-a9ba-8d473e1e5dc2)

## 7. Save & Apply

- Click on "Save & Apply" to save the Jenkins job configuration.

## Testing the Job

- The job is automatically triggered after the upstream job is successfully built.
- It is also triggered by a webhook on new commits.
- Manual triggering: Click on "Build" to manually trigger the job.

## Result

After the build, the following information is displayed:

- Upstream projects: Displays dependency projects.
- Generated Package: Displays the generated artifact - `salary-release-0.1.0.tar`.

![Result](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/eb58e1b1-cbdd-48ab-8533-6dd31b84ab1b)
