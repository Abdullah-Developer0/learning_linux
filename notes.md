# Note 1

> [Linux Course(Build-in): The Course map](https://claude.ai/artifact/CMJbVDenJGDnS84ZQhgMyz)

### Phaase 1: Unit 01 Linux philosophy and how the OS boots
###### Overview:

* Every distribution uses the same ==Linux kernel==, but they are grouped into a few families by lineage.
* Fedora is a community distribution sponsored by ==Red Hat==
    * **Red Hat family:** 
       * multi distributions, Fedora one of them.
       * tools:`dnf` and `rpm` for packages, `firewalld` ,`SELinux` for mandatory access control, `systemd` for services.
    * **Debian family:** Ubuntu, tools: apt + ufw + appArmor.

    
###### Core Concepts:

* **Linux philosophy:** `Each program does one job and does it well.`
* Everything is file
* A **process** is a running program, manages by kernel, And for each process a number called PID, and the first process in fedora called systemd(takes the number 1)
* the root is a special userk he can do everthing without constraints(its number is 0),and work in user mode.
* the kernel knows users by UID,(don't konws user names,just nu,bers)

* **kernel mode vs user mode:**
    * kernel mode has unrestricted access to the processor & memory
    * user mode sees only a restricted slice of memory and a safe subset of CPU operations
    
* Why? becuase any program maybe doing something wrong, so if the program has unrestricted access to the processor & memory, and then the system memory...

* ==see the picture in the lesson==
 review 2.1

 * programs are in user mode, if one of them need to read a file, the program asks from the kernel using system call
