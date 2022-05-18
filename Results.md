## 1) FastQC Results:
---
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The following are the FastQC evaluation results of trimmed DNA, untrimmed RNA and trimmed RNA data from both D1 (non-dead zone) and D3 (dead zone).
* Trimmed DNA:
    - D1  
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165527204-d68ef4f1-74c7-4644-93f8-e25f3ffb1961.png" alt="D1_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165534414-6434029e-c7d2-4219-8683-f57ec4e38e24.png" alt="D1_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 1 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong> The yellow tiles in the graph shows the errors in the data.
     </p>     

    - D3

      
  <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165535508-0e4d06d6-9d77-4046-96f2-0bf124451467.png" alt="D3_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165535685-3dd7a20c-4fd2-45ba-bea6-603f8e8bf08e.png" alt="D3_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 2 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
     </p>   

* Untrimmed RNA:
    - D1  
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165538574-f2b4a15a-8ee7-4dd8-b5be-ef97fbbff36e.png" alt="D1_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165539280-fb9b1489-48d5-4f90-acc1-b1f4cf8eacc2.png" alt="D1_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 3 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
    </p>      
  
    - D3  
  <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165539616-6e6659c1-2841-4719-bb33-0ab5dd9c2d3e.png" alt="D3_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165539627-ef6a3976-f6bd-489e-87bf-586b59be1b0c.png" alt="D3_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 4 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
     </p>   

 
* Trimmed RNA:
    - D1  
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168313177-06c48f61-6d7b-4330-8cdb-9e7270fe8902.png" alt="D1_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/168313179-a05d062a-f755-4949-bfc7-d94fb3e3f709.png" alt="D1_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 5 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
    </p>   

    - D3  
  <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168314245-fd82f90c-9048-416c-bf6d-eae7603c3b1a.png" alt="D3_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/168314248-62f28cd3-6148-4e2d-b5a4-7f5d61df06f2.png" alt="D3_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 6 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
     </p>    

---
## 2)MetaQuast Evaluation Results:
---  
  
* D1  
<p align="center">  
<img src="https://user-images.githubusercontent.com/41624456/166688154-a685a0c8-5ecc-4ab5-8196-f4050e83baec.png" alt="D1_Eval_Stat" width="35%" />
</p>
<p align="center">
Image 7 - <strong>MetaQuast Evaluation of D1 Sample with Statistics.</strong> 89318 contigs are found by Megahit. Only one reference genome is aligned with contigs(Synechococcus_sp._RCC307), the majority is not aligned.
</p>


* D3   
<p align="center"> 
    <img src="https://user-images.githubusercontent.com/41624456/166682038-41998edf-ee1d-4594-9c4f-fdcead9cb011.png" alt="Contig_Num" width="30.9%"/>            
    <img src="https://user-images.githubusercontent.com/41624456/166682033-d811f79e-837f-4494-9a5a-bc0334d994a4.png" alt="Largest_Contig" width="32.2%"/> 
    <img src="https://user-images.githubusercontent.com/41624456/166682035-cdb4ce5a-7e28-4531-9096-f3925e018588.png" alt="50000_Contig" width="32%"/>
</p>  
    <p align = "center">
     Image 8 - <strong>MetaQuast Evaluation of D3 Sample with Statistics.</strong> 87802 contigs are found by Megahit. Although there are more reference genomes aligned with contigs than D1 sample, still the majority of them could not be aligned. However, the largest contigs are from two reference genomes, Thioalkalivibrio_sp._ALJ17 and Thioalkalivibrio_sulfidiphilus_HL_EbGr7. Most of the aligned contigs have smaller total length than 50000 bases. 
     </p>  

## 3) Bin Evaluation:  

* D1:
---------------------------------------------------------------------------------------------------------------------------------------------------------
  Bin Id | Marker lineage | # genomes | # markers | # marker sets | 0 | 1 | 2 | 3 | 4 | 5+ | Completeness | Contamination | Strain heterogeneity  
