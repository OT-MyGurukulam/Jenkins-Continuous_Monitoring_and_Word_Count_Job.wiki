# Continuous Monitoring and Word Count Job

## Introduction

This wiki provides a step-by-step guide on setting up a Jenkins Job for continuous repository monitoring, with the ability to count the number of words in specified files. The job includes features such as execution history maintenance and notification capabilities.

- Create a Jenkins Job that will monitor a repository if a code has been committed in the last 5 minutes
- Ensure that we maintain only the last 10 executions
- By default, this job should count the number of words in the README.md file
- If a person manually invokes the Job it should ask for a file name and the file name being asked, the job should show the number of words in that file
- Send a notification via email/Slack

## Table of Contents

1. [**Overview**](#overview)
2. [**Prerequisites**](#prerequisites)
3. [**Setting up Jenkins Job**](#setting-up-jenkins-job)
   - [Monitoring Repository](#monitoring-repository)
   - [Execution History](#execution-history)
   - [Default Operation](#default-operation)
   - [Manual Invocation](#manual-invocation)
   - [Notification Configuration](#notification-configuration)
4. [**Testing the Job**](#testing-the-job)
   - [Monitoring Repository](#monitoring-repository-1)
   - [Manual Invocation](#manual-invocation-1)
   - [Notification](#notification)

## Overview

This Jenkins Job is designed to continuously monitor a repository for code commits, counting the words in specified files. It also maintains a history of the last 10 executions and sends notifications via email or Slack.

## Prerequisites

Please make sure that Jenkins is installed and configured. You should have access to the repository you want to monitor.

## Setting up Jenkins Job

1. **Add New Item:**
- Go to Jenkins main page and click on the "New Item" at the left-hand bar of Jenkins

![Add New Item](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7eff23db-cd67-4ffe-b51b-4ecfb4632c1b)

2. **Select Details:**
   - Write the Job Name.
   - Choose "Freestyle Project" as the job type.

![Select Details](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/750f118f-fc63-44d9-943d-18e6864157b0)


3. **Job Configuration:**
   - Add a description for the job.
   - Configure "Discard Old Build":
     - Set the maximum number of days to keep build records.
     - Specify the maximum number of builds to keep.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/a32589b1-1c8e-4e39-b574-bdd751332149)

4. **Parameter Configuration:**
   - Select "Parameter" and choose "String Parameter."
     - Name: Specify the parameter name.
     - Default Value: Set the default file name.
     - Description: Provide a description for the parameter.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/23748bb3-83e1-435a-8e6b-86486694be70)

5. **Source Code Management:**
   - Choose "Git" as the type of version control.
   - Configure repositories:
     - Repository URL: Provide the URL of the repository.
     - Credentials: Provide credentials for the repository (keep as None for public repositories).
     - Branch Specifier: Specify the branch for the operation.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/51f73f57-945b-4b57-bc64-c8e671f1dfa0)

6. **Build Triggers:**
   - Choose "Poll SCM."
   - Specify trigger timings in cron format.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/643338d6-1eaf-4f8b-aa8e-55936177a825)

7. **Build Environment:**
   - Enable "Delete workspace before build starts" to clean up before each build.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/5c7d6344-e3e0-480c-856a-08b4ca7954bc)

8. **Build Steps:**
   - Add a build step and select "Execute Shell" for the shell terminal.
     - Put your code inside the shell.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/a547e807-1a73-4699-be19-48c45a701138)

9. **Post-build Actions:**
   - Add notification for Email/Slack.

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/dd8fce15-c56d-4c37-a3d5-8acef6d22d2b)

10. **Save and Apply:**
   - Click on "Save & Apply."

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/50863fdb-e747-43a0-b493-0858da33ea28)

**Good to GO!**

## Testing the Job
- Test the job for monitoring repository changes, manual invocation, and notification functionalities.
- Now to Build Choose "Build with Parameter"
- Then Give Filename Which you want to count the words (Default Readme.md is Steps)
- Click on Build

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/2aa112ea-7b2a-4c19-bd5a-89c148a2ec8a)

## Conclusion

Congratulations! You have successfully set up a Jenkins Job for continuous monitoring and word count with various configurable options.
