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
-                   14. identify which version of Boxes is running. Run gnome-boxes --version
-                 **15** changing directions. i found that flatpack can sometimes be used to circumvent gnome-boxes error message "Flatpak lets you run GNOME Boxes in a portable, dependency‑free container, bypassing host‑specific virtualization setup issues and making VM creation more consistent across                                Ubuntu and other Linux systems"
-                   16. sudo apt instal flatpak
-                   17. return to boxes and click create> install from file> downloads> windows 11 client
-                   18. ensure to allocate 4.0 GiB, the windows 11 minimum to the VM
-                   19. select i dont have a product key
-                   20. VM system does not meet windows 11 system requirements- Windows secure boot and TPM                            2.0
-                   21. Attempt to bypass Hardware Check fn+shift+f10, enter regedit
-                   22. Navigate to HKEY_LOCAL_MACHINE\SYSTEM\Setup
-                   23. click setup folder and right click setup
-                   24. Select New> Key name the key Labconfig
-                   25. right-click empty space, select NEW DWORD (32-bit) Value. Name, BypassTMPCheck
-                   26. double-click and change value data from 0 to 1, click okay
-                   27. repeat the proccess for BypassSecureBootCheck and set its value to 1
-                   28. close Command Prompt and go back to windows setup screen, click back once and retry installation check
-                   29. Installation check failed
-                 **30** Changing Directions. Gnome-Boxes may have an internal issue or a compatability issue with current system. Shifting to LXD
-                   31. new approach requires LXD snap, most ubuntu systems already have snap to check, Run snap version
-                   32. install LXD, Run sudo snap install lxd
-                   33. verify install, Run lxd --version
-                   34. initialize lxd, Run lxd init (for beginner setup, accept defaults by pressing enter)
-                   35. verify LXD is working, Run lxc info
-                   36. To proceed with the installation, we need to prepare the downloaded image, by repackaging it with a tool called lxd-imagebuilder. lxd-imagebuilder is an image-building tool for LXC and LXD
-                   37. install lxd-image builder, Run sudo snap install lxd-imagebuilder --classic --edge
-                   38. locate download directory and find windows 11 iso file Run, ls WindowsIsoImage.iso (Changed file name within gui for ease of access)
-                   39. The file is now ready to repackage. during repackaging file name will change to, win11.lxd.iso, Run sudo lxd-imagebuilder repack-windows WindowsIsoImage.iso win11.lxd.iso
-                   40. message “Required tool “hivexregedit” is missing” and “Required tool “wimlib-imagex” is missing”
-                   41.  install all the needed dependencies using the following command: sudo apt-get install -y --no-install-recommends genisoimage libwin-hivex-perl rsync wimtools
-                   42. sudo lxd-imagebuilder repack-windows WindowsIsoImage.iso win11.lxd.iso to reimage and rename iso. Successfuly located driver, mount failed. 
-                   43. Diagnosing Mounting Issue
-                   44. ensure dependencies are installed, (sudo apt-get install -y --no-install-recommends genisoimage libwin-hivex-perl rsync wimtools)
-                   45. Check whether the downloaded driver ISO exists and can be inspected,That /tmp file may be temporary and removed after the failed run. If it’s missing or file doesn’t identify it as an ISO, the bundled/downloaded driver image may be incomplete or invalid, ls -lh /tmp/lxd-imagebuilder/windows/virtio-win.iso, file /tmp/lxd-imagebuilder/windows/virtio-win.iso
-                   46. Results, cruddylattice6@puter2:~/Downloads$ sudo file /tmp/lxd-imagebuilder/windows/virtio-win.iso /tmp/lxd-imagebuilder/windows/virtio-win.iso: empty
-                   47. That confirms the cause: virtio-win.iso is empty (0 bytes), so there’s no filesystem for mount to read. The mount failure then makes lxd-imagebuilder stop.
-                   48. The driver ISO can be downloaded from Fedora’s VirtIO downloads. Try replacing the empty file, sudo wget -O /tmp/lxd-imagebuilder/windows/virtio-win.iso \https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/latest-virtio/virtio-win.iso
-                   49. verify file download. Run, sudo ls -lh /tmp/lxd-imagebuilder/windows/virtio-win.iso this shows the files size, as 837M
-                   50. verify the file download. Run, sudo file /tmp/lxd-imagebuilder/windows/virtio-win.iso is used to examine file, file type confirmed, ISO
-                   51. Re-attempt re-imaging, Run, sudo lxd-imagebuilder repack-windows WindowsIsoImage.iso win11.lxd.iso
-                   52. Successful Re-imaging, verified in download file gui
-                 **53** Creating a VM
-                   54. created a new, empty VM called win11. Run, lxc init win11 --vm --empty
-                   55. the default storage size provided to new VM's is 10GB, which is not enough for windows 11. Increased the size to 50GB. Run, lxc config device override win11 root size=50GiB
-                   56. Set CPU limits, lxc config set win11 limits.cpu=2 limits.memory=4GiB
-                   57. adding a TPM (trusted platform module), one of the things windows requires. called vtpm
-                   58. Run, lxc config device add win11 vtpm tpm path=/dev/tpm0
-                   59. add install media and make it a boot priority so that it boots automatically
-                   60. Run, lxc config device add win11 install disk source=/home/cruddylattice6/Downloads/win11.lxd.iso boot.priority=10
-                   61. Start installer. Run, lxc start win11 --console=vga
-                   62. System message, LXD relies on remote-viewer or spicy to provide VGA console access
-                   63. Run, sudo apt-get install -y --no-install-recommends virt-viewer
-                   64. Run, sudo apt-get install -y --no-install-recommends spice-client-gtk
-                   65. Software is used to display VM screen
-                   66. Worked through windows installation screen, VM closed, reopened with, Run, lxc console win11 --type=vga
-                   67. Network connection required to continue setup. BYpassed, Run, OOBE\BYPASSNRO. VM rebooted and new selection, "i dont have internet" available. 

-                   
-                  
- 
- **Outcome:** [Say whether the Windows VM installed and started; don’t guess]
- **How I verified it:** [Describe how you confirmed Windows and Ubuntu both work]

## What I learned

[Add one or two things you learned about virtualization, your computer’s resources, and what you would check next if the VM did not start.]
