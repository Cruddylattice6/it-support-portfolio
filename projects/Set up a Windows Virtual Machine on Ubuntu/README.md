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

- **What I observed:** 11th Gen Intel(R) Core (TM), virtualization support-confirmed, mem 7.1Gib , and 208 GiB available storage
- **What I tried:** 1. Navigate to terminal
-                   2. Run 'lscpu | grep -E 'Model name|Virtualization' model name shown
-                   3. Run free -h and look to /dev/mapper/ubuntu--vg-ubuntu--lv under Avail column
-                   4. Run grep -m1 -o vmx /proc/cpuinfo reply vmx vmx is the CPU flag for Intel VT-x—the processor feature that lets virtualization software run                              virtual machines more efficiently.
-                   5. sudo apt update, sudo apt upgrade intall current updates
-                   6. sudo apt install gnome boxes GNOME Boxes is a straightforward app for creating and opening virtual machines. In your setup, Ubuntu stays the                         host operating system, and Windows runs as a guest inside its own window. You provide a Windows installer ISO; Boxes uses it to set up the virtual                      computer
-                   7.Download the Windows 11 x64 ISO for the VM.
-                   8. Open Boxes and select install from files
-                   9. Select downloads and click windows11_client
-                   10. No KVM
-                   11. test -r /dev/kvm && test -w /dev/kvm && echo "kvm access works" || echo "KVM access denied"  Reply:kvm access works
-                   12. command -v virsh || echo "virsh is not installed
-                   13. virsh -c qemu:///session capabilities helps narrow down whether the “No KVM” message is coming from Boxes’ backend rather than from the CPU or                          KVM device itself.
- 
- **Outcome:** [Say whether the Windows VM installed and started; don’t guess]
- **How I verified it:** [Describe how you confirmed Windows and Ubuntu both work]

## What I learned

[Add one or two things you learned about virtualization, your computer’s resources, and what you would check next if the VM did not start.]
