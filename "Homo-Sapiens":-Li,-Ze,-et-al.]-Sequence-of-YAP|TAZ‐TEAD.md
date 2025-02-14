We will study the YAP/TEAD and TAZ/TEAD complexes based on the sequences from: [Li, Ze, et al. "Structural insights into the YAP and TEAD complex." Genes & development 24.3 (2010): 235-240.](https://genesdev.cshlp.org/content/24/3/235.short)).

These sequences are:

 * YAP:
  ```txt
  AGHQIVHVRGDSETDETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPE
  ```

* TAZ:
  ```txt
  PGQQVIHVTQDLDTDLEALFNSVMNPKPSSWRKKILPESFFKEPD
  ```
* TEAD-1
  ```txt
  RSIGTTKLRLVEFSAFLEQQRDPDSYNKHLFVHIGHANHSYSDPLLESVDIRQIYDKFPEKKGGLKELFGKGPQNAFFLVKFWADLNCNIQDDAGAFYGVTSQYESSENMTVTCSTKVCSFGKQVVEKVETEYARFENGRFVYRINRSPMCEYMINFIHKLKHLPEKYMMNSVLENFTILLVVTNRDTQETLLCMACVFEVSNSEHGAQHHIYRLVKD
  ```

These sequences have been input into [AlphaFold](https://deepmind.google/technologies/alphafold/), from which their secondary structure has been obtained.

## YAP
AGHQIVHVRGDSETDETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPE
<p align="center">
  <img src="https://github.com/user-attachments/assets/4d1a47d9-86ec-4b3c-8813-7cec99731891" alt="image" width="400"/>
</p>




## TAZ
PGQQVIHVTQDLDTDLEALFNSVMNPKPSSWRKKILPESFFKEPD
<p align="center">
  <img src="https://github.com/user-attachments/assets/7f002f4b-ffe6-40b0-a263-1e49326c413e" alt="image" width="400"/>
</p>


## TEAD
RSIGTTKLRLVEFSAFLEQQRDPDSYNKHLFVHIGHANHSYSDPLLESVDIRQIYDKFPEKKGGLKELFGKGPQNAFFLVKFWADLNCNIQDDAGAFYGVTSQYESSENMTVTCSTKVCSFGKQVVEKVETEYARFENGRFVYRINRSPMCEYMINFIHKLKHLPEKYMMNSVLENFTILLVVTNRDTQETLLCMACVFEVSNSEHGAQHHIYRLVKD

<p align="center">
  <img src="https://github.com/user-attachments/assets/60ebd16c-c1e7-4df7-b7d5-907ea385195b" alt="image" width="400"/>
</p>



# YAP-TEAD and TAZ-TEAD Complex Construction

## YAP-TEAD
Next, the **YAP-TEAD** complex from *Homo sapiens* (PDB ID: [3KYS](https://www.rcsb.org/structure/3KYS)) was aligned in **PyMOL**.

<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/user-attachments/assets/c07d80cc-1aea-480c-a581-12c8409d8e5e" alt="image" width="400"/>
  <img src="https://github.com/user-attachments/assets/f07bb0f8-a45f-4017-9c8e-b017eba3679f" alt="image" width="400"/>
</div>





## TAZ-TEAD
Similarly, the **TAZ-TEAD** complex from *Homo sapiens* (PDB ID: [5GN0](https://www.rcsb.org/structure/5GN0)) was also aligned in **PyMOL**.

<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/user-attachments/assets/fd1676db-7ea6-4e69-b0a1-7599694732d4" alt="image" width="400"/>
  <img src="https://github.com/user-attachments/assets/2f9cf930-d43d-405f-af9a-73f981eb7549" alt="image" width="400"/>
</div>



The images represent the same complex, but in the second one, two colors are used to distinguish the chains:
- **YAP/TAZ** in **:red_circle: red**
- **TEAD** in **:large_blue_circle: blue**.

# Analysis

Since the full sequence is not being used, the amino acid sequences for each component will start at the following positions:
- **TEAD**: 209
- **YAP**: 50
- **TAZ**: 13

## Matrix Contact:

In this analysis, we calculate the contacts between the different residues (with a cutoff of 8 Å) of the two subunits, YAP/TAZ vs TEAD, normalized over time. This means that if a contact value is 1, it indicates that the residues were in contact throughout the entire trajectory.

<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/user-attachments/assets/f0547221-5ce9-4eb5-a390-b67b3c3fbf8d" alt="image" width="4000"/>
  <img src="https://github.com/user-attachments/assets/0098ef3e-3b65-40c3-aa07-d7013b662bcc" alt="image" width="4000"/>
</div>

## Matrix Hydrogen-Bonds:

In this analysis, we calculate the hydrogen bonds between different residues of the two subunits, YAP/TAZ vs TEAD, normalized over time using [MDAnalysis](https://docs.mdanalysis.org/2.8.0/documentation_pages/analysis/hydrogenbonds.html). A hydrogen bond value of 1 indicates that the residues remained in that interaction throughout the entire trajectory.



<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/user-attachments/assets/698520f3-031e-478e-92c2-641de31a9250" alt="image" width="4000"/>
  <img src="https://github.com/user-attachments/assets/e75cfe41-cc20-415a-8732-9c541d3c2eca" alt="image" width="4000"/>
</div>


## Secondary Structure Representation:
In this section, we used [MDTraj](https://www.mdtraj.org/1.9.8.dev0/index.html) to perform a DSSP analysis of our proteins and represent the dominant secondary structure of our protein over the trajectory, per residue.

### YAP/TEAD



<div style="display: flex; justify-content: center; gap: 20px;">
  <div style="text-align: left;">
    <img src="https://github.com/user-attachments/assets/9b308c58-876e-438e-99f3-7d19d7371c6a" alt="image" width="800"/>
    <p style="text-align: center;">YAP</p>
  </div>
  <div style="text-align: right;">
    <img src="https://github.com/user-attachments/assets/695b4234-deaa-437c-9f58-ca05fe42e0d1" alt="image" width="800"/>
    <p style="text-align: center;">TEAD</p>
  </div>
</div>




### TAZ/TEAD

<div style="display: flex; justify-content: center; gap: 20px;">
  <div style="text-align: left;">
    <img src="https://github.com/user-attachments/assets/40c28f6f-9473-4808-ac9b-18e84d2e60c5" alt="image" width="800"/>
    <p style="text-align: center;">TAZ</p>
  </div>
  <div style="text-align: right;">
    <img src="https://github.com/user-attachments/assets/3f4a3a4a-c1be-4231-93ff-38eb317a0f42" alt="image" width="800"/>
    <p style="text-align: center;">TEAD</p>
  </div>
</div>





