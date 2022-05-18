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


