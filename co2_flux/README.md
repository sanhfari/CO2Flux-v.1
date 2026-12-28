# CO2 FLUX: plugin para QGIS / QGIS plugin

[Português](#português) | [English](#english)

## Português

O CO2 FLUX calcula, no QGIS, o índice CO2flux (Índice de Sequestro Florestal de Carbono) a partir de imagens Landsat 8. O índice combina o vigor da vegetação (NDVI) com a eficiência no uso da luz durante a fotossíntese (sPRI) e permite comparar áreas quanto ao potencial de captura de carbono pela vegetação.

O plugin foi desenvolvido no estudo de Lage e Faria (2025), que comparou cenas de 2017 e 2022 em Juiz de Fora/MG.

### O que o plugin faz

1. Converte as bandas para reflectância, se você escolher uma das opções de correção.
2. Calcula NDVI, PRI, sPRI e CO2flux.
3. Adiciona os resultados ao projeto e grava `CO2Flux.tif` na pasta de saída.

As bandas convertidas e as camadas NDVI, PRI e sPRI são temporárias. Exporte as que quiser guardar.

### Dados de entrada

| Campo | Conteúdo |
|---|---|
| Blue (B2) | Banda 2, azul |
| Green (B3) | Banda 3, verde |
| Red (B4) | Banda 4, vermelho |
| NIR (B5) | Banda 5, infravermelho próximo |
| Metadados | Arquivo `MTL.txt` da cena, necessário apenas para as opções de correção |
| Output | Pasta de saída |

As quatro bandas devem ser da mesma cena e estar visíveis no projeto, pois a lista mostra apenas camadas visíveis.

### Opções de correção

| Opção | Quando usar |
|---|---|
| None (nenhuma, opção padrão) | As bandas já estão em reflectância |
| TOA sem correção do ângulo solar | Bandas originais de Nível 1; converte para reflectância no topo da atmosfera |
| TOA com correção do ângulo solar | Igual à anterior, dividida pelo seno da elevação solar |
| DOS1 | Bandas originais de Nível 1; reduz o efeito da atmosfera a partir do pixel escuro de cada banda |

No DOS1, o pixel escuro é o menor valor digital que acumula 0,01% dos pixels válidos, sem contar o fundo da imagem (valor 0 ou NoData), e supõe-se que ele tenha 1% de reflectância. É a mesma definição documentada no Semi-Automatic Classification Plugin (SCP), usado no artigo.

Nas opções de correção, o fundo da imagem (valor 0) é gravado como NoData, mesmo que a banda original não tenha essa marcação.

Não aplique as opções de correção a bandas que já estão em reflectância.

### Como usar

1. Carregue as bandas 2, 3, 4 e 5 no QGIS.
2. Abra **Complementos > CO2 FLUX > CO2 Flux**.
3. Selecione a camada de cada banda.
4. Se for usar uma correção, escolha a opção e selecione o arquivo `MTL.txt`.
5. Escolha a pasta de saída e clique em **OK**.

### Equações

| Índice | Equação |
|---|---|
| NDVI, Índice de Vegetação da Diferença Normalizada | (B5 − B4) / (B5 + B4) |
| PRI, Índice de Reflectância Fotoquímica | (B3 − B2) / (B3 + B2) |
| sPRI, PRI reescalonado para valores positivos | (PRI + 1) / 2 |
| CO2flux | NDVI × sPRI |

### Como interpretar

O CO2flux é adimensional. Valores mais altos tendem a ocorrer em áreas com mais vegetação, e valores próximos de zero, em áreas com pouca vegetação. Ele é um indicador relativo: não mede o fluxo de CO2 em unidades físicas, o que exigiria calibração com dados de campo. Ao comparar datas, considere a estação do ano e use a mesma correção em todas as cenas.

### Instalação

No QGIS, abra **Complementos > Gerenciar e Instalar Complementos > Instalar a partir do ZIP** e selecione o arquivo `co2_flux.zip` deste repositório.

### Como citar

LAGE, P. F.; FARIA, S. H. de. Estimativa do índice CO2flux por imagens de satélite Landsat 8 em Juiz de Fora/MG: cenas dos anos 2017 e 2022. *Revista Brasileira de Geomática*, Curitiba, v. 13, n. 2, p. 194-213, 2025. DOI: [10.3895/rbgeo.v13n2.19772](https://doi.org/10.3895/rbgeo.v13n2.19772)

### Referências das correções

- USGS. [Using the USGS Landsat Level-1 Data Product](https://www.usgs.gov/landsat-missions/using-usgs-landsat-level-1-data-product). (TOA)
- CHAVEZ, P. S. Image-Based Atmospheric Corrections: Revisited and Improved. *Photogrammetric Engineering and Remote Sensing*, v. 62, p. 1025-1036, 1996. (DOS, 1%)
- MORAN, M. S. et al. Evaluation of simplified procedures for retrieval of land surface reflectance factors from satellite sensor output. *Remote Sensing of Environment*, v. 41, p. 169-184, 1992. (DOS1)
- SOBRINO, J. A.; JIMÉNEZ-MUÑOZ, J. C.; PAOLINI, L. Land surface temperature retrieval from LANDSAT TM 5. *Remote Sensing of Environment*, v. 90, p. 434-440, 2004. (DOS1, 0.01%)

### Autores, contato e licença

Sandro Henriques de Faria (IF Sudeste MG) e Pedro Ferreira Lage. Contato: sandro.faria@ifsudestemg.edu.br. Problemas e sugestões: [Issues](https://github.com/sanhfari/CO2Flux-v.1/issues).

Copyright (C) 2023-2026 Sandro Henriques de Faria e Pedro Ferreira Lage.

Este programa é software livre: você pode redistribuí-lo e modificá-lo nos termos da GNU General Public License (GPL), versão 2 ou, a seu critério, qualquer versão posterior. Ele é distribuído na expectativa de ser útil, mas SEM NENHUMA GARANTIA. O texto completo está no arquivo [LICENSE](LICENSE).

---

## English

CO2 FLUX calculates the CO2flux index (Forest Carbon Sequestration Index) in QGIS from Landsat 8 images. The index combines vegetation vigour (NDVI) with light-use efficiency during photosynthesis (sPRI), so areas can be compared by their potential to capture carbon through vegetation.

The plugin was developed for the study by Lage and Faria (2025), which compared 2017 and 2022 scenes of Juiz de Fora, Minas Gerais, Brazil.

### What the plugin does

1. Converts the bands to reflectance, if you choose one of the correction options.
2. Calculates NDVI, PRI, sPRI and CO2flux.
3. Adds the results to the project and saves `CO2Flux.tif` in the output folder.

The converted bands and the NDVI, PRI and sPRI layers are temporary. Export any you want to keep.

### Input data

| Field | Content |
|---|---|
| Blue (B2) | Band 2, blue |
| Green (B3) | Band 3, green |
| Red (B4) | Band 4, red |
| NIR (B5) | Band 5, near-infrared |
| Metadados (metadata) | The scene's `MTL.txt` file, needed only for the correction options |
| Output | Output folder |

All four bands must come from the same scene and be visible in the project, because the list shows visible layers only.

### Correction options

| Option | When to use it |
|---|---|
| None (default) | The bands are already in reflectance |
| TOA without sun angle correction | Original Level-1 bands; converts to top-of-atmosphere reflectance |
| TOA with sun angle correction | Same as above, divided by the sine of the sun elevation |
| DOS1 | Original Level-1 bands; reduces atmospheric effects using each band's dark object |

In DOS1, the dark object is the lowest digital number that accumulates 0.01% of the valid pixels, not counting the image background (value 0 or NoData), and it is assumed to have 1% reflectance. This is the same definition documented for the Semi-Automatic Classification Plugin (SCP), which was used in the paper.

With the correction options, the image background (value 0) is written as NoData, even if the original band is not flagged that way.

Do not apply the correction options to bands that are already in reflectance.

### How to use

1. Load bands 2, 3, 4 and 5 in QGIS.
2. Open **Plugins > CO2 FLUX > CO2 Flux**.
3. Select the layer for each band.
4. To use a correction, choose the option and select the `MTL.txt` file.
5. Choose the output folder and click **OK**.

### Equations

| Index | Equation |
|---|---|
| NDVI, Normalized Difference Vegetation Index | (B5 − B4) / (B5 + B4) |
| PRI, Photochemical Reflectance Index | (B3 − B2) / (B3 + B2) |
| sPRI, PRI rescaled to positive values | (PRI + 1) / 2 |
| CO2flux | NDVI × sPRI |

### How to interpret the result

CO2flux is dimensionless. Higher values tend to occur in areas with more vegetation, and values near zero in areas with little vegetation. It is a relative indicator: it does not measure CO2 flux in physical units, which would require calibration with field data. When comparing dates, consider the season and use the same correction for every scene.

### Installation

In QGIS, open **Plugins > Manage and Install Plugins > Install from ZIP** and select `co2_flux.zip` from this repository.

### How to cite

LAGE, P. F.; FARIA, S. H. de. Estimativa do índice CO2flux por imagens de satélite Landsat 8 em Juiz de Fora/MG: cenas dos anos 2017 e 2022. *Revista Brasileira de Geomática*, Curitiba, v. 13, n. 2, p. 194-213, 2025. DOI: [10.3895/rbgeo.v13n2.19772](https://doi.org/10.3895/rbgeo.v13n2.19772)

### References for the corrections

- USGS. [Using the USGS Landsat Level-1 Data Product](https://www.usgs.gov/landsat-missions/using-usgs-landsat-level-1-data-product). (TOA)
- CHAVEZ, P. S. Image-Based Atmospheric Corrections: Revisited and Improved. *Photogrammetric Engineering and Remote Sensing*, v. 62, p. 1025-1036, 1996. (DOS, 1%)
- MORAN, M. S. et al. Evaluation of simplified procedures for retrieval of land surface reflectance factors from satellite sensor output. *Remote Sensing of Environment*, v. 41, p. 169-184, 1992. (DOS1)
- SOBRINO, J. A.; JIMÉNEZ-MUÑOZ, J. C.; PAOLINI, L. Land surface temperature retrieval from LANDSAT TM 5. *Remote Sensing of Environment*, v. 90, p. 434-440, 2004. (DOS1, 0.01%)

### Authors, contact and licence

Sandro Henriques de Faria (IF Sudeste MG) and Pedro Ferreira Lage. Contact: sandro.faria@ifsudestemg.edu.br. Problems and suggestions: [Issues](https://github.com/sanhfari/CO2Flux-v.1/issues).

Copyright (C) 2023-2026 Sandro Henriques de Faria and Pedro Ferreira Lage.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License (GPL), version 2 or, at your option, any later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY. The full text is in the [LICENSE](LICENSE) file.