---|---|---|---|---|---|---|---|---|---|---|---|---|---
  SRR4342129.13 | k__Bacteria (UID203) | 5449 | 104 | 58 | 1 | 6 |  27 | 28 | 26 | 16 |  98.28 | 213.08 | 6.33 |  
  SRR4342129.4 | k__Archaea (UID2) | 207 | 145 | 103 | 17 | 102 | 25 | 1 |  0 |  0 | 88.03 | 20.71 | 10.71 |  
  SRR4342129.3 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 27 | 160 | 1 |  0 |  0 |  0 | 80.80 | 0.80 | 100.00 | 
  SRR4342129.8 | k__Archaea (UID2) | 207 | 145 | 103 | 46 |  86 | 13 | 0 |  0 |  0 | 73.14 | 10.19 |  0.00 |  
  SRR4342129.14 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 35 | 107 | 0 |  0 |  0 |  0| 70.91 | 0.00 | 0.00 |  
  SRR4342129.10 | k__Bacteria (UID1453) | 901 | 171 | 117 | 46 | 122 | 3 |  0 |  0 |  0 | 67.01 | 2.14 | 0.00 |  
  SRR4342129.6 | k__Archaea (UID2) | 207 | 145 | 103 | 50 |  95 | 0 |  0 |  0 |  0 | 63.84 | 0.00 | 0.00 |  
  SRR4342129.15 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 115 | 193 | 2 |  0 |  0 |  0 | 55.98 | 0.62 | 50.00 |  
  SRR4342129.11 | k__Bacteria (UID203) | 5449 | 104 | 58 | 74 | 27 | 3 |  0 |  0 |  0 | 44.83 | 5.17 | 33.33 |  
  SRR4342129.5 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 156 | 149 | 5 |  0 |  0 |  0 | 43.70 | 1.25 | 80.00 |  
  SRR4342129.1 | c__Gammaproteobacteria (UID4202) | 67 | 481 | 276 | 342 | 137 | 2 |  0 |  0 |  0 | 30.72 | 0.05 | 0.00 |  
  SRR4342129.12 | k__Archaea (UID2) | 207 | 149 | 107 | 113 |  36 | 0 |  0 |  0 |  0 | 28.97 | 0.00 | 0.00 |  
  SRR4342129.7 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 111 | 75 | 2 | 0 | 0 |  0 | 28.15 | 0.53 | 100.00 | 
  SRR4342129.2 | k__Archaea (UID2) | 207 | 149 | 107 | 114 |  34 | 1 |  0 |  0 |  0 | 26.24 | 0.93 | 100.00 | 
  SRR4342129.16 | k__Bacteria (UID1453) | 901 | 171 | 117 | 130 |  41 | 0 |  0 |  0 |  0 | 21.25 | 0.00 | 0.00 |  
  SRR4342129.9 |  k__Bacteria (UID203) | 5449 | 104 | 58 | 84 |  20 | 0 |  0 |  0 |  0 | 15.94 | 0.00 | 0.00 |  
  SRR4342129.17 |  k__Archaea (UID2) | 207 | 149 | 107 | 130 |  19 | 0 |  0 |  0 |  0 | 13.55 | 0.00 | 0.00 |    
   
  
 * D3: 
