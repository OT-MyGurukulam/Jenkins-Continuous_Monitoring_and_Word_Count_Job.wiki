# Jenkins Job Setup for Continuous Monitoring Part 3

## Overview

This guide is a continuation of the previous one and provides detailed instructions for setting up a Jenkins job for continuous monitoring of a Git repository. The second job, triggered automatically after code checkout, will run in the same workspace and focus on testing the code.
This is my third job which will be automatically triggered when the code test job gets successfully done and it will also run in the same workspace.
This Job will build and generate the artifact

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

1. Under "Build Trigger," select "Build after other projects are built."
2. Specify the name of the project to watch for changes (Job 2 - Code Test).
3. Choose the condition to trigger only if the build is stable.

   ![Build Triggers and Dependencies](https://github.com/OT-MyGurukulam/Jenkins-Continuous_Monitoring_and_Word_Count_Job/assets/135211143/df0db82f-2429-4cf8-b599-e97ae47d5097)

## Step 3: Add Post-Build Steps

1. Under `Post-build Actions` click on `Add post-build action`
2.) Choose `Archive the artifact`
3.) Files to archive: Give the path/pattern of the package. e.g. (`target/*.jar`)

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

Congratulations! You have successfully set up the second Jenkins job for continuous monitoring. This job will automatically trigger, run test cases, and ensure code quality after changes are detected in the Git repository. The two jobs together provide a robust continuous integration and testing pipeline.


