---
title: "The Lost Voices Project in 2026: Digital Supplement"
permalink: /reconstructions_ten_years/
redirect_from:
  - /reconstructions_ten_years/README.html
---

## Musical Examples and Visualizations to Accompany “The Lost Voices Project in 2026:  Reflections on a Decade of Digital of Reconstruction of Renaissance Music”


## Richard Freedman (Haverford College, USA)

This repository contains musical examples and visualizations that accompany the “The Lost Voices Project in 2026:  Reflections on a Decade of Digital of Reconstruction of Renaissance Music” by Richard Freedman, published [*Musica Iagellonica*](https://muzykologia.uj.edu.pl/publikacje/musica-iagellonica). Many of them are interactive, and produced with [CRIM Intervals tools](https://github.com/HCDigitalScholarship/intervals), a software package developed by the author. 

## From Code to Screen with Jupyter Notebook

The visualizations seen in various figures were produced with the Plotly Express library, in conjunction with CRIM Intervals and Jupyter Notebooks. The notebook used in this work is included in this repository.  But we also provide an interactive HTML version, with non-functional code blocks hidden by default, but visible by clicking the 'arrow' icon beside the "Code" block.  The various charts (including several supplementary ones not used in the article are interactive). 

[**→ View the Complete Notebook as HTML**](https://richardfreedman.github.io/reconstructions_ten_years/reconstructions_ten_years_outputs.html)

## Interactive HTML Figures

We also provide interactive HTML versions of Figures 7, 12, 13, and 14.  See the links provided.

## Musical Examples

Example 1.  Typical Clausula vera Counterpoint.

![alt text](jpg/Recons_Ex_1_Cadence.jpg)

---

Example 2.  Authentic Cadence to C, with reconstructed voice parts by Jamie Apgar.  From Michel de Menehou’s “En attendant,” mm. 1-5.  https://digitalduchemin.org/piece/DC1414/.

![alt text](jpg/Recons_Ex_2_1414.jpg)

---

Example 3.  Authentic Cadence to C,  with reconstructed voice parts by Jamie Apgar From Michel de Menehou’s “En attendant,” mm. 34-39.  https://digitalduchemin.org/piece/DC1414/.

![alt text](jpg/Recons_Ex_3_1414_38.jpg)

---

Example 4.  Authentic Cadence to C,  with reconstructed voice parts by Jamie Apgar. From Michel de Menehou’s “Est-ce raison” mm. 1-5.  https://digitalduchemin.org/piece/DC1513/.

![alt text](jpg/Recons_Ex_4_1513_1.jpg)

---

Example 5.  Authentic Cadence to C,  with reconstructed voice parts by Jamie Apgar.  From Michel de Menehou’s “Est-ce raison” mm. 14-19.  https://digitalduchemin.org/piece/DC1513/.

![alt text](jpg/Recons_Ex_5_1513_14.jpg)

---

Example 6.  Authentic Cadence to C,  with reconstructed voice parts by Jamie Apgar  From Michel de Menehou’s “L’angleuse noix” mm. 14-19.  https://digitalduchemin.org/piece/DC1519/.

![alt text](jpg/Recons_Ex_6_1519_14.jpg)

---

Example 7.  Examples of cadences in which voice parts have been displaced from their normal positions, from Chapter 25 of Michel de Menehou’s Nouvelle instruction familiere (Paris, 1558). 

![alt text](jpg/Recons_Ex_7_menehou.jpg)

---

Example 8.  Comparative reconstructions of a passage from Menehou’s “En attendant.”  (https://digitalduchemin.org/piece/DC1414/).

![alt text](jpg/Recons_Ex_8_comparative_1414.jpg)

---

## Figures


Figure 1.  Explanation of the parts of a URL used in the Lost Voices Project web application API.  Run the completed search as:  https://digitalduchemin.org/search/?q=&f=C&cadence_role_cantz=T&cadence_role_tenz=Ct.


![alt text](jpg/Recons_Fig_1_Query.jpg)

---

Figure 2. Lost Voices Project sample search query for cadences with cantizans in the tenor and tenorizans in the contratenor, as also found in Menehou’s treatise as shown in Example 7.

![alt text](jpg/Recons_Fig_2_Search_1.jpg)

---

Figure 3.   Lost Voices Project sample search query for cadences with cantizans in the 
contratenor and tenorizans in the bassus, as also found in Menehou’s treatise as shown in Example 7.

![alt text](jpg/Recons_Fig_3_search_AB.jpg)

---


Figure 4. Original source, modern edition and MEI encoding of Clément Janequin’s “Qui souhaittez”, from the Du Chemin Chansons nouvelles.

![alt text](jpg/Recons_Fig_4_MEI.jpg)

---


Figure 5.  Building weighted note tables for Janequin’s “Qui souhaittez”, with CRIM Intervals. 

![alt text](jpg/Recons_Fig_5_dataframes.jpg)

---

Figure 6.  Bar chart of note weights found in Figure 5. 

![alt text](jpg/Recons_Fig_6_note_weights.jpg)

---

Figure 7.  Top three pitch classes by durational weight for Du Chemin chansons with various combinations of final, background system and highest clef.

![alt text](jpg/Recons_Fig_7_TopThreeTones.jpg)



[**→ View Interactive Version**](https://richardfreedman.github.io/reconstructions_ten_years/tone_scatter.html)

---

Figure 8.  Melodic n-grams found by CRIM Intervals in Janequin’s “Qui souhaittez”.

![alt text](jpg/Recons_Fig_8_FirstNgrams.jpg)

---

Figure 9. A cadence as seen in a graphical score, and as a table of contrapuntal n-grams found by CRIM Intervals, from Janequin’s “Qui souhaittez”.


![alt text](jpg/Recons_Fig_9_CadenceNgrams.jpg)
---

Figure 10.  Table of Cadences in Janequin’s “Qui souhaittez”.

![alt text](jpg/Recons_Fig_10_Cad_table.jpg)

---

Figure 11. Table of cadences with machine annotated score corresponding to the relevant notes, from Janequin’s “Qui souhaittez”.

![alt text](jpg/Recons_Fig_11_AnnotatedCadence.jpg)

---

Figure 12. Top three cadence goal tones in various combinations of final, background system, and highest clef throughout the Du Chemin corpus.

![alt text](<jpg/Recons_Fig_12_TopThree Cadence Tones.jpg>)



[**→ View Interactive Version**](https://richardfreedman.github.io/reconstructions_ten_years/cad_scatter.html)

---


Figure 13.  Bar chart showing proportion of normal (cantizans above tenorizans) and inverted (tenorizans above cantizans) cadences to C and F  in Du Chemin corpus pieces with F final, one system flat, and various cleffing combinations.

![alt text](jpg/Recons_Fig_13_Tone_Class_Distribution_F1.jpg)



[**→ View Interactive Version**](https://richardfreedman.github.io/reconstructions_ten_years/FC_Bar.html)

---

Figure 14.  Line chart showing the deviation from the average proportion of normal and inverted cadences to C and F from the F_1-flat pieces in the Du Chemin corpus.  The dotted line represents the baseline average.  The segments in the X axis represent the progress through all pieces in the corpus.  The Y axis at each point along these segments shows the degree of deviation of the proportion of normal and inverted cadences from the norm.

![alt text](jpg/Recons_Fig_14_CadenceTypeProgress.jpg)


[**→ View Interactive Version**](https://richardfreedman.github.io/reconstructions_ten_years/CF_Line.html)

---

