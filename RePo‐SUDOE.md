In this project we are going to use the following sequences: 

## For TEAD:

### His-TEV-hTEAD4 (approx. 210-427)

```
HHHHHHENLYFQGRSVASSKLWMLEFSAFLEQQQDPDTYNKHLFVHIGQSSPSYSDPYLEAVDIRQIYDKFPEKKGGLKDLFERGPSNAFFLVKFWADLNTNIEDEGSSFYGVSSQYESPENMIITCSTKVCSFGKQVVEKVETEYARYENGHYSYRIHRSPLCEYMINFIHKLKHLPEKYMMNSVLENFTILQVVTNRDTQETLLCIAYVFEVSASEHGAQHHIYRLVKE
```



| ![Descripción de la imagen](https://github.com/user-attachments/assets/c81c9f59-9f9d-4577-b290-97cb4a901493) |
|:--:|
| *His-TEV-hTEAD4* |


### His-TEAD4 (approx. 210-427)

```
HHHHHHRSVASSKLWMLEFSAFLEQQQDPDTYNKHLFVHIGQSSPSYSDPYLEAVDIRQIYDKFPEKKGGLKDLFERGPSNAFFLVKFWADLNTNIEDEGSSFYGVSSQYESPENMIITCSTKVCSFGKQVVEKVETEYARYENGHYSYRIHRSPLCEYMINFIHKLKHLPEKYMMNSVLENFTILQVVTNRDTQETLLCIAYVFEVSASEHGAQHHIYRLVKE
```

| ![Descripción de la imagen](https://github.com/user-attachments/assets/f8caa241-4763-4f5a-bcad-679d4f6a0d48) |
|:--:|
| *His-TEAD4* |

## For YAP:

### His-TEV-hYAP (approx. 50-100) YAP1_HUMAN

```
HHHHHHENLYFQGAGHQIVHVRGDSETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPE
```
| ![Descripción de la imagen](https://github.com/user-attachments/assets/a00c31c6-62a1-4c62-9c46-17947432e0ac) |
|:--:|
| *His-TEV-hYAP* |

And 

### His-YAP (approx. 50-100)

```
HHHHHHAGHQIVHVRGDSETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPE
```
In the first step, we input the sequences into AlphaFold, obtaining .cif files, which were then converted to .pdb format. Subsequently, two YAP-TEAD complexes were formed: one corresponding to YAP-TEAD with TEV and another with the sequences that do not contain it. These complexes were generated based on alignment with the 3KYS structure from the PDB.


| ![Descripción de la imagen](https://github.com/user-attachments/assets/cc3d2bd2-b6e1-42e4-a4e9-daef50e544c9) |
|:--:|
| *His-YAP* |

# YAP-TEAD Free Simulation
Here, we present the results of the free Molecular Dynamic simulations starting with the complex formed in a water-box.

## His-TEV-hYAP/hTEAD4

![tev](https://github.com/user-attachments/assets/21ce56bd-73fc-4a10-b3c7-abf95d59f985)

- **YAP** in **:red_circle: red**
- **TEAD** in **:large_blue_circle: blue**.

We have started studying the stability of the complex formed with the typical RMSD and RMSF analyses. 



<p align="center">
    <img src="https://github.com/user-attachments/assets/05161df8-dcdc-4a80-baaa-8f26e6be2fa1" alt="RMSD" width="800">

</p>


| <img src="https://github.com/user-attachments/assets/c3019618-de4b-47b8-aa09-8bd557d0ff34" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/c26b3aed-ef21-4ebc-97ab-6cb31694fa41" alt="DSSP" width="600"> |
|:--:|:--:|
| *RMSF TEAD* | *RMSF YAP* |


After the stability analysis we have calculated the contact matrix between the two subunits (TEAD vs. YAP) in the last two subunits... ns

| ![Descripción de la imagen](https://github.com/user-attachments/assets/bc0d5b15-c6b7-4fe2-9b3b-016b30a31864) |
|:--:|
| *Contact Map* | 

Where the highest activity (between alpha carbons of the protein) is found between residues 43-52 of YAP and 317-361 of TEAD.

On the other hand, we have obtained the time evolution between contacts of the two subunits as well as the distance between their centers of masses.

| <img src="https://github.com/user-attachments/assets/58b8006d-bd57-4e51-84cc-472d5ec18194" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/42b65b09-5366-4a36-a47e-ccec0170c0cb" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com YAP-TEAD vs Time* | *Contacts between com YAP-TEAD* |

Finally, we have studied the evolution of the secondary structure of our subunits, by means of the average % along the secondary structure trajectory per residue:
| ![Descripción de la imagen](https://github.com/user-attachments/assets/6f17dbd0-d195-4f13-aceb-3b83097cf9a4) |
|:--:|
| *% SS per residue: TEAD* |


| ![Descripción de la imagen](https://github.com/user-attachments/assets/2a6feb06-5b80-4693-a8d6-107a2e1900c5) |
|:--:|
| *% SS  per residue: YAP* |


 As well as the dssp analysis:


| <img src="https://github.com/user-attachments/assets/70a23918-26f9-4d3d-b529-20ac45a9a10a" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/f47c1b51-d682-4a00-b661-8aeb7b1baee2" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |



## His-YAP/TEAD4

![no-tev](https://github.com/user-attachments/assets/4e6e4e5d-4f7d-4d15-a6d1-dbe8085f4449)

- **YAP** in **:red_circle: red**
- **TEAD** in **:large_blue_circle: blue**.

| ![Descripción de la imagen](https://github.com/user-attachments/assets/78a6f09b-35d2-4938-b6a1-72b5e353ffa55) |
|:--:|
| *Contact Map* |





| <img src="https://github.com/user-attachments/assets/91231036-6614-4911-9f65-275e62c05da9" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/42250738-d55e-4fae-8681-f8eb4bc9ef69" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com YAP-TEAD vs Time* | *Contacts between com YAP-TEAD* |




| ![Descripción de la imagen](https://github.com/user-attachments/assets/3b2227e5-0955-4ebd-b4fa-96af60b0890a) |
|:--:|
| *DSSP TEAD* |


| ![Descripción de la imagen](https://github.com/user-attachments/assets/f41d46aa-eca6-4f45-ac37-9a18b3475094) |
|:--:|
| *DSSP YAP* |










# Ligands Simulations:

Leveraging the advanced capabilities of VINA software, we conducted comprehensive docking studies with a variety of drugs targeting our YAP/TEAD complex. This was followed by an unrestrained molecular dynamics simulation, which revealed insightful details about the complex’s dynamic behavior and binding stability.

## Yap-targeting molecules

### ⭐ <u>Verteporfin</u>

<p align="center">
    <img src="https://github.com/user-attachments/assets/6330ed45-3332-46c0-9822-8a47744dbeca" alt="Distances" width="300">
    <img src="https://github.com/user-attachments/assets/f4e0997d-c7cf-4b23-8aa7-9af75a63d41f" alt="Distances" width="300">
</p>

| ![Descripción de la imagen](https://github.com/user-attachments/assets/927cec07-0b6d-4b0d-9cb8-c254d556b648) |
|:--:|
| [From: Wei, Changran & Li, Xiangqi. (2020). Determination of the migration effect and molecular docking of verteporfin in different subtypes of breast cancer cells. Molecular Medicine Reports. 22. 10.3892/mmr.2020.11482.](https://www.researchgate.net/publication/344090103_Determination_of_the_migration_effect_and_molecular_docking_of_verteporfin_in_different_subtypes_of_breast_cancer_cells) |




#### ⟶  His-TEV-hYAP/hTEAD4

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/4edcb68c-d6c3-4b5f-a298-6fd6b8005172" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/01cf44b5-4c15-4de4-bc14-1335627e6afe" alt="YAP" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Verteporfin</b></td>
    <td align="center"><b>Ligand binding to YAP</b></td>
  </tr>
</table>



##### 📊 Analysis:

| <img src="https://github.com/user-attachments/assets/1f415c0b-f1d4-4178-b8f6-f13dbfa94e17" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/3f81e8c6-6751-4296-b013-38ae7d740af2" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

###### Matrix Contacts

<img src="https://github.com/user-attachments/assets/861f0b9e-d0ec-4ef4-864b-19bd5ea4487b" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/c86eb10f-352d-4aa6-8b3e-2db065e5e21a" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/11d58be1-6035-44f9-a2f0-2a214c2718de" alt="LIG-YAP" width="1000">

#### ⟶  His-YAP/TEAD4


<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/90fc2f70-de31-4bb8-96ad-be705602ae69" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b150e98b-8735-4c17-b91a-4e08e999148d" alt="YAP" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Verteporfin</b></td>
    <td align="center"><b>Ligand binding to YAP</b></td>
  </tr>
</table>

##### 📊 Analysis:

| <img src="https://github.com/user-attachments/assets/8a1a5d79-5acc-408a-8ded-4da52627beab" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/4be9690b-f38f-464f-98ce-5078c2ba2f5b" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

###### Matrix Contacts

<img src="https://github.com/user-attachments/assets/48d592a6-372c-44e3-a6b1-7db2b8c1f3a2" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/25e1c9f2-e4a8-4154-97b3-82001619eb97" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/bae76c50-2ae2-4f81-afe8-62123fcfa7a2" alt="LIG-YAP" width="1000">


### ⭐ <u>Di-hidroergotamin</u>


#### ⟶  His-TEV-hYAP/hTEAD4

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/fef333e4-4e27-4737-ba7d-56bb0e9d9271" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/3d03c334-4b97-4204-a33c-03ae5b11123c" alt="YAP" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Di-hidroergotamina</b></td>
    <td align="center"><b>Ligand binding to YAP</b></td>
  </tr>
</table>

##### 📊 Analysis:

| <img src="https://github.com/user-attachments/assets/92e9d147-939f-405c-aa06-e63f9a674aec" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/ac777031-22f6-4618-a053-89cf5e2349d5" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

| <img src="https://github.com/user-attachments/assets/33f41fe5-9299-4fa2-b927-03a964d809fc" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/7b9249fb-b43f-4c77-a5cd-bba81db5827a" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix  Contacts

<img src="https://github.com/user-attachments/assets/c762aafc-26b0-4efd-8529-82bcdc6f961c" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/75170006-66a1-4a83-aa6f-231142904830" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/7194b2a7-01d6-4cc2-a34c-94222254128d" alt="LIG-YAP" width="1000">




#### ⟶  His-YAP/TEAD4


<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e7a529c7-dfd9-4ecb-bf6e-9d87dbce051b" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/a03b210d-5e68-40c1-b79a-83322e274a5e" alt="YAP" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Di-hidroergotamina</b></td>
    <td align="center"><b>Ligand binding to YAP</b></td>
  </tr>
</table>



##### 📊 Analysis:

| <img src="" alt="Distances" width="600"> | <img src="" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="" alt="DSSP" width="600"> | <img src="" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="" alt="YAP-TEAD" width="1000">
<img src="" alt="LIG-TEAD" width="1000">
<img src="" alt="LIG-YAP" width="1000">



## TEAD-targeting 1, 2 or 3 binding sites

### ⭐ <u> BS 3 :  15-AA peptide</u>

The [peptide](https://www.sciencedirect.com/science/article/pii/S0960894X19304020) selected was: XPWRLRKXPDSFAKEPX from  [6Q36](https://www.rcsb.org/structure/6Q36) 
![Screenshot from 2025-03-24 10-31-21](https://github.com/user-attachments/assets/9c1115cd-2919-4ec7-b906-cdafcb706ec0)




##### 📊 Analysis His-TEV-hYAP/hTEAD4:

| <img src="https://github.com/user-attachments/assets/df37715f-a326-4539-af6a-0ea6bcee3a28" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/fe6d2fca-4301-4fcd-87bd-badf9db0414b" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/72c6db50-3c88-42d5-a916-66d1213c8aa2" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/c28573f2-d541-4710-942c-3c1a2a0e92a9" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/f1c335fa-1522-4734-a75f-4c371d7714af" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/835c42e5-dc5d-414c-ac7b-4e6c4978d52d" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/8dafbd3b-07c2-4d1a-ab23-42395f0301ee" alt="LIG-YAP" width="1000">


##### 📊 Analysis His-hYAP/TEAD4:


| <img src="https://github.com/user-attachments/assets/87e6f1ec-43f5-4797-9662-d4cb26ef73df" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/b00c04f1-845b-4e37-b89c-e402f54d4a7c" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/7d756ba8-c04b-4d66-8eb5-e5ea24c9c07c" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/449c4187-10c4-4bf4-9406-4dd31e8fa20f" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/1d99bb6e-1c34-4356-9869-9f2a9726355c" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/0ea7920f-5d34-4578-af19-9df443fb0e7e" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/0ce33e25-3236-4565-9b52-f399021d0a47" alt="LIG-YAP" width="1000">





### ⭐ <u>BS 3 :  Inventiva patent-22</u>




#### ⟶ His-TEV-hYAP/hTEAD4



<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/aa447234-3bca-4d95-b3b9-7afffcca5aa2" alt="LIGAND Inventiva" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/ae3662af-2216-4807-b64f-258466bcf2ae" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Inventiva patent-22</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>
In this structure, our blind docking seems to place it in the central pocket, but in the next one, it is right with the binding site 3.

##### 📊 Analysis:


| <img src="https://github.com/user-attachments/assets/99830c7b-f0bd-430a-9aae-b949a4d2c1e6" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/e84af05e-7d62-4f63-ab29-1aad5d4cd46b" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

###### Matrix Contacts

<img src="https://github.com/user-attachments/assets/788d87c8-b03b-4efb-b92e-5d5b84561c4a" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/e420d733-b678-41aa-b632-4cfc24f088b0" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/70009111-42c9-4f35-84c7-3c3107c17400" alt="LIG-YAP" width="1000">





#### ⟶ His-YAP/TEAD4
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/bd15c95b-3e9e-48d6-9cf0-abc4a051fe75" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/8eb71a52-1b6c-4ec4-899d-aaf006135359" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Inventiva patent-22</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>



##### 📊 Analysis:



| <img src="https://github.com/user-attachments/assets/a71d5e51-cf28-4e50-9dc1-801c71777cb1" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/f938ed3d-ab70-4169-adb2-56b6aa86233a" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

###### Matrix Contacts




<img src="https://github.com/user-attachments/assets/3aad35a4-7201-4297-8b76-0aa95095b197" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/3d6ed87a-d888-4684-951c-cd8d5a543735" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/aee3f5c4-5fec-4eb3-a69e-29528fc3682c" alt="LIG-YAP" width="1000">










### ⭐ <u>BS 2: Conivaptan</u>

#### ⟶ His-TEV-hYAP/hTEAD4


Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c7f75347-8e8e-4cb0-909b-5d7a7e803666" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/09287b1f-f7ac-48a7-a8e2-6ff78aca5943" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Conivaptan</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:


| <img src="https://github.com/user-attachments/assets/47c295b0-891b-4f1a-9670-6d1f2f6ee908" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/6bc43dae-77b2-4c31-9c76-1f72bdcc1274" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |




| <img src="https://github.com/user-attachments/assets/b0b81378-863e-4bfb-a46e-bb2fc56928be" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/6554037c-7fa2-43c8-b17a-155388e67301" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts

<img src="https://github.com/user-attachments/assets/ffeb8a3f-d0f3-4be7-b33e-514759b406c9" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/3184815f-13e2-45a6-9dc2-f5c8a2d17839" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/65cdab0d-c381-48ff-aa5e-4dc6ee1ced41" alt="LIG-YAP" width="1000">


#### ⟶ His-YAP/TEAD4

Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e16a59c8-63a8-4b84-afb7-0c816c8ecfb5" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0d031218-7763-41b8-ab2b-85d6b6beda00" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Conivaptan</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:



| <img src="https://github.com/user-attachments/assets/0bbd6e07-2deb-4425-b877-7f5ee328c5c3" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/6fc19c22-e349-48dd-8a0b-753d6705c02e" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/97a301c2-4b83-444f-a84d-05ec04ef3a8a" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/d896521f-fe65-4dbd-ba6b-95e1dde44fba" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/0f2e4b4f-ef16-4d98-87c6-8a933e2139b7" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/0b17a1d2-ff26-43c2-a110-53bdf150fade" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/bff9ffc8-f91e-4c38-ae31-eae3e1a1bf09" alt="LIG-YAP" width="1000">



### ⭐ <u>BS 2: tricyclic compound 42</u>

#### ⟶ His-TEV-hYAP/hTEAD4

Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: tricyclic compound 42</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>



#### ⟶ His-YAP/TEAD4

Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: tricyclic compound 42</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:
| <img src="" alt="Distances" width="600"> | <img src="" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="" alt="DSSP" width="600"> | <img src="" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="" alt="YAP-TEAD" width="1000">
<img src="" alt="LIG-TEAD" width="1000">
<img src="" alt="LIG-YAP" width="1000">



### ⭐ <u>BS 3: IAG933</u>
#### ⟶ His-TEV-hYAP/hTEAD4


Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b51d54f3-7bd1-43ce-9ae3-321818a9264b" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/20a22a78-bfbc-43a6-a913-be5c8f6d603d" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: IAG933</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>



#### ⟶ His-YAP/TEAD4



Doing a 2D docking representation: 
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/79857c17-79f0-4f08-b674-0f2e1391b3ce" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e125da32-43f2-481f-aa7a-57e8b9d4a4a9" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: IAG933</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:
| <img src="" alt="Distances" width="600"> | <img src="" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="" alt="DSSP" width="600"> | <img src="" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="" alt="YAP-TEAD" width="1000">
<img src="" alt="LIG-TEAD" width="1000">
<img src="" alt="LIG-YAP" width="1000">





## TEAD-targeting hydrophobic pocket : allosteric PPID






###  ⭐ <u>K-975</u>







<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/612dbc46-bea6-4cfd-a4f3-6b01ecc24566" alt="LIGAND" width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/2a0b6e05-5267-45ce-bf54-68ce3b79e6cc" alt="TEV" width="1000">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/8f8428a5-8d50-4bfa-a980-36ba848eb052" alt="NOT-TEV" width="1000">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND</b></td>
    <td align="center"><b>His-TEV-hYAP/hTEAD4</b></td>
    <td align="center"><b>His-YAP/TEAD4</b></td>
  </tr>
</table>


#### ⟶ His-TEV-hYAP/hTEAD4

Doing a 2D docking representation: 

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/42f03f24-dc36-415c-9584-b99c74a38ae7" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c2b06763-057c-4ada-a9a0-26780602408b" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: K-975</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:



| <img src="https://github.com/user-attachments/assets/78b4f1ea-8c23-4754-a47a-b48298d6f351" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/4c494f63-3d64-48c3-a339-2481786835af" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/ff847795-4033-4521-b89c-ccc6e04a94df" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/ff33a737-5439-4a8a-bf51-37d0cf9bc43a" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts

<img src="https://github.com/user-attachments/assets/5aad4e78-6d29-4bc3-b9a8-d00e25b568c5" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/bcd0de93-aa9e-45fa-819a-d62c303da769" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/ba91f154-9bbc-457e-b391-5f8a31c86674" alt="LIG-YAP" width="1000">


#### ⟶ His-YAP/TEAD4

Doing a 2D docking representation: 

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/84f30fc3-b8cf-4515-9d6a-c0f59ae889bb" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/de63e2e3-0575-4cf8-922b-2dc4481ed666" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: K-975</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:



| <img src="https://github.com/user-attachments/assets/27cfdb56-36f4-495d-a2ea-24c9a6bd26cf" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/34b02407-21af-4a46-a9fa-462cc61cc70e" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/8a55b64f-9f30-427b-b03d-47a53768a816" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/9e472c22-66a4-474d-bbbd-e60498afdcb5" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/e6ec69bf-b1ab-4748-bc60-12944e1d01c9" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/2242a636-96a6-4a58-bcee-1a4221db167c" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/56232455-0d00-4aab-89cd-70a5b278c05d" alt="LIG-YAP" width="1000">

### ⭐ <u>TED-347</u>




<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/07252227-e93d-437c-841d-fb5a376288b9" alt="LIGAND" width="300">
    </td>
    <td align="center">
      <img src="" alt="TEV" width="1000">
    </td>
    <td align="center">
      <img src="" alt="NOT-TEV" width="1000">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND</b></td>
    <td align="center"><b>His-TEV-hYAP/hTEAD4</b></td>
    <td align="center"><b>His-YAP/TEAD4</b></td>
  </tr>
</table>

#### ⟶ His-TEV-hYAP/hTEAD4

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f1f449e4-5594-4915-88a3-ada1e22c7b32" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/1108d45c-1e80-4e6e-9a46-2b8643e3ed48" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: TED-347</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>









##### 📊 Analysis:
| <img src="https://github.com/user-attachments/assets/afb062e9-2bbf-4059-8277-85bb72bd2edc" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/ab2aca81-074c-44d6-bba2-90b9402b4061" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/e5634493-217f-4490-90ba-461c30cbfaf3" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/9bea7f58-39a6-485a-a150-8026e86a454f" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/5b878121-af04-4f6a-b37d-4bbc460c3a06" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/ae4e2e8d-2052-4247-bdd3-1c722ddde64c" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/24a01b97-6658-45b6-b82c-ffcc938ad67d" alt="LIG-YAP" width="1000">

#### ⟶ His-YAP/TEAD4


<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/fdb98932-b5de-4ebb-b210-103568dfa002" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5a3f790e-e44a-45f1-a149-1417073664d6" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: TED-347</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>



##### 📊 Analysis:
| <img src="https://github.com/user-attachments/assets/e69b23d6-eb31-4f16-af07-3dd80dd6337c" alt="Distances" width="600"> | <img src="https://github.com/user-attachments/assets/4a503504-d527-4cca-bc96-2687d6cd3def" alt="Contacts" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |


| <img src="https://github.com/user-attachments/assets/4c95149f-956e-46ec-a892-2ea027be86ea" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/bf691228-8277-481d-a80c-8b46b952f20c" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |

###### Matrix Contacts
<img src="https://github.com/user-attachments/assets/e22fa3d4-f42b-4359-b1c7-b5712c994a37" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/df58845c-b2f0-4ae4-82df-59ba92a8857e" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/c71c0d53-6033-4c08-9776-d47210da1801" alt="LIG-YAP" width="1000">






### ⭐ <u>Flufenamic acid</u>

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/9f20fea0-69b5-4775-ad9e-da0d2c2494c1" alt="LIGAND" width="300">
    </td>
    <td align="center">
      <img src="" alt="TEV" width="1000">
    </td>
    <td align="center">
      <img src="" alt="NOT-TEV" width="1000">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND</b></td>
    <td align="center"><b>His-TEV-hYAP/hTEAD4</b></td>
    <td align="center"><b>His-YAP/TEAD4</b></td>
  </tr>
</table>


#### ⟶ His-TEV-hYAP/hTEAD4
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/86a59424-c3c9-45f8-9af6-a1c333a58c5b" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/239e2b9e-2a11-4424-9a0d-943ed9cc5dde" alt="TEAD" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Flufenamic acid</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:


| <img src="https://github.com/user-attachments/assets/6fc95793-81e1-483a-8b56-a6a1a0c24d63" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/89278ce0-3490-4fd7-9a49-cdc5f184b2b3" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |

###### Matrix Contacts


<img src="https://github.com/user-attachments/assets/32a4656e-45b5-44c2-a26a-e77c6067d340" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/3e50526b-a1ea-42d7-ba2b-4991f0a0f833" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/ef6a30ad-9434-4389-8630-bdc0e0d95062" alt="LIG-YAP" width="1000">




#### ⟶ His-YAP/TEAD4


<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/34157e28-7acf-4f8e-b233-9ac5daa164c4" alt="LIGAND" width="500">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/79e0a31b-55ba-427b-a5b2-58172225e7e1" alt="TEV" width="400">
    </td>
  </tr>
  <tr>
    <td align="center"><b>LIGAND: Flufenamic acid</b></td>
    <td align="center"><b>Ligand binding to TEAD</b></td>
  </tr>
</table>

##### 📊 Analysis:



| <img src="https://github.com/user-attachments/assets/015a387b-719a-4627-a26e-15d2bc6e351e" alt="Contacts" width="600"> | <img src="https://github.com/user-attachments/assets/b45e16a3-6062-4b19-b62b-ffc492cbd7c8" alt="Distances" width="600"> |
|:--:|:--:|
| *Distance between com subunits vs Time* | *Contacts between subunits* |




| <img src="https://github.com/user-attachments/assets/79ea877d-9997-4c19-b66b-dcf5b21f23d8" alt="DSSP" width="600"> | <img src="https://github.com/user-attachments/assets/cdbd46cb-2665-4878-964e-9f11e1d2a4bd" alt="DSSP" width="600"> |
|:--:|:--:|
| *DSSP TEAD* | *DSSP YAP* |


###### Matrix Contacts



<img src="https://github.com/user-attachments/assets/0bc96661-2965-4e79-ad09-fdeb64888f73" alt="YAP-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/0bfed7eb-ffc3-475d-8a2f-2ea2af946691" alt="LIG-TEAD" width="1000">
<img src="https://github.com/user-attachments/assets/27c3ab95-a982-4f49-aebf-33348918e444" alt="LIG-YAP" width="1000">