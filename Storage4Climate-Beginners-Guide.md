## 1. Getting Started

- Get a [VSC-account](https://docs.vscentrum.be/accounts/vsc_account.html).
- Request access to relevant project pages and groups
- (Optional, but recommended) Follow the [Linux-intro training](https://hpcleuven.github.io/Linux-intro), look at the [training schedule](https://www.vscentrum.be/vsctraining).
- (Optional, but recommended) Follow the [HPC-intro training](https://hpcleuven.github.io/HPC-intro), look at the [training schedule](https://www.vscentrum.be/vsctraining).
- Follow the [Tutorial](Tutorial).

## 2. Storage4Climate: What it is and what it is not

*<Add a short summary sentence here explaining the purpose of Storage4Climate (e.g., shared infrastructure for climate data storage and compute within the consortium).>*


## 2.1 Consortium Partners

The Storage4Climate consortium consists of multiple research groups across Belgian institutions.

| Account Number | Group        | Institute       | PI                     | Representative        |
|----------------|-------------|-----------------|------------------------|-----------------------|
| 2022_200       | Storage4Climate consortium | -               | -                      | -                     |
| 2022_201       | BCLIMATE    | VUB             | Wim Thiery             | Shannon de Roos       |
| 2022_202       | RCS         | KU Leuven       | Nicole van Lipzig      | Inne Vanderkelen      |
| 2022_203       | RSDA        | KU Leuven       | Gabrielle De Lannoy    | Jonas Mortelmans      |
| 2022_204       | H_CEL       | UGent           | Diego Miralles         | Damián Insua-Costa    |
| 2022_205       | RMIB-UGENT  | RMI & UGent     | Piet Termonia          | Kobe Vandelanotte     |
| 2022_206       | BGLACIER    | VUB             | Harry Zekollari        | Paul Muñoz            |


## 2.2 Tier-1 Compute

*(Describe the Tier-1 compute environment here — e.g., cluster usage, job submission, modules, etc.)*


## 2.3 SCRATCH Overview & File Structure

### Directory Structure

- `project_input/` → Input datasets shared within the project  
- `project_output/` → Results and processed outputs  
- `external/` → External datasets (e.g., downloaded or third-party data)  

### Usage Guidelines

- Use `project_input/` for **read-only shared input data**  
- Store intermediate and final results in `project_output/`  
- Use `external/` for **non-consortium datasets**  

*(Add quotas, cleanup policies, or best practices if relevant.)*


## 2.4 Tier-1 Data (iRODS)

- Describe iRODS usage and purpose  
- Explain directory structure  
- Provide links to documentation and access instructions  


## 3. Platforms & Useful Links

- 🔧 Dashboard for setting up tunnels  
  - [Dashboard – HPC UGent](https://tier1.hpc.ugent.be/pun/sys/dashboard/)

- 📚 Tier-1 Documentation (Hortense)  
  - [HPC-UGent — VSC documentation](https://docs.vscentrum.be/gent/tier1_hortense.html) 

- 💬 Storage4Climate Teams  
  - [Storage4Climate ](https://teams.microsoft.com/l/team/19%3AvRg22FhSEJrAO1gI0x6v_i_qTFHOJIJhipTHPP0pQdQ1%40thread.tacv2/conversations?groupId=bbe6aaf8-47ca-4391-9df0-bd360e7f9252&tenantId=3973589b-9e40-4eb5-800e-b0b6383d1621) 

- 💻 Storage4Climate GitHub Repository  
  - [storage4climate](https://github.com/VUB-HYDR/storage4climate)
 
     - [Resource usage monitoring scripts & figures ](https://github.com/VUB-HYDR/storage4climate/tree/main/check_resource_usage) 
     - [ERA5 download and processing scripts](https://github.com/VUB-HYDR/storage4climate/tree/main/download_scripts_era5)
     - Wiki 
