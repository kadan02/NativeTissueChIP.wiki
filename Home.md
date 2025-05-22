# 1. Előfeltételek a teljes pipeline futtatásához
- [Python 3](https://www.python.org/downloads/)
- A következő python könyvtárak:
  - [pandas](https://pandas.pydata.org/docs/getting_started/install.html)
  - [openai](https://github.com/openai/openai-python)
  - [rapidfuzz](https://pypi.org/project/RapidFuzz/)
  - [sklearn](https://scikit-learn.org/stable/install.html)
- [BEDTools](https://bedtools.readthedocs.io/en/latest/content/installation.html)
- ChIPAtlas [Metaadat táblázat](https://github.com/inutano/chip-atlas/wiki#9-downloads)
- Genome assembly (pl. [humán - Ensembl FTP](ftp://ftp.ensembl.org/pub/release-114/fasta/homo_sapiens/dna/))

A repository klónozásá során a sejtvonalnevek listái ([Cellosaurus](https://ftp.expasy.org/databases/cellosaurus/) és a BRENDA Tissue Ontology [CL_0000010 azonosítójú](http://purl.obolibrary.org/obo/CL_0000010) listái) letöltődnek. Továbbá szükséges egy promóter koordinátákat tartalmazó BED fájl, ami szintén a klónozással letöltésre kerül. 

# 2. Metaadat feldolgozás

### 2.1 Előfeldolgozás és kezdeti szűrés

Az első lépésben metaadat táblázatot olyan formába hozzuk, amin az osztályozás könnyen elvégezhető. Ez a kezdeti kulcsszavas szűrést is jelenti.

1. A ChipAtlas-ról letöltött [metaadat táblázatot](https://github.com/inutano/chip-atlas/wiki#9-downloads) a /data/raw/metadata mappába kell helyezni.
2. A [preprocess_metadata.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/preprocess_metadata.py) script futtatása.
   - `python preprocess_metadata.py`
   - A vizsgálni kívánt organizmus referenciagenomjának nevét a `genome_version` változóban kell megadni.Pl. `genome_version = hg38`
   - További módosításokért, beleértve a szűrések feltételeinek változtatását lásd a kódban a `# Konfiguráció` és `# Konfiguráció vége` közötti szekciót.

### 2.2 LLM/"hibrid" osztályozás

Ebben a lépésben a feldolgozott metaadat táblázat (`'human_preprocessed.tsv'`) sorait próbáljuk meg osztályozni a fuzzy string matching alapú kulcsszavas kereséssel és az LLM alapú osztályozással.

1. [classification_config.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/classification_config.py) fájlban a kívánt változók változtatása.
   - **❗FONTOS:** Az LLM működéséhez a `LLM_SERVER_URL` `LLM_API_KEY` és `LLM_MODEL_NAME` változók értékeit meg kell adni. Ezek megadhatóak a környezet root-jában létrehozott `api_variables.env` fájlban, vagy közvetlenül a scriptben.
     - Lokális modell futtatása esetén: 
       - `LLM_SERVER_URL = http://127.0.0.1:1234/v1`
       - `LLM_API_KEY = None`.
2. A [classification_main.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/classification_main.py) futtatása:
   - `python classification_main.py`
     - Az `llm_only_mode` változó megadásával álltítható a "csak-LLM" vagy hibrid mód.

    
# 3. Bioinformatikai feldolgozás
### 3.1 BED fájlok letöltése

1. A "Cell type class"-onkénti nagyobb (minden TF-et és Cell type-ot tartalmazó) BED fájlokat a [ChIP-Atlas Peak Browser](https://chip-atlas.org/peak_browser)-en felületén keresztül kell letölteni. A következőeket kell választani: 
- `1. Track type class` -> `ChIP: TFs and Others`
- `2. Cell type class` (én ezeken végeztem analízist): 
  - `Adipocyte`
  - `Blood`
  - `Bone`
  - `Cardiovascular`
  - `Digestive Tract`
  - `Epidermis`
  - `Gonad`
  - `Kidney`
  - `Liver`
  - `Lung`
  - `Muscle`
  - `Neural`
  - `Others`
  - `Pancreas`
  - `Placenta`
  - `Prostate`
  - `Uterus`
- `3. Threshold for Significance` -> `50`
2. A fájlokat a `/data/raw/bed/` mappába kell menteni.

*Megjyegyzés: Ezek nagyméretű fájlok, kb. 100 GB-nyi tárhely szüskéges a humán és egér adatok feldolgozása során.*

### 3.2. BED fájlok szűrése 
[filter_beds.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/filter_beds.py) futtatása.
`python filter_beds.py`
 - A `native_metadata_table` változóban meg kell adni a natív sorokat tartalmazó metaadat táblázatot.
 - A `tissue_bed_file` változóban pedig az adott BED fájl útvonalát kell megadni.
 - Egyelőre ezt minden BED fájlra külön le kell futtatni.

Ezzel azoknak a szekvenálási futtatásoknak az adatait szűrjük ki, amelyek a feltételeknek (natív) megfelelnek.

### 3.3 Peak - promoter átfedés

Az [intersect_beds.sh](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/intersect_beds.sh) futtatása.

Ebben a szűrt BED fájlok és a promóterkoordinátákat tartalmazó BED fájl a BEDTools csomag segítségével van feldolgozva. A tüdő példájával:
```
bedtools intersect -a hg38promoters.bed -b Lng/filtered_Lng.bed -wa -wb > Lng/intersected_Lng.bed
```
A script futtatása minden bed/ alatt található almappába elhelyezett filtered_${tissue_name}.bed fájlt feldolgoz.

### 3.4 Kötőhely szekvenciák

[all_tissue_bedtools_to_fasta.sh](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/all_tissue_bedtools_to_fasta.sh) -  Minden bed/ alatt található almappába elhelyezett intersected_${tissue_name}.bed fájl koordinátáiból előállítja a transzkripciós faktor kötőhely szekvenciáit.

### 3.5 ID Mapping
1. Az [extract_gene_names.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/extract_gene_names.py) futtatása. 
- Ez az intersected_TISSUE_NAME.bed fájlokból előállít szövetenként egy .txt fájlt, amelyek csak a Transzkripciós faktor - Target gén interakciók génneveit tartalmazzák. 
- Készít egy [másik txt fájlt](combined_gene_names.txt) is, amely minden egyedi génnevet tartalmaz az összes bed fájlból. 

2. Uniprot [ID Mapping online eszközének]((https://www.uniprot.org/id-mapping)) használata. A bemeneti adatok a [combined_gene_names.txt](https://github.com/kadan02/NativeTissueChIP/blob/master/interactions/combined_gene_names.txt) sorai, az alábbi beállításokkal:

- Bemeneti beállítások:
   - From database: Gene Name 
   - To database: UniProtKB 
   - Restrict by organism: Homo sapiens, etc.

- Letöltés beállítások:
   - Format: TSV
   - Columns: GeneID, Reviewed

### 3.6 Interakciós table előállítása
[create_interaction_table.py](https://github.com/kadan02/NativeTissueChIP/blob/master/scripts/create_interaction_table.py) - Minden egyedi transzkripciós faktor - target gén interakció megfelelő adatait tsv fájlokba írja szövetenként. [Eredmény itt.](https://github.com/kadan02/NativeTissueChIP/tree/master/results/interactions)