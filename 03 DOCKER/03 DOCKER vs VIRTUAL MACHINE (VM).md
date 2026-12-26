
### Docker vs Virtual Machine (VM)

| Feature        | Docker Container        | Virtual Machine                 |
| -------------- | ----------------------- | ------------------------------- |
| Virtualization | OS-level virtualization | Hardware-level virtualization   |
| OS             | Shares host OS kernel   | Has its own Guest OS            |
| Size           | Lightweight             | Usually larger                  |
| Startup Time   | Seconds or less         | Usually slower                  |
| Resource Usage | Low                     | High                            |
| Isolation      | Process-level isolation | Stronger isolation              |
| Portability    | Highly portable         | Portable, but typically heavier |
| Management     | Docker Engine           | Hypervisor                      |
| Example        | Docker                  | VMware, AWS EC2                 |


![[Pasted image 20261127225650.png]]

### Key Differences

- **VM:** Each virtual machine runs its own operating system.
- **Docker:** Containers share the host OS kernel.
- **VM:** Requires more resources because each VM includes a Guest OS.
- **Docker:** Lightweight because containers share the host kernel.


### Real-world Example

Suppose you have a Spring Boot application.

- **VM:** Create an Ubuntu VM, install Java, configure dependencies, and deploy the application.
- **Docker:** Package the Spring Boot application and its dependencies into a Docker image and run it as a container.

### Interview Answer

"Docker uses OS-level virtualization to run lightweight containers that share the host OS kernel, whereas virtual machines use a hypervisor to run independent guest operating systems. Docker containers are generally faster to start and consume fewer resources than VMs."