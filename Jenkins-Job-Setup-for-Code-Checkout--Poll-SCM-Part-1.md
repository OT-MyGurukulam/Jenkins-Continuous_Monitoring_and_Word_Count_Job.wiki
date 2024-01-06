# Jenkins Job Setup

## Problem Statement
- Create a job that will monitor https://github.com/OT-MICROSERVICES/salary-api if there is a code commit and in that case will get executed
- On successful completion of the previous job this job should run the test cases
    - If possible display the test results
- On successful completion of the previous job this job should build the code
    - If possible should show the artefact generated

![image](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/795600b4-7ef0-4609-b36d-a1f190612e52)


# Jenkins Job Setup for Code Checkout Poll SCM Part 1

## Overview

This guide provides step-by-step instructions on setting up a Jenkins job for continuous monitoring of a Git repository. The job will automatically trigger when changes are detected in the repository and perform code checkout, test code, and build artifacts.

## Step 1: Create a New Jenkins Job

Navigate to the Jenkins main page.
1. Click on "New Item" in the left-hand bar.

   ![Create New Item](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7cb94bea-de8f-46dd-bc86-a4caacd6fc27)

3. Provide a meaningful name for the job and select "Freestyle Project" as the job type.

    ![Freestyle Project](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/98a749ad-d1e3-4584-bbe8-56ff4e086fa2)

4. Add a description to provide context for the job.

   ![Job Configuration](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/746eb225-9e15-44e9-b08a-7013a80bfa25)


## Step 2: Configure Job Details

### 2.1 Source Code Management

