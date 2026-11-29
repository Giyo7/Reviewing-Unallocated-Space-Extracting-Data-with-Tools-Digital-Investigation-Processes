# Reviewing-Unallocated-Space-Extracting-Data-with-Tools-Digital-Investigation-Processes
## AIM:
To review unallocated space in a disk image, extract data using forensic tools, and understand the digital investigation process.
## REQUIREMENTS
- Autopsy or FTK Imager
- Sleuth Kit (TSK)
- Hex Editor (e.g., HxD)
- Operating System: Windows 10/11 or Linux (Kali preferred)
## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Load into Autopsy or Sleuth Kit]
    B --> C[Identify Unallocated Space]
    C --> D[Scan for Data Signatures]
    D --> E[Carve and Recover Files]
    E --> F[Analyze Recovered Data]
    F --> G[Document Findings in Report]
```
## DESIGN STEPS:
### Step 1 (Acquire Evidence Image):
- Obtain the disk image in ```.dd``` or ```.E01``` format from a trusted forensic acquisition process.
- Verify hash values (MD5/SHA256) to maintain integrity.

### Step 2(Load Image into Forensic Tool):
- Open Autopsy or FTK Imager.
- Create a new case and add the evidence image.

### Step 3(Locate Unallocated Space):
- Navigate to the partition structure view.
- Identify sectors not assigned to any partition (unallocated).
### Step 4(Analyze & Carve Data):
- Use built-in data carving tools to search for file signatures (JPEG, DOCX, PDF, etc.).
- Preview carved files for relevance.
  
## PROGRAM:
| Step | Action                     | Tool Used                   | Output                       |
| ---- | -------------------------- | --------------------------- | ---------------------------- |
| 1    | Load disk image            | Autopsy / FTK Imager        | Partition & unallocated view |
| 2    | Identify unallocated space | Autopsy File System View    | Sector ranges                |
| 3    | Data carving               | Autopsy Data Carving Module | Recovered files              |
| 4    | Export evidence            | Autopsy Export Option       | File copies for analysis     |


## OUTPUT:
Unallocated Space Analysis and Extracted Data Report
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/9de53c58-8ed4-4281-b683-62f81000392d" />

<img width="1600" height="898" alt="image" src="https://github.com/user-attachments/assets/a4fc27b8-dea9-49ab-8a49-055ee0f67096" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/059d56cc-5bf3-436d-938e-6474d1531d1c" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/6a38df65-bd0c-45e9-a077-b644f0bac21d" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/35ecbe93-b929-4eff-b81f-b2e53d61c23e" />

<img width="1600" height="779" alt="image" src="https://github.com/user-attachments/assets/1692c15d-7367-45f5-98ed-7106c821da95" />


<img width="1600" height="740" alt="image" src="https://github.com/user-attachments/assets/89cf7104-aadb-4495-ac04-e20de3dde088" />

## RESULT:
The unallocated space was successfully analyzed, data was extracted, and the digital investigation process was followed effectively.

