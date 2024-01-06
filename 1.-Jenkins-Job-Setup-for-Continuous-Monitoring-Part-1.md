# Jenkins Job Setup for Continuous Monitoring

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

1. Go to Under "Source Code Management" Secrion
2. Select "Git" as the type of Version Control System (VCS).
3. Enter the repository URL.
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