---------------------------------------------------------------------------------------------------------------------------------------------------------
 |Bin Id | Marker lineage | # genomes | # markers | # marker sets | 0 | 1 | 2 | 3 | 4 | 5+ | Completeness | Contamination | Strain heterogeneity 
 |---|---|---|---|---|---|---|---|---|---|---|---|---|---|
 | SRR4342133.22 | c__Gammaproteobacteria (UID4274) | 112 | 577 | 287 | 23 | 547 | 7 | 0 | 0 | 0 | 98.83 | 1.20 | 14.29 
 | SRR4342133.29 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 2 | 145 | 0 | 0 | 0 | 0 | 97.80 | 0.00 | 0.00 | 
 | SRR4342133.30 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 3 | 139 | 0 | 0 | 0 | 0 | 97.63 | 0.00 | 0.00 | 
 | SRR4342133.25 | k__Archaea (UID2) | 207 | 145 | 103 | 4 | 87 | 47 | 4 | 3 | 0 | 96.60 | 46.35 | 9.09 | 
 | SRR4342133.4 | k__Bacteria (UID203) | 5449 | 104 | 58 | 6 | 21 | 32 | 29 | 10 | 6 | 89.66 | 101.55 | 6.69 | 
 | SRR4342133.23 | k__Bacteria (UID203) | 5449 | 104 | 58 | 11 | 68 | 24 | 1 | 0 | 0 | 83.62 | 6.02 | 96.30 | 
 | SRR4342133.7 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 24 | 161 | 3 | 0 | 0 | 0 | 82.38 | 1.50 | 33.33 | 
 | SRR4342133.27 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 25 | 114 | 3 | 0 | 0 | 0 | 80.65 | 2.11 | 100.00 | 
 | SRR4342133.3 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 40 | 107 | 0 | 0 | 0 | 0 | 72.86 | 0.00 | 0.00 | 
 | SRR4342133.11 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 76 | 231 | 3 | 0 | 0 | 0 | 72.58 | 1.62 | 66.67 | 
 | SRR4342133.2 | c__Gammaproteobacteria (UID4201) | 1164 | 275 | 174 | 81 | 182 | 12 | 0 | 0 | 0 | 71.90 | 3.90 | 41.67 | 
 | SRR4342133.28 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 36 | 110 | 1 | 0 | 0 | 0 | 68.38 | 1.10 | 100.00 | 
 | SRR4342133.17 | k__Archaea (UID2) | 207 | 145 | 103 | 50 | 91 | 4 | 0 | 0 | 0 | 67.52 | 3.40 | 50.00 | 
 | SRR4342133.5 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 61 | 126 | 1 | 0 | 0 | 0 | 66.80 | 0.80 | 0.00 | 
 | SRR4342133.12 | p__Proteobacteria (UID3882) | 1493 | 261 | 164 | 122 | 124 | 15 | 0 | 0 | 0 | 59.54 | 7.22 | 73.33 | 
 | SRR4342133.8 | k__Bacteria (UID203) | 5449 | 104 | 58 | 67 | 36 | 1 | 0 | 0 | 0 | 55.17 | 1.72 | 100.00 | 
 | SRR4342133.26 | k__Bacteria (UID1453) | 901 | 171 | 117 | 83 | 87 | 1 | 0 | 0 | 0 | 52.08 | 0.85 | 100.00 | 
 | SRR4342133.15 | c__Gammaproteobacteria (UID4201) | 1164 | 275 | 174 | 139 | 132 | 4 | 0 | 0 | 0 | 48.34 | 0.30 | 25.00 | 
 | SRR4342133.6 | k__Bacteria (UID3187) | 2258 | 190 | 119 | 102 | 88 | 0 | 0 | 0 | 0 | 43.29 | 0.00 | 0.00 | 
 | SRR4342133.16 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 109 | 72 | 7 | 0 | 0 | 0 | 39.60 | 4.27 | 14.29 | 
 | SRR4342133.21 | k__Bacteria (UID203) | 5449 | 104 | 58 | 80 | 23 | 1 | 0 | 0 | 0 | 34.48 | 1.72 | 100.00 | 
 | SRR4342133.19 | k__Bacteria (UID203) | 5449 | 103 | 58 | 78 | 25 | 0 | 0 | 0 | 0 | 32.92 | 0.00 | 0.00 | 
 | SRR4342133.10 | k__Archaea (UID2) | 207 | 145 | 103 | 111 | 34 | 0 | 0 | 0 | 0 | 26.70 | 0.00 | 0.00 | 
 | SRR4342133.20 | k__Archaea (UID2) | 207 | 149 | 107 | 116 | 33 | 0 | 0 | 0 | 0 | 24.77 | 0.00 | 0.00 | 
 | SRR4342133.13 | k__Archaea (UID2) | 207 | 145 | 103 | 111 | 31 | 3 | 0 | 0 | 0 | 24.35 | 2.91 | 66.67 | 
 | SRR4342133.24 | k__Archaea (UID2) | 207 | 145 | 103 | 110 | 35 | 0 | 0 | 0 | 0 | 24.25 | 0.00 | 0.00 | 
 | SRR4342133.9 | k__Bacteria (UID203) | 5449 | 104 | 58 | 88 | 16 | 0 | 0 | 0 | 0 | 21.72 | 0.00 | 0.00 | 
 | SRR4342133.18 | k__Bacteria (UID203) | 5449 | 104 | 58 | 89 | 15 | 0 | 0 | 0 | 0 | 20.69 | 0.00 | 0.00 | 
 | SRR4342133.1 | k__Bacteria (UID203) | 5449 | 103 | 57 | 99 | 4 | 0 | 0 | 0 | 0 | 7.02 | 0.00 | 0.00 | 
 | SRR4342133.14 | k__Archaea (UID2) | 207 | 149 | 107 | 142 | 7 | 0 | 0 | 0 | 0 | 5.61 | 0.00 | 0.00 | 
