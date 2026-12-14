# Evaluation Committee Procedures

The procedures listed here specify some aspects of the application process defined [here](./amassador/ambassador_program_outline.md).

>[!Note]
> The information presented here pertains primarily to members of the Evaluation Committee.

## Project Management

Tasks are tracked in the [Ambassador GitHub board](https://github.com/orgs/neonephos/projects/28). The tasks themselves are issues of the [sig-ambassador repository](https://github.com/neonephos/sig-ambassador/issues).

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a5fddae7-632b-43a7-9976-48a9fd269763" />

>[!Warning]
>Nothing on GitHub is private. Refrain from posting personally identifiable information there. See the [privacy](./ambassador/ambassador_privacy.md) for details.

## Ambassador  Process
A broad overview of the ambassador process can be found [in the program outline](./amassador/ambassador_program_outline.md). The ambassador program outline also defines concretes values to the ```Application Period```, which is facilitated once per year. From the point of view of members of the Evaluation Committee, 

```mermaid
flowchart LR
    subgraph DEC["Two months Prior Application Period"]
        R["Collect ambassador preferences of SIGs"]
    end
    subgraph JAN["Until Application Period"]
        P["Prepare application form and criteria"]
    end
    subgraph FEB["Start of Application Period"]
        A["Receive applications"]
    end
    subgraph MAR["End of Application Period"]
        I["Shortlist and interview (20 min)"]
        D["Vote and notify"]
    end

    R --> P --> A --> I --> D
```
