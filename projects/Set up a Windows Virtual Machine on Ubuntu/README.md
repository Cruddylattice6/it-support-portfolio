# Practice Lab: Set Up a Windows Virtual Machine on Ubuntu

**Status:** in- progress  
**Environment:** Lenovo model, Intel Core i3 model, Ubuntu version, "puter 2"  
**Purpose:** Check whether the computer can run a Windows virtual machine, then set one up without replacing Ubuntu.

## Scenario

A Windows environment is needed for practice labs, but the home lab computer currently runs Ubuntu. The goal is to check the computer’s resources and, if suitable, install Windows in a virtual machine while keeping Ubuntu as the main operating system.

## Checks to perform

1. Record the processor, virtualization support, memory, and available home-folder storage using `lscpu | grep -E 'Model name|Virtualization'`, `free -h`, and `df -h ~`.
2. Check whether Intel virtualization support (VT-x) is available. If it is not shown, check the computer’s BIOS/UEFI settings before proceeding.
3. Decide whether the computer has enough resources to run both Ubuntu and a Windows virtual machine. Don’t allocate all available memory or storage to the VM.
4. Install GNOME Boxes from Ubuntu Software or with `sudo apt install gnome-boxes`.
5. Obtain a Windows installer ISO from Microsoft and create a virtual machine in GNOME Boxes. Use settings that meet the Windows version’s requirements; don’t bypass installer requirements.
6. Install Windows in the virtual machine and verify that it starts while Ubuntu remains the computer’s main operating system.
7. Record the VM’s assigned processors, memory, and storage. Shut down the VM when finished.

## Results

- **What I observed:** [Record the processor model, virtualization support, memory, and available storage]
- **What I tried:** [List the setup steps you actually completed]
- **Outcome:** [Say whether the Windows VM installed and started; don’t guess]
- **How I verified it:** [Describe how you confirmed Windows and Ubuntu both work]

## What I learned

[Add one or two things you learned about virtualization, your computer’s resources, and what you would check next if the VM did not start.]