--------------------------------------------------------------------------------------------------------------------------------------------------------  

## 4) Prokka Annotation:  

* D1:

| Bin ID 	| Contig # 	| CDS # 	| rRNA 	| tRNA 	|
|---	|---	|---	|---	|---	|
| 1 	| 83 	| 392 	| 8 	| 1 	|
| 2 	| 80 	| 487 	| 0 	| 16 	|
| 3 	| 51 	| 1250 	| 1 	| 39 	|
| 4 	| 184 	| 1673 	| 2 	| 43 	|
| 5 	| 212 	| 922 	| 1 	| 11 	|
| 6 	| 120 	| 739 	| 1 	| 17 	|
| 7 	| 90 	| 469 	| 0 	| 9 	|
| 8 	| 236 	| 1322 	| 0 	| 24 	|
| 9 	| 86 	| 301 	| 0 	| 6 	|
| 10 	| 208 	| 1228 	| 1 	| 20 	|
| 11 	| 206 	| 943 	| 0 	| 12 	|
| 12 	| 89 	| 375 	| 0 	| 10 	|
| 13 	| 740 	| 3516 	| 0 	| 92 	|
| 14 	| 509 	| 2221 	| 0 	| 31 	|
| 15 	| 227 	| 1197 	| 1 	| 12 	|
| 16 	| 134 	| 568 	| 0 	| 12 	|
| 17 	| 38 	| 190 	| 0 	| 4 	|  

* D3:

| Bin ID 	| Contig # 	| CDS # 	| rRNA 	| tRNA 	|
|---	|---	|---	|---	|---	|
| 1 	| 83 	| 305 	| 0 	| 3 	|
| 2 	| 225 	| 1278 	| 1 	| 34 	|
| 3 	| 51 	| 1250 	| 1 	| 39 	|
| 4 	| 725 	| 3183 	| 0 	| 59 	|
| 5 	| 48 	| 1095 	| 2 	| 36 	|
| 6 	| 237 	| 899 	| 0 	| 6 	|
| 7 	| 321 	| 2318 	| 0 	| 31 	|
| 8 	| 152 	| 944 	| 0 	| 21 	|
| 9 	| 207 	| 822 	| 0 	| 1 	|
| 10 	| 76 	| 705 	| 1 	| 8 	|
| 11 	| 266 	| 1810 	| 1 	| 33 	|
| 12 	| 279 	| 1468 	| 0 	| 17 	|
| 13 	| 72 	| 400 	| 0 	| 4 	|
| 14 	| 60 	| 212 	| 0 	| 7 	|
| 15 	| 100 	| 612 	| 0 	| 17 	|
| 16 	| 181 	| 678 	| 0 	| 7 	|
| 17 	| 148 	| 806 	| 1 	| 22 	|
| 18 	| 72 	| 282 	| 0 	| 4 	|
| 19 	| 115 	| 550 	| 0 	| 6 	|
| 20 	| 108 	| 477 	| 0 	| 15 	|
| 21 	| 222 	| 960 	| 0 	| 8 	|
| 22 	| 41 	| 2486 	| 2 	| 42 	|
| 23 	| 209 	| 1948 	| 0 	| 27 	|
| 24 	| 89 	| 692 	| 0 	| 7 	|
| 25 	| 392 	| 2202 	| 1 	| 35 	|
| 26 	| 328 	| 1521 	| 1 	| 25 	|
| 27 	| 502 	| 2631 	| 0 	| 30 	|
| 28 	| 201 	| 1319 	| 2 	| 31 	|
| 29 	| 54 	| 1586 	| 1 	| 43 	|
| 30 	| 220 	| 2722 	| 1 	| 46 	|

