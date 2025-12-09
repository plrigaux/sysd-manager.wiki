This page is to explain the architecture of Sysd Manager.


```mermaid
flowchart LR

A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```
** Test
```mermaid
flowchart TD   
    A[SysD Manager] <--> D{need privilege elevation}
    D <--> |No| G(SystemManager)
    D <--> |Yes| B[proxy]   
    B <--> G 
```