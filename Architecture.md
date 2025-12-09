This page is to explain the architecture of Sysd Manager.

# Basic Architecture
```mermaid
flowchart TD   
    A[SysD Manager] <--> D{"Need 
    privilege 
    elevation"}
    D <--> |No| G(SystemdManager)
    D <--> |Yes| B[proxy]   
    B <--> G 
  
```