## 5) Mapping Evaluation: 

Following tables shows the maximum coverage and average coverage percentage in D1 and D3 samples.  
| D1 Bin_ID 	| Contig ID 	| Coverage % 	| Average Coverage % 	|
|---	|---	|---	|---	|
| 1 	| k105_124978 	| 92.1344 	| 10.96 	|
| 2 	| k105_13964 	| 48.31 	| 11.89 	|
| 3 	| k105_7617 	| 23.68 	| 8.45 	|
| 4 	| k105_8402 	| 94.56 	| 40.02 	|
| 5 	| k105_110195 	| 30.29 	| 3.54 	|
| 6 	| k105_72857 	| 94.09 	| 49.25 	|
| 7 	| k105_57907 	| 57.34 	| 16.96 	|
| 8 	| k105_39896 	| 88.15 	| 29.42 	|
| 9 	| k105_64302 	| 55.32 	| 16.66 	|
| 10 	| k105_18137 	| 36.73 	| 5.07 	|
| 11 	| k105_19389 	| 77.90 	| 17.23 	|
| 12 	| k105_50066 	| 44.66 	| 8.66 	|
| 13 	| k105_105010 	| 90.72 	| 18.92 	|
| 14 	| k105_142906 	| 36.30 	| 2.27 	|
| 15 	| k105_125332 	| 28.70 	| 2.82 	|
| 16 	| k105_13260 	| 60.77 	| 4.79 	|
| 17 	| k105_140908 	| 59.97 	| 13.96 	|

| D3 Bin_ID 	| Contig ID 	| Coverage % 	| Average Coverage % 	|
|---	|---	|---	|---	|
| 1 	| k105_71677 	| 41.4919 	| 10.844 	|
| 2 	| k105_13560 	| 52.8897 	| 9.17503 	|
| 3 	| k105_89277 	| 56.7005 	| 3.38428 	|
| 4 	| k105_39689 	| 70.7982 	| 9.09653 	|
| 5 	| k105_50368 	| 23.8422 	| 10.9508 	|
| 6 	| k105_49458 	| 87.2615 	| 14.5875 	|
| 7 	| k105_172065 	| 72.4892 	| 12.2901 	|
| 8 	| k105_128395 	| 58.3544 	| 11.4148 	|
| 9 	| k105_60242 	| 12.9803 	| 1.42509 	|
| 10 	| k105_57248 	| 82.1581 	| 47.4316 	|
| 11 	| k105_48279 	| 29.6185 	| 3.21247 	|
| 12 	| k105_45314 	| 58.2735 	| 8.78175 	|
| 13 	| k105_6550 	| 91.5607 	| 53.687 	|
| 14 	| k105_26973 	| 10.3388 	| 0.915347 	|
| 15 	| k105_4279 	| 33.5159 	| 8.60451 	|
| 16 	| k105_4153 	| 70.2095 	| 11.0377 	|
| 17 	| k105_34933 	| 88.456 	| 26.9065 	|
| 18 	| k105_164566 	| 13.3379 	| 2.04384 	|
| 19 	| k105_54290 	| 64.226 	| 5.37133 	|
| 20 	| k105_172067 	| 39.0474 	| 9.0341 	|
| 21 	| k105_162653 	| 18.8279 	| 1.945 	|
| 22 	| k105_95971 	| 23.2437 	| 5.7844 	|
| 23 	| k105_45308 	| 57.8132 	| 10.6387 	|
| 24 	| k105_6177 	| 93.35 	| 45.6568 	|
| 25 	| k105_125051 	| 90.0699 	| 26.9335 	|
| 26 	| k105_28795 	| 34.2834 	| 1.75691 	|
| 27 	| k105_110495 	| 23.1162 	| 1.67962 	|
| 28 	| k105_41380 	| 63.8767 	| 12.5936 	|
| 29 	| k105_137942 	| 42.2759 	| 11.0855 	|
| 30 	| k105_61603 	| 11.4172 	| 0.730216 	|

## 6) Phylogenetic Placement:  

