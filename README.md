### Limitations of Standard Windows Mitigations

In newer versions of Windows, mechanisms such as UAC (User Account Control) or NTFS access permissions provide decent protection for system files (`C:\Windows`). A regular program cannot modify the kernel without administrator permission. However, a fundamental problem remains in the Windows architecture—**even ordinary programs run under the user’s account and therefore have the same access to files, such as the home folder** (`C:\Users\Username\`).

Any software launched by a user automatically inherits all of the user’s permissions. The program gains full access to personal files, which opens the door to two critical threats:

- **Session Hijacking:** Browsers and messaging apps (such as Telegram and WhatsApp) store authorization tokens and session cookies in the `AppData` directory. Malicious code does not need administrator privileges—it simply needs to copy these tokens from the home folder to instantly clone the active session on a third-party server.

- **Vulnerability to Ransomware:** Since processes have access to personal files, a virus can freely encrypt documents or photos. Local encryption (e.g., Windows EFS) is ineffective here, as it operates transparently: if a user has access to a file, the process they launch will receive that file already decrypted.

### Why are basic security measures in Windows a compromise?

Fixing these gaps with standard tools hits a hard limit:

1. **Downloading .exe files only from official websites:** This does not protect against supply chain attacks, where hackers compromise the update server for legitimate software. **Additionally, proprietary programs operate as a “black box”— it’s impossible to monitor exactly what they’re doing in the background at any given moment.**

2. **Encrypting application databases:** Even if a messenger’s database is encrypted on disk, a malicious process doesn’t need to decrypt it. It’s enough for it to read the data directly from RAM (Memory Dumping) at the moment when the legitimate application has decrypted it for operation.

3. **Restricting permissions via ACL (Access Control List):** Attempting to manually block programs from modifying or writing to specific user folders turns the system into chaos. Software loses the ability to create caches or configurations and constantly crashes.

### Linux Architectural Advantages

Protecting a system with blurred permission boundaries(like Windows) requires heavy virtualization tools (Hyper-V, Sandboxie), which puts a heavy load on the hardware and is inconvenient for the user.z

In Linux, the approach to security is designed differently from the start. Thanks to the open-source kernel, strict isolation mechanisms have become an integral part of it:

- **Native containerization:** Linux isolates processes without deploying bulky virtual machines. To do this, it uses built-in kernel mechanisms: **namespaces** (process, network, and user isolation) and **cgroups** (hardware resource limits).

- **Mandatory access control (AppArmor / SELinux):** These are security modules that operate directly at the OS kernel level. They subject all programs to strict global rules. Even if a process is compromised or run with superuser (root) privileges, the kernel will instantly block any action (such as attempting to read other users’ files or access the network) that is not explicitly permitted by the application’s security policy.

- **Modern desktop approach:** Although classic Linux “out of the box” also allows processes to access the home directory (`~/`), the modern ecosystem addresses this through package formats like **Flatpak** and **Snap**. They function as sandboxes, allowing the user to strictly limit a specific application’s access to the file system, network, or camera without a virtual kernel
### What's the problem with Linux?

Of course, we shouldn’t idealize Linux. Malicious software does exist for this OS, and as the system evolves, there’s more of it (especially in the server and IoT segments). But the fundamental difference lies in the system’s architecture:

- **The Power of Open Source:** Linux security isn’t locked inside a single corporation that might ignore architectural flaws for years in the name of backward compatibility. Open source allows the global community to see the problem from the inside and create fundamental solutions (such as Flatpak) that integrate into the system “natively,” rather than looking like heavy third-party antivirus programs or “crutches.”

- **Android’s Ingenious Approach (Maximum Isolation):** The best proof of the Linux kernel’s flexibility is Android. Although Google’s final product is quite closed-source, it is based on the Linux kernel. Android developers solved the security problem radically: **every app in the system runs under the name of a separate, virtual “user” (UID)**. For the OS, Telegram and mobile banking are two completely different users. They physically cannot access each other’s memory or folders unless the user has explicitly granted permission.

Windows is probably better suited for gaming or paid licensed software, but for those who are paranoid about the security of their files, it’s not the best system. I think that’s why Linux is the foundation for servers and modern operating systems, and no one is developing a new operating system anymore.
