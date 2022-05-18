## 1) Metabolic pathway reconstructions for chosen bins: 

In this extra analysis, I have chosen 2 bins from each samples D1 and D3. While choosing bins, I have considered them to have almost complete taxonomy, and having actual genes expressed in their assembly, i.e. they should not have only hypothetical proteins expressed the most. For that, I have chosen the following bins in order to reconstruct metabolic pathways with STRING:  

### D1-Bin1:  
According to HTSeq output, this bin has expressed Putative enoyl-CoA hydratase EchA13 protein the most. From Phylophlan tree, we can see that this bin has placed next to _Acidimicrobium ferrooxidans_, and we can by looking at its location we can assume that this bin might be from _Acidimicrobium_ genus. According to STRING, this protein is involved in numerous degradation pathways.

![image](https://user-images.githubusercontent.com/41624456/169167085-64011d5a-6efd-4f03-8675-3ec5a44e5463.png)

![image](https://user-images.githubusercontent.com/41624456/169166979-ea07b4ee-b61f-4e96-81ee-bdd4d1e39f57.png)

### D1-Bin16: 
As it can be seen from HTSeq output, this bin has expressed Elongation factor Tu the most, while it is placed under _Nitrosopumilaceae_ genus in PhyloPhlan. According to STRING, this protein is involved in the following pathway(s) in this genus:  

![image](https://user-images.githubusercontent.com/41624456/169167567-cb0a650b-d621-4be6-920a-9bb5dbbae3ec.png)
![image](https://user-images.githubusercontent.com/41624456/169167594-80dc9c2a-f456-4421-8bbc-11a8fbd23576.png)  

By looking at the graph and table, we can see that the pathway that this protein is involved with is a translational process.

### D3-Bin10:  

This bin is located under _Nitrosopumilaceae_ genus as well, and has expressed Plastocyanin protein the most. According to the pathway information by STRING, it takes role in electron transfer activity during photosynthesis. 
![image](https://user-images.githubusercontent.com/41624456/169168383-2f267e10-f0fd-4d7a-8364-766b711fc0be.png)
![image](https://user-images.githubusercontent.com/41624456/169168415-0c3d37de-aca9-4c90-9ed0-7db430690734.png)


### D3-Bin18:  
This bin is placed with _Solirubrobacterales_ family by Phylophlan, and has expressed Glutamine synthetase the most according to the HTSeq output. STRING pathway information is as the following:  
![image](https://user-images.githubusercontent.com/41624456/169168661-d2152222-4cb0-4bca-b015-5d2259351f21.png)
![image](https://user-images.githubusercontent.com/41624456/169168670-1d72734f-bd46-4b6c-a06c-eb732f602008.png)

As also the name suggests, this protein is mostly involved with synthesis pathways.

## 2) Analysis of expression data of chosen gene groups:  
For this analysis, I have chosen two genes that belongs to two different gene groups, and also expressed differently according to HTSeq analysis. One of the genes is Plastocyanin, which is involved in photosynthesis and mostly expressed in D3 samples, and the other one is Chaperone protein DnaK, which takes part in DNA replication, and mostly expressed in D1 sample. I wanted to see the expression difference of these genes in two samples.

### Plastocyanin:  
I started with Plastocyanin, and I tried to find the gene count in D1 sample bins. Plastocyanin is annotated and expressed in the following bins with the following gene counts:  
Bin3: 0  
Bin4: 763  
Bin6: 183  
Bin7: 1  
Bin8: 753  

Although the numbers for Bin4 and Bin8 seem to be high, "hypothetical protein" for Bin4 and NAD(P)H-quinone oxidoreductase subunit I(chloroplastic) gene for Bin8 has been expressed more than Plastocyanin, and the numbers are relatively small for Bin183 and almost no Plastocyanin is expressed for Bin7 and Bin3.  

### Chaperone protein DnaK:  

Following are the bins that Prokka has anotated the protein in, and they are expressed with the following gene counts:  
Bin4: 95  
Bin5: 144  
Bin8: 6  
Bin11: 2  
Bin15: 32  
Bin22: 14  
Bin23: 96  
Bin25: 29  
Bin26: 11  
Bin27: 5  
Bin28: 195  
Bin29: 83  
Bin30: 4  

Here the numbers are more meaningful since this protein takes part in DNA replication, which eventually leads to cell division, and this process happens in all prokaryotes as well, therefore, increased numbers might mean that that organism is either going through a cell division or preparing for it.