* D1:  

    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862384-44187f7e-d2d3-40c9-be67-6f35ad0125b8.png" alt="bin1_bin7" 
      width="45%"/> 
     </p>
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862389-cf1a838a-21f7-4724-a23d-fcffd3acda23.png" alt="bin2_bin9" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862394-5669c106-9498-492a-85df-a7af49d699b6.png" alt="bin3_bin10_bin11_bin8_bin15_bin17" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862396-837b86dd-d7d3-4aef-8246-72d75c8fe2f6.png" alt="bin4" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862373-a7a1a0f9-8711-405a-aba2-51eb8bc3025f.png" alt="bin5" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/168862381-a139b8a3-a7ab-4271-a279-f2ad71ab436f.png" alt="bin6_bin13" 
      width="45%"/> 
     </p>
    <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/168862383-df05e5c9-25cb-4644-ab22-e9b822642b42.png" alt="bin12_bin14_bin16" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 9 - <strong>Phylogenetic placement of D1 Sample</strong> The phylogenetic placements of Bin1-Bin7, Bin2-Bin9, Bin3-Bin8-Bin10-Bin11-Bin15-Bin17, Bin4, Bin5, Bin6-Bin13, Bin12-Bin14-Bin16 are shown in the images respectively.
     </p>    

* D3:

<p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169153886-148f4753-5cdd-4131-bcf6-62bf40fb766d.png" alt="Bin1-Bin3-Bin28-Bin29" 
      width="45%"/> 
     </p>
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169155286-55921516-2d99-42ed-bff6-6393f9dbb26a.png" alt="Bin2-Bin9-Bin12-Bin15-Bin23" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169153888-6b860221-55e7-46e3-bc92-7f71b4762656.png" alt="Bin4" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169153889-406562ba-87d4-4b00-990e-6922fb6fb986.png" alt="Bin5-Bin14-Bin20" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169153891-ab4bdc07-5632-4e67-a223-13e826a16038.png" alt="Bin6-Bin7-Bin16" 
      width="45%"/>
    </p> 
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/169153894-712adcbb-4064-49a7-8812-bbbd86ddfc93.png" alt="Bin10-Bin13-Bin17-Bin24-Bin25" 
      width="45%"/> 
     </p>
    <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153896-a1457060-20e7-4b68-8b12-ba29aa7b12f4.png" alt="Bin11-Bin19" 
      width="45%"/>
    </p>  
    <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153897-299430c3-2b14-4245-89fc-e35bd0d01798.png" alt="Bin18" 
      width="45%"/>
    </p> 
   <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153898-e03491ab-9fee-41b9-a737-ce973b40c9c2.png" alt="Bin21" 
      width="45%"/>
    </p> 
   <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153900-c4d11c3c-fccd-4332-95af-40c83c3fd36c.png" alt="Bin22" 
      width="45%"/>
    </p> 
   <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153903-7df2d4cd-7099-4941-a17d-48c010ea4539.png" alt="Bin26" 
      width="45%"/>
    </p> 
   <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/169153907-6e35914a-ce58-4d5e-bb6b-518b841ba88f.png" alt="Bin27-Bin30" 
      width="45%"/>
    </p> 
    <p align = "center">
     Image 10 - <strong>Phylogenetic placement of D3 Sample</strong> The phylogenetic placements of Bin1-Bin3-Bin28-Bin29, Bin2-Bin8-Bin9-Bin12-Bin15-Bin23,Bin4, Bin5-Bin14-Bin20, Bin6-Bin7-Bin16, Bin10-Bin13-Bin17-Bin24-Bin25, Bin11-Bin19, Bin18, Bin21, Bin22, Bin26, Bin27-Bin30 are shown in the images respectively.
     </p>    



## 7) Gene Counts in Each Bin: 

<p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/168889184-891ef6f6-cec2-4dbc-ae57-cf15586e70ec.png" alt="D1_Bins" 
      width="45%"/>
    </p>
  <p align="center">
     <img src="https://user-images.githubusercontent.com/41624456/168889188-f6221cb0-bcd2-401d-b43e-b1f6dd47232b.png" alt="D3_Bins" 
      width="45%"/>
    </p>   
     <p align = "center">
     Image 11 - <strong>Gene Counts in Different Bins in D1 (top) and D3(bottom) samples.</strong>
     </p>

   
   
 