1. Go to Under "Source Code Management" Section
2. Select "Git" as the type of Version Control System (VCS).
3. Enter the repository URL. (https://github.com/OT-MICROSERVICES/salary-api)
4. Provide credentials for private repositories (For public repositories, keep it as None).
5. Specify the branch to monitor (e.g., master).

   ![Source Code Management](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/192c7864-234b-4295-a634-b57bc65e122e)

## Step 3: Set Build Triggers
1. Go to Build Trigger Option
2. Enable "Poll SCM." Option to use trigger. 
3. Specify the trigger timings in cron format to check for changes in the repository.

   ![Build Triggers](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/cc715279-1523-496d-9da8-a1071aa68b2d)

## Step 4: Save and Apply

1. Click on "Save & Apply" to save the job configuration.

   ![Save and Apply](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/ff720afc-f637-49c0-ab5e-2026c49e2b62)

## Step 5: Build Now and View Build History

1. Click "Build Now" to manually run the job.
2. Check the "Build History" to view the status of the job.

   ![Build Now and Build History](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/29f28c07-d5a5-42fb-97d5-4f7b289fdc66)

## Step 6: View Console Output

1. Click on the job in the "Build History" to view details.
2. Navigate to "Console Output" to see the detailed output of the job.
3. Building workspace: This shows the path where the specific job is being built.

   ![Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/653aebab-3383-4da5-a173-5fbe78e24bbf)

   ![Detail Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/eb8dfbe5-121e-4665-96ef-ffd658fd60ad)


## Conclusion

Congratulations! You have successfully set up a Jenkins job for continuous monitoring. This job will automatically trigger, perform code checkout, run test cases, and build artifacts whenever changes are detected in the Git repository.


# Jenkins Job Setup for Code Test Downstream Part 2

## Overview

This guide is a continuation of the previous one and provides detailed instructions for setting up a Jenkins job for continuous monitoring of a Git repository. The second job, triggered automatically after code checkout, will run in the same workspace and focus on testing the code.

## Step 1: Create a New Jenkins Job

1. Navigate to the Jenkins main page.
2. Click on "New Item" in the left-hand bar.

   ![Create New Item](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7cb94bea-de8f-46dd-bc86-a4caacd6fc27)

3. Provide a meaningful name for the job and select "Freestyle Project" as the job type.

   ![Freestyle Project](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/98a749ad-d1e3-4584-bbe8-56ff4e086fa2)

4. Add a description to provide context for the job.

   ![Job Configuration](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/68704d3a-1d44-469a-b2d0-518a64d50dd7)

5. Configure additional options:
   - General > Advanced: Access advanced options.
   - Use custom workspace: Specify the directory path where the job will run.

   ![Advanced Options](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/b24864d1-001e-4b71-9fbe-0e8d5446086f)

## Step 2: Set Build Triggers and Dependencies

1. Under "Build Trigger," select "Build after other projects are built."
2. Specify the name of the project to watch for changes (Job 1 - Code Checkout).
3. Choose the condition to trigger only if the build is stable.

   ![Build Triggers and Dependencies](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/df0db82f-2429-4cf8-b599-e97ae47d5097)

## Step 3: Add Build Steps

1. In the "Build Steps" section, click "Add build step."
2. Select "Execute Shell" as the shell terminal.
3. Inside the "Execute shell > Command," add the code to test the code.

   ![Add Build Steps](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/2b8de93f-8e62-46a4-97f5-89b4468527c5)

## Step 4: Save and Apply

1. Click on "Save & Apply" to save the job configuration.

   ![Save and Apply](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/ff720afc-f637-49c0-ab5e-2026c49e2b62)

## Step 5: Build Now and View Build History

1. Click "Build Now" to manually run the job.
2. Check the "Build History" to view the status of the job.

   ![Build Now and Build History](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/29f28c07-d5a5-42fb-97d5-4f7b289fdc66)

## Step 6: View Console Output

1. Click on the job in the "Build History" to view details.
2. Navigate to "Console Output" to see the detailed output of the job.
3. The "Building workspace" section shows the path where the specific job is being built.

   ![Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/653aebab-3383-4da5-a173-5fbe78e24bbf)

   ![Detail Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/eb8dfbe5-121e-4665-96ef-ffd658fd60ad)

## Conclusion

Congratulations! You have successfully set up the second Jenkins job for continuous monitoring. This job will automatically trigger, run test cases, and ensure code quality after changes are detected in the Git repository. The two jobs together provide a robust continuous integration and testing pipeline.


# Jenkins Job Setup for Build Artifact Downstream Part 3

## Overview

This guide is the final part of a series, detailing the setup of a Jenkins job for continuous monitoring of a Git repository. The third job, automatically triggered after the successful completion of the code testing job, will run in the same workspace and focus on building and generating the artifact.

## Step 1: Create a New Jenkins Job

1. Navigate to the Jenkins main page.
2. Click on "New Item" in the left-hand bar.

   ![Create New Item](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/7cb94bea-de8f-46dd-bc86-a4caacd6fc27)

3. Provide a meaningful name for the job and select "Freestyle Project" as the job type.

   ![Freestyle Project](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/98a749ad-d1e3-4584-bbe8-56ff4e086fa2)

4. Add a description to provide context for the job.

   ![Job Configuration](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/4be2f18c-2100-4378-9c1d-157ae67e49da)

5. Configure additional options:
   - General > Advanced: Access advanced options.
   - Use custom workspace: Specify the directory path where the job will run.

   ![Advanced Options](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/b24864d1-001e-4b71-9fbe-0e8d5446086f)

## Step 2: Set Build Triggers and Dependencies

1. Under `Build Trigger` select `Build after other projects are built`
2. Specify the name of the project to watch for changes (Job 2 - Code Test).
3. Choose the condition to trigger only if the build is stable.

   ![Build Triggers and Dependencies](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/df0db82f-2429-4cf8-b599-e97ae47d5097)

## Step 3: Add Post-Build Steps

1. Under `Post-build Actions` click on `Add post-build action`.
2. Choose `Archive the artifact`.
3. Files to archive: Give the path/pattern of the package. e.g., (`target/*.jar`).

   ![Post-Build Steps](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/50b76809-2c22-4be1-883a-cf8c8513f94b)

## Step 4: Save and Apply

1. Click on "Save & Apply" to save the job configuration.

   ![Save and Apply](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/ff720afc-f637-49c0-ab5e-2026c49e2b62)

## Step 5: Build Now and View Build History

1. Click "Build Now" to manually run the job.
2. Check the "Build History" to view the status of the job.

   ![Build Now and Build History](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/29f28c07-d5a5-42fb-97d5-4f7b289fdc66)

## Step 6: View Console Output

1. Click on the job in the "Build History" to view details.
2. Navigate to "Console Output" to see the detailed output of the job.
3. The "Building workspace" section shows the path where the specific job is being built.

   ![Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/653aebab-3383-4da5-a173-5fbe78e24bbf)

   ![Detail Console Output](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/eb8dfbe5-121e-4665-96ef-ffd658fd60ad)

## Conclusion

Congratulations! You have successfully set up the third Jenkins job for continuous monitoring. This job will automatically trigger, run test cases, and ensure code quality after changes are detected in the Git repository. The three jobs together create a robust continuous integration and testing pipeline.
