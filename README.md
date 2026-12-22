# Trabajo final 'Introducción a la bioinformática'


Se realiza el el trabajo final del curso 'Introducción a la bioinformática', dictado por el grupo de [PROIMI](https://proimi.conicet.gov.ar/) (Planta Piloto de Procesos Industriales Microbiológicos) dependiente del [CONICET](https://www.conicet.gov.ar/).


## Proyecto

El trabajo completo, con indicaciones y explicaciones, se puede encontrar desde el notebook de Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FranBe/trabajo_final_intro_bioinformatica/blob/main/notebooks/trabajo_final.ipynb)

[Colab Notebook](/notebooks/trabajo_final.ipynb)

### Estructura principal de directorios

- data: contiene los datos descargados, crudos y procesados de todo el trabajo. Los datos de salida se almacenan en *processed*
- archivos *pixi*: corresponden al entorno virtual de Condacolab usado el cuaderno
- results: guarda los resultados de todas las herramientas utilizadas en el proyecto

    ```
    ├── data
    │   ├── downloads
    │   ├── hmmer
    │   ├── processed
    │   └── raw
    ├── logs
    ├── pixi.lock
    ├── pixi.toml
    ├── results
    │   ├── alphafold
    │   ├── bakta
    │   ├── busco
    │   ├── pyrodigal
    │   └── quast
    └── sample_data

    ```

## Flujo de trabajo

Se presenta un flujo de trabajo tentativo a modo de resumen:


![flujo](assets/images/worlfow_bioinfo.jpeg)

## Resultados

A nivel de archivos, se pueden consultar los resultados más interesantes desde los siguientes directorios:

- [imágenes](assets/images/)

- [results](results/)

- [data/processed](data/processed/)

Se muestran algunas imágenes resultantes a modo de ejemplo


### QUAST


[QUAST](results/quast/report.pdf)

### Busco

![Busco](assets/images/busco_figure.png)
*Resultados de BUSCO*

### Pyrodigal


![Pyrodigal](assets/images/pyrodigal_graficas.png)
*Histograma de frecuencias y boxplot pyrodigal*

### Bakta

![Bakta](results/bakta/UCBPP-PA14.png)


### Alphafold

![pymol1](assets/images/alphafold_input.png)
*Entrada de datos Alphafold*


![pymol1](assets/images/alphafold_results.png)
*Estructura proteica Alphafold*

### PyMol

![pymol1](assets/images/PYMOL1.png)
*Estructura original*


![pymol1](assets/images/estructura_proteina.png)
*Estructura final (estructuras secundarias como alfa hélices y hojas beta)*