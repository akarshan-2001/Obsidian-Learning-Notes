

A Virtual Machine (VM) is a software-based computer that runs inside a physical computer (Host) and behaves like an independent physical machine.

It uses the host's CPU, RAM, storage, and network resources to run its own operating system and applications in an isolated environment.

### How It Works

- **Hypervisor:** Software layer responsible for creating, running, and managing virtual machines.
  
- **Host Machine:** The physical computer that provides hardware resources.
  
- **Guest Machine:** A virtual machine running its own operating system and applications.
  
- **Isolation:** Each VM operates independently. Issues inside one VM generally do not affect other VMs.

### Architecture

![[Pasted image 20261127224632.png]]



### Key Points

- Each VM has its own Guest OS.
- Multiple VMs can run on a single physical machine.
- Provides strong isolation.
- Consumes more resources than Docker containers.
- Takes longer to start compared to docker containers.

### Examples :

	Running LINUX OS inside a Windows machine using VirtualBox.
	
	AWS EC2 – Virtual servers provided by Amazon Web Services.
