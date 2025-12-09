test
```mermaid
flowchart LR

A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```
** Test
```mermaid
graph TD;
        A-->B;
        A-->C;
        B-->D;
        C-->D;
```