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
     Image 3 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
     </p>   

* Untrimmed RNA:
    - D1  
    <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165538574-f2b4a15a-8ee7-4dd8-b5be-ef97fbbff36e.png" alt="D1_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165539280-fb9b1489-48d5-4f90-acc1-b1f4cf8eacc2.png" alt="D1_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 5 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
    </p>      
  
    - D3  
  <p align="center">
    <img src="https://user-images.githubusercontent.com/41624456/165539616-6e6659c1-2841-4719-bb33-0ab5dd9c2d3e.png" alt="D3_1_perbase" 
      width="45%"/> <img src="https://user-images.githubusercontent.com/41624456/165539627-ef6a3976-f6bd-489e-87bf-586b59be1b0c.png" alt="D3_2_perbase" 
      width="45%"/>
    </p>  
    <p align = "center">
     Image 7 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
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
     Image 7 - <strong>Graphs of Per Base Sequence Quality evaluation of forward(left) and reverse(right) reads.</strong>
     </p>    

---
## 2)MetaQuast Evaluation Results:
---  
  
* D1  
<p align="center">  
<img src="https://user-images.githubusercontent.com/41624456/166688154-a685a0c8-5ecc-4ab5-8196-f4050e83baec.png" alt="D1_Eval_Stat" width="35%" />
</p>
<p align="center">
Image 9 - <strong>MetaQuast Evaluation of D1 Sample with Statistics.</strong> 89318 contigs are found by Megahit. Only one reference genome is aligned with contigs(Synechococcus_sp._RCC307), the majority is not aligned.
</p>


* D3   
<p align="center"> 
    <img src="https://user-images.githubusercontent.com/41624456/166682038-41998edf-ee1d-4594-9c4f-fdcead9cb011.png" alt="Contig_Num" width="30.9%"/>            
    <img src="https://user-images.githubusercontent.com/41624456/166682033-d811f79e-837f-4494-9a5a-bc0334d994a4.png" alt="Largest_Contig" width="32.2%"/> 
    <img src="https://user-images.githubusercontent.com/41624456/166682035-cdb4ce5a-7e28-4531-9096-f3925e018588.png" alt="50000_Contig" width="32%"/>
</p>  
    <p align = "center">
     Image 10 - <strong>MetaQuast Evaluation of D3 Sample with Statistics.</strong> 87802 contigs are found by Megahit. Although there are more reference genomes aligned with contigs than D1 sample, still the majority of them could not be aligned. However, the largest contigs are from two reference genomes, Thioalkalivibrio_sp._ALJ17 and Thioalkalivibrio_sulfidiphilus_HL_EbGr7. Most of the aligned contigs have smaller total length than 50000 bases. 
     </p>  


  