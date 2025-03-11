Welcome to the YAP-TAZ-TEAD wiki!

# Protein complex formation:
- Obtain .pdb files of each unit of the complex. 



#### Example
From [AlphaFold](https://alphafoldserver.com), from [UniProt](https://www.uniprot.org/uniprotkb/Q15562/entry), from [PDB](https://www.rcsb.org) or from [310.ai](https://310.ai/copilot/login) 

> [!NOTE]  
 *Mus Musculus* sequence:
 
-  .pdb from [YAP from 3JUA](https://www.rcsb.org/structure/3JUA): 
    ```txt
    ETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPE

-  .pdb from [TAZ from 5GN0](https://www.rcsb.org/structure/5GN0): 
    ```txt
    PLDTDLEALFNSVMNPKPSSWRKKILPESFFKEPD 
    ```

- .pdb from TEAD.
  * Obtained from [3JUA](https://www.rcsb.org/structure/3JUA) 

   ```txt
   SMRSIASSKLWMLEFSAFLERQQDPDTYNKHLFVHISQSSPSYSDPYLETVDIRQIYDKFPEKKGGLKELFERGPSNAFFLVKFWADLNTNIDDEGSAFYGVSSQYESPENMIITCSTKVCSFGKQVVEKVETEYARYENGHYLYRIHRSPLCEYMINFIHKLKHLPEKYMMNSVLENFTILQVVTNRDTQETLLCIAYVFEVSASEHGAQHHIYRLVKE
    ```

   * or, Obtained from [5GN0](https://www.rcsb.org/structure/5GN0)
 
    ```txt
    DLNWISMRSIASSKLWMLEFSAFLERQQDPDTYNKHLFVHISQSSPSYSDPYLETVDIRQIYDKFPEKKGGLKELFERGPSNAFFLVKFWADLNTNIDDEGSAFYGVSSQYESPENMIITCSTKVCSFGKQVVEKVETEYARYENGHYLYRIHRSPLCEYMINFIHKLKHLPEKYMMNSVLENFTILQVVTNRDTQETLLCIAYVFEVSASEHGAQHHIYRLVKE
    ```
    
> [!IMPORTANT] 
[TEAD from 5GN0](https://www.rcsb.org/structure/5GN0) has DLNWI at start while [TEAD from JUA](https://www.rcsb.org/structure/3JUA) has not:


> [!NOTE] 
The YAP, TAZ and TEAD-1 human sequences from [Li, Ze, et al. "Structural insights into the YAP and TEAD complex." Genes & development 24.3 (2010): 235-240.](https://genesdev.cshlp.org/content/24/3/235.short) are, respectively:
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

> [!NOTE] 
The YAP/TEAD human sequences from [3KYS](https://www.rcsb.org/structure/3KYS)

* YAP:
```txt
SHMAGHQIVHVRGDSETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPEPKSHSRQASTDAGTAGALTPQHVRAHSSPASLQLGAVSPGTLTPTGVVSGPAATPTAQHLRQSSFEIPDDV
```

* TEAD (the difference with [Li, Ze, et al. "Structural insights into the YAP and TEAD complex." Genes & development 24.3 (2010): 235-240.](https://genesdev.cshlp.org/content/24/3/235.short) is the initial M):
```txt
MRSIGTTKLRLVEFSAFLEQQRDPDSYNKHLFVHIGHANHSYSDPLLESVDIRQIYDKFPEKKGGLKELFGKGPQNAFFLVKFWADLNCNIQDDAGAFYGVTSQYESSENMTVTCSTKVCSFGKQVVEKVETEYARFENGRFVYRINRSPMCEYMINFIHKLKHLPEKYMMNSVLENFTILLVVTNRDTQETLLCMACVFEVSNSEHGAQHHIYRLVKD
```

> [!NOTE] 
**In this project we are going to use also the whole human sequence: (Input files in: WHOLE_SEQUENCES_FROM_ALPHA_FOLD)**

And this from [YAP](https://www.rcsb.org/structure/AF_AFP46937F1)
```txt
MDPGQQPPPQPAPQGQGQPPSQPPQGQGPPSGPGQPAPAATQAAPQAPPAGHQIVHVRGDSETDLEALFNAVMNPKTANVPQTVPMRLRKLPDSFFKPPEPKSHSRQASTDAGTAGALTPQHVRAHSSPASLQLGAVSPGTLTPTGVVSGPAATPTAQHLRQSSFEIPDDVPLPAGWEMAKTSSGQRYFLNHIDQTTTWQDPRKAMLSQMNVTAPTSPPVQQNMMNSASGPLPDGWEQAMTQDGEIYYINHKNKTTSWLDPRLDPRFAMNQRISQSAPVKQPPPLAPQSPQGGVMGGSNSNQQQQMRLQQLQMEKERLRLKQQELLRQAMRNINPSTANSPKCQELALRSQLPTLEQDGGTQNPVSSPGMSQELRTMTTNSSDPFLNSGTYHSRDESTDSGLSMSSYSVPRTPDDFLNSVDEMDTGDTINQSTLPSQQNRFPDYLEAIPGTNVDLGTLEGDGMNIEGEELMPSLQEALSSDILNDMESVLAATKLDKESFLTWL
```

The interfaces are:
* Interface 1 β-sheet (50-60): AGHQIVHVRGD             
* Interface 2 α-helix (61-74): SETDLEALFNAVMN
* Interface 3 α-helix (83-100): TVPMRLRKLPDSFFKPPE

For [TAZ](https://www.alphafold.ebi.ac.uk/entry/Q9GZV5)
```txt
MNPASAPPPLPPPGQQVIHVTQDLDTDLEALFNSVMNPKPSSWRKKILPESFFKEPDSGSHSRQSSTDSSGGHPGPRLAGGAQHVRSHSSPASLQLGTGAGAAGSPAQQHAHLRQQSYDVTDELPLPPGWEMTFTATGQRYFLNHIEKITTWQDPRKAMNQPLNHMNLHPAVSSTPVPQRSMAVSQPNLVMNHQHQQQAPSTLSQQNHPTQNPPAGLMSMPNALTTQQQQQQKLRLQRIQMERERIRMRQEELMRQEAALCRQLPMEAETLAPVQAAVNPPTMTPDMRSITNNSSDPFLNGGPYHSREQSTDSGLGLGCYSVPTTPEDFLSNVDEMDTGENAGQTPMNINPQQTRFPDFLDCLPGTNVDLGTLESEDLIPLFNDVESALNKSEPFLTWL
```
From [TEAD](https://www.uniprot.org/uniprotkb/P28347/entry#structure)

```txt
MEPSSWSGSESPAENMERMSDSADKPIDNDAEGVWSPDIEQSFQEALAIYPPCGRRKIILSDEGKMYGRNELIARYIKLRTGKTRTRKQVSSHIQVLARRKSRDFHSKLKDQTAKDKALQHMAAMSSAQIVSATAIHNKLGLPGIPRPTFPGAPGFWPGMIQTGQPGSSQDVKPFVQQAYPIQPAVTAPIPGFEPASAPAPSVPAWQGRSIGTTKLRLVEFSAFLEQQRDPDSYNKHLFVHIGHANHSYSDPLLESVDIRQIYDKFPEKKGGLKELFGKGPQNAFFLVKFWADLNCNIQDDAGAFYGVTSQYESSENMTVTCSTKVCSFGKQVVEKVETEYARFENGRFVYRINRSPMCEYMINFIHKLKHLPEKYMMNSVLENFTILLVVTNRDTQETLLCMACVFEVSNSEHGAQHHIYRLVKD
```
The interfaces are:
* Interface 1 β-sheet (217-230): LWMLEFSAFLERQQ           
* Interface 2 β-sheet (233-243): DTYNKHLVFHI
* Interface 3 β-helix (256-269): TVDI 
* Interface 4 α-helix (-):  
* Interface 5 α-helix (-):  
* Interface 6 β-helix (-):  
* Interface 7 β-helix (-):  
* Interface 8 β-helix (-):  
* Interface 9 β-helix (-):  
* Interface 10 β-helix (-):  
* Interface 11 β-helix (-):  
* Interface 12 α-helix (-):  
* Interface 13 α-helix (-):  
* Interface 14 β-helix (-):  
* Interface 15 β-helix (-):  
* Interface 16 β-helix (-):  

> [!IMPORTANT]
> Here is the table with the amino acid codes in both one-letter and three-letter formats:

| Amino Acid    | 1-Letter Code | 3-Letter Code |
|----------------|---------------|---------------|
| Alanine       | A             | ALA           |
| Cysteine      | C             | CYS           |
| Aspartic acid | D             | ASP           |
| Glutamic acid | E             | GLU           |
| Phenylalanine | F             | PHE           |
| Glycine       | G             | GLY           |
| Histidine     | H             | HIS           |
| Isoleucine    | I             | ILE           |
| Leucine       | L             | LEU           |
| Lysine        | K             | LYS           |
| Methionine    | M             | MET           |
| Asparagine    | N             | ASN           |
| Proline       | P             | PRO           |
| Glutamine     | Q             | GLN           |
| Arginine      | R             | ARG           |
| Serine        | S             | SER           |
| Threonine     | T             | THR           |
| Valine        | V             | VAL           |
| Tryptophan    | W             | TRP           |
| Tyrosine      | Y             | TYR           |



# Add Ligands

During this work, simulations of the protein complex with different ligands have been carried out, which have been obtained with [CGenFF](https://app.cgenff.com/login):

## Compounds used for YAP/TAZ-TEAD inhibition

| Compound                          | Observations                                   | References                                                                                                                                               |
|----------------------------------|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Molecules from Inventiva Patent](https://patents.google.com/patent/WO2017064277A1/nl)  | TEAD interface 3                               | https://doi.org/10.1080/13543776.2018.1549226 https://www.mdpi.com/1420-3049/25/24/6001 |
| Molecules from Mass General Patent | TEAD central Pocket  | https://doi.org/10.1080/13543776.2018.1549226 |
| [Verteporfin](https://www.fishersci.at/shop/products/verteporfin-medchemexpress-4/16418368)  | Binds to YAP| http://www.genesdev.org/cgi/doi/10.1101/gad.192856.112 https://www.mdpi.com/1420-3049/25/24/6001                                      |
| divinyl-dipyrrin  | Uknown mechanism |https://hal.science/hal-02060557/document http://www.genesdev.org/cgi/doi/10.1101/gad.192856.112 https://chemistry-europe.onlinelibrary.wiley.com/doi/10.1002/cmdc.201700063|                                  
| [Flufenamic Acid](https://www.fishersci.at/shop/products/niflumic-acid-99-thermo-scientific/15483259#?keyword=Niflumic%20acid)    | Binding mainly at the central pocket  | https://doi.org/10.1016/j.str.2015.09.009                                                                |
|  Small Molecule inhibitors | Interface binding and hydrophobic core binding |https://doi.org/10.1016/j.ab.2019.113413  |
| YAP segment   |  Interface binding and hydrophobic core binding  | https://dx.doi.org/10.1021/acs.biochem.0c00217   https://doi.org/10.1016/j.ab.2019.113413                                                           
                                                                                                                                                   

