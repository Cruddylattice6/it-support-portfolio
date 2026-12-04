# Practice Lab: Windows Folder Permissions Troubleshooting

**Status:** Planned  
**Environment:** [Computer and Windows version, or virtual machine]  
**Purpose:** Practice configuring and safely testing folder permissions.

## Scenario

Two test users need different levels of access to a test folder. Alex should be able to view files but not change them. Jordan should be able to view and modify files.

## Checks to perform

1. Create `C:\HelpDeskLab\TeamFiles` and add sample files.
2. Create standard test accounts named `LabAlex` and `LabJordan`.
3. Set `LabAlex` to **Read & execute** and `LabJordan` to **Modify** in the folder’s **Properties → Security** settings.
4. Sign in as each test user and check whether their access matches the scenario.
5. Temporarily remove Jordan’s permission, test access, then restore **Modify** and test again. Keep the existing `SYSTEM` and `Administrators` permissions intact.

## Results

- **What I observed:** [Fill this in after testing]
- **What I tried:** [List the steps you actually took]
- **Outcome:** [Record what each test account could and could not do]
- **How I verified it:** [Describe the test you used]

## What I learned

[Add one or two things you learned, and what you would check next if the access issue continued.]
