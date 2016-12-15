# Looking at read distributions:

using [RSeQC](http://rseqc.sourceforge.net/)

Provided a BAM/SAM file and reference gene model, this module will calculate how mapped reads were distributed over genome feature (like CDS exon, 5’UTR exon, 3’ UTR exon, Intron, Intergenic regions). When genome features are overlapped (e.g. a region could be annotated as both exon and intron by two different transcripts) , they are prioritize as: CDS exons > UTR exons > Introns > Intergenic regions, for example, if a read was mapped to both CDS exon and intron, it will be assigned to CDS exons.

“Total Reads”: This does NOT include those QC fail,duplicate and non-primary hit reads
“Total Tags”: reads spliced once will be counted as 2 tags, reads spliced twice will be counted as 3 tags, etc. And because of this, “Total Tags” >= “Total Reads”
“Total Assigned Tags”: number of tags that can be unambiguously assigned the 10 groups (see below table).
Tags assigned to “TSS_up_1kb” were also assigned to “TSS_up_5kb” and “TSS_up_10kb”, tags assigned to “TSS_up_5kb” were also assigned to “TSS_up_10kb”. Therefore, “Total Assigned Tags” = CDS_Exons + 5’UTR_Exons + 3’UTR_Exons + Introns + TSS_up_10kb + TES_down_10kb.
When assign tags to genome features, each tag is represented by its middle point.
RSeQC cannot assign those reads that:

hit to intergenic regions that beyond region starting from TSS upstream 10Kb to TES downstream 10Kb.
hit to regions covered by both 5’UTR and 3’ UTR. This is possible when two head-to-tail transcripts are overlapped in UTR regions.
hit to regions covered by both TSS upstream 10Kb and TES downstream 10Kb.



## Yanpings data:

    chela yanping$ read_distribution.py -i rdsh/R_LC3_BULK.sorted.unique.bam -r hg19.bed 
processing hg19.bed ... Done
Warning: The index file is older than the data file: rdsh/R_LC3_BULK.sorted.unique.bam.bai
processing rdsh/R_LC3_BULK.sorted.unique.bam ... Finished

|summary||
|---|---|
|Total Reads|46147695|
|Total Tags|53356263|
|Total Assigned Tags|51239930|


|Group               |Total_bases         |Tag_count           |Tags/Kb|
|--------------------|--------------------|--------------------|---------|           
|CDS_Exons           |35367275            |20346446            |575.29   |
|5'UTR_Exons         |13178587            |1767283             |134.10    |       
|3'UTR_Exons         |35013574            |10785264            |308.03   |         
|Introns             |1258468893          |15879994           | 12.62    |         
|TSS_up_1kb          |19441024            |131223              |6.75     |         
|TSS_up_5kb          |88270261            |269856             | 3.06      |        
|TSS_up_10kb         |162427312          | 354338              |2.18     |         
|TES_down_1kb        |20694477            |338482             | 16.36    |         
|TES_down_5kb        |89389696            |1438022            | 16.09    |         
|TES_down_10kb       |159715494           |2106605             |13.19    |         


    chela yanping$ read_distribution.py -i rdsh/R_MT1_33.sorted.unique.bam -r hg19.bed
processing hg19.bed ... Done
Warning: The index file is older than the data file: rdsh/R_MT1_33.sorted.unique.bam.bai
processing rdsh/R_MT1_33.sorted.unique.bam ... Finished

|summary||
|---|---|
|Total Reads                   |28866667|
|Total Tags                    |35552106|
|Total Assigned Tags           |34300149|


|Group               |Total_bases         |Tag_count           |Tags/Kb |
|--------------------|--------------------|--------------------|---------|  
|CDS_Exons           |35367275            |19533495            |552.30  |         
|5'UTR_Exons         |13178587            |1308377             |99.28    |         
|3'UTR_Exons         |35013574           | 6487191             |185.28  |         
|Introns             |1258468893         | 5163649             |4.10     |         
|TSS_up_1kb          |19441024            |97230               |5.00    |          
|TSS_up_5kb          |88270261           | 175350            |  1.99    |         
|TSS_up_10kb         |162427312          | 219460            |  1.35   |          
|TES_down_1kb       | 20694477           | 363503              |17.57   |          
|TES_down_5kb       | 89389696          |  1167192            | 13.06   |          
|TES_down_10kb      | 159715494        |   1587977           |  9.94     |         


   chela yanping$ read_distribution.py -i rdsh/R_MM2_19.sorted.unique.bam -r hg19.bed
processing hg19.bed ... Done
Warning: The index file is older than the data file: rdsh/R_MM2_19.sorted.unique.bam.bai
processing rdsh/R_MM2_19.sorted.unique.bam ... Finished

|Summary||
|---|---|
|Total Reads   |                22276830|
|Total Tags    |                25339911|
|Total Assigned Tags  |         24056357 |

|Group               |Total_bases        | Tag_count          | Tags/Kb|
|--------------------|--------------------|--------------------|---------|  
|CDS_Exons           |35367275           | 8668989             |245.11|
|5'UTR_Exons         |13178587            |1023381             |77.65|
|3'UTR_Exons         |35013574            |4330268             |123.67|
|Introns             |1258468893          |8721655             |6.93|
|TSS_up_1kb          |19441024            |100973              |5.19|
|TSS_up_5kb          |88270261            |224836              |2.55|
|TSS_up_10kb         |162427312           |293112              |1.80|
|TES_down_1kb        |20694477            |213596              |10.32|
|TES_down_5kb        |89389696            |714923              |8.00|
|TES_down_10kb       |159715494           |1018952             |6.38|


## Project JB7

### using JB7-B1-IG-13_S35

|Summary||
|---|---|
|Total Reads  |                 23517105|
|Total Tags     |               24308803|
|Total Assigned Tags|           15565454

|Group               |Total_bases         |Tag_count           |Tags/Kb |
|--------------------|--------------------|--------------------|---------|     
|CDS_Exons           |38597831            |1542213             |39.96     |       
|5'UTR_Exons         |17899861           | 244415             | 13.65       |      
|3'UTR_Exons         |40840862           | 935492             | 22.91       |      
|Introns             |1314525783         | 10568997            |8.04      |        
|TSS_up_1kb         | 28450585          |  99193             |  3.49       |       
|TSS_up_5kb         | 127192599           |564232              |4.44           |   
|TSS_up_10kb         |231546606          | 1109348           | 4.79            |  
|TES_down_1kb        |29649117         |   139586            |  4.71              
|TES_down_5kb       | 127730472          | 641480          |    5.02       |       
|TES_down_10kb      | 227659677         |  1164989            |5.12     |         


### using JB7-C12-IG-36_S31

|Summary||
|---|---|
|Total Reads   |                21031278 |
|Total Tags    |                23481453 |
|Total Assigned Tags    |       19998290 |

|Group              | Total_bases        | Tag_count         |  Tags/Kb   |
|--------------------|--------------------|--------------------|---------|        
|CDS_Exons           | 38597831            | 6762837             |175.21     |       
|5'UTR_Exons         | 17899861            | 731319              |40.86       |      
|3'UTR_Exons        | 40840862            | 3371824            | 82.56       |      
|Introns             | 1314525783          | 8255875            | 6.28      |       
|TSS_up_1kb          | 28450585            | 46171              | 1.62      |       
|TSS_up_5kb         | 127192599           | 183401             | 1.44        |      
|TSS_up_10kb        | 231546606          | 331176             | 1.43      |        
|TES_down_1kb         | 29649117            | 109556            |  3.70      |        
|TES_down_5kb       | 127730472           | 362074            |  2.83          |    
|TES_down_10kb        | 227659677         |  545259            |  2.40  |


### using JB7-D3-IG-40

|Summary||
|---|---|
|Total Reads |                  17870833|
|Total Tags  |                 19635880|
|Total Assigned Tags       |    16401949|


|Group               | Total_bases       | Tag_count          | Tags/Kb    | 
|--------------------|-------------------|--------------------|------------|
|CDS_Exons           | 38597831          | 4934278            | 127.84     |      
|5'UTR_Exons         | 17899861          | 480806             | 26.86      |     
|3'UTR_Exons         | 40840862          | 2676023            | 65.52      |    
|Introns             | 1314525783        | 7581107            | 5.77       |     
|TSS_up_1kb          | 28450585          | 48313              | 1.70       |     
|TSS_up_5kb          | 127192599         | 161167             | 1.27       |     
|TSS_up_10kb         | 231546606         | 280668             | 1.21       |     
|TES_down_1kb        | 29649117          | 87298              | 2.94       |     
|TES_down_5kb        | 127730472         | 302610             | 2.37       |     
|TES_down_10kb       | 227659677         | 449067             | 1.97       |     


### JB7-A8-IG-8_S36

|Summary             |                    |
|--------------------|--------------------|
|Total Reads         |           22057198 |
|Total Tags          |           25440460 |
|Total Assigned Tags |           22860857 |

|Group               |Total_bases         |Tag_count           |Tags/Kb |
|--------------------|--------------------|--------------------|--------|            
|CDS_Exons           |38597831            |9578396             |248.16  |           
|5'UTR_Exons         |17899861            |1030830             |57.59   |       
|3'UTR_Exons         |40840862            |4647345             |113.79  |          
|Introns             |1314525783          |6986464             |5.31    |          
|TSS_up_1kb          |28450585            |42612               |1.50    |          
|TSS_up_5kb          |127192599           |116466              |0.92    |          
|TSS_up_10kb         |231546606           |184743              |0.80    |          
|TES_down_1kb        |29649117            |114178              |3.85    |          
|TES_down_5kb        |127730472           |321454              |2.52    |          
|TES_down_10kb       |227659677           |433079              |1.90    |


### Using JB7-A9-IG-9_S5

|Summary||
|---|---|
|Total Reads|                   22281168|
|Total Tags  |                  25894715|
|Total Assigned Tags   |        22875597|

|Group               |Total_bases         |Tag_count           |Tags/Kb  |
|--------------------|--------------------|--------------------|---------|
|CDS_Exons           |38597831            |9364158             |242.61 |
|5'UTR_Exons         |17899861            |2448305             |136.78 |
|3'UTR_Exons         |40840862            |4579693             |112.14 |
|Introns             |1314525783          |5882533             |4.48 |
|TSS_up_1kb          |28450585            |41350               |1.45 |
|TSS_up_5kb          |127192599           |122913              |0.97 |
|TSS_up_10kb         |231546606           |207364              |0.90 |
|TES_down_1kb        |29649117            |102166              |3.45 |
|TES_down_5kb        |127730472           |279404              |2.19 |
|TES_down_10kb       |227659677           |393544              |1.73 |

### Using JB7-A10-IG-10_S28

|Summary||
|---|---|
|Total Reads   |               21351292|
|Total Tags    |                24665314|
|Total Assigned Tags|           20963298|

|Group               |Total_bases         |Tag_count           |Tags/Kb |
|--------------------|--------------------|--------------------|---------|
|CDS_Exons           |38597831            |9331028             |241.75 |
|5'UTR_Exons         |17899861            |1779988             | 43.58 |
|3'UTR_Exons         |40840862            |4502351             |110.24 |
|Introns             |1314525783          |5707054             |4.34 |
|TSS_up_1kb          |28450585            |47185               |1.66 |
|TSS_up_5kb          |127192599           |136678              |1.07 |
|TSS_up_10kb         |231546606           |229973              |0.99 |
|TES_down_1kb        |29649117            |104887              |3.54 |
|TES_down_5kb        |127730472           |297094              |2.33 |
|TES_down_10kb       |227659677           |412904              |1.81 |


### Using JB8-C3-IG-27_S7

|Summary||
|---|---|
|Total Reads                   |42081572|
|Total Tags                    |45845199|
|Total Assigned Tags           |36006515|

|Group               |Total_bases         |Tag_count           |Tags/Kb   |
|--------------------|--------------------|--------------------|----------|         
|CDS_Exons           |38597831            |9915957             |256.90    |        
|5'UTR_Exons         |17899861            |997805              |55.74     |        
|3'UTR_Exons         |40840862            |5747453             |140.73    |        
|Introns             |1314525783          |16934418            |12.88     |        
|TSS_up_1kb          |28450585            |120483              |4.23      |        
|TSS_up_5kb          |127192599           |557954              |4.39      |        
|TSS_up_10kb         |231546606           |1049443             |4.53      |        
|TES_down_1kb        |29649117            |223605              |7.54      |        
|TES_down_5kb        |127730472           |843472              |6.60      |        
|TES_down_10kb       |227659677           |1361439             |5.98      |


### Using JB6-B2_S8

|Summary||
|---|---|
|Total Reads         |          35533319|
|Total Tags     |               42940171|
|Total Assigned Tags  |         38588640|

|Group               |Total_bases         |Tag_count           |Tags/Kb   |
|--------------------|--------------------|--------------------|----------|   
|CDS_Exons           |38597831            |21548149            |558.27|
|5'UTR_Exons        | 17899861            |1241078            | 69.33|
|3'UTR_Exons        |40840862            |8374576             |205.05|
|Introns             |1314525783         | 6519249            | 4.96|
|TSS_up_1kb          |28450585            |91003               |3.20|
|TSS_up_5kb          |127192599           |191630              |1.51|
|TSS_up_10kb         |231546606           |271494              |1.17|
|TES_down_1kb        |29649117            |168889              |5.70|
|TES_down_5kb        |127730472           |470442              |3.68|
|TES_down_10kb       |227659677           |634094              |2.79|


### Using JB6-D2_S20

|Summary||
|---|---|
|Total Reads                  | 1156205|
|Total Tags  |                 | 1467295|
|Total Assigned Tags           |1364446|

|Group               |Total_bases         |Tag_count           |Tags/Kb |
|--------------------|--------------------|--------------------|----------|  
|CDS_Exons          | 38597831      |      881304            |  22.83|
|5'UTR_Exons       | 17899861         |  32143              | 1.80|
|3'UTR_Exons        | 40840862         |   301218            |  7.38|
|Introns            | 1314525783        |  112618             | 0.09|
|TSS_up_1kb         | 28450585           | 1117                |0.04|
|TSS_up_5kb         | 127192599           |4957           |     0.04|
|TSS_up_10kb        | 231546606          | 9266            |    0.04|
|TES_down_1kb       | 29649117           | 9180             |   0.31|
|TES_down_5kb       | 127730472          | 25274             |  0.20|
|TES_down_10kb      | 227659677          | 27897              | 0.12|



### Using JB6-C1_S13

|Summary||
|---|---|
|Total Reads   |                33201037 |
|Total Tags          |          37513573|
|Total Assigned Tags      |    33923458|

|Group               |Total_bases         |Tag_count           |Tags/Kb|
|--------------------|--------------------|--------------------|----------|  
|CDS_Exons           |38597831            |12473118            |323.16 |
|5'UTR_Exons         |17899861            |1065458             |59.52  |
|3'UTR_Exons         |40840862            |5322532             |130.32 |
|Introns             |1314525783          |14008415            |10.66 |
|TSS_up_1kb          |28450585            |100288              |3.52 |
|TSS_up_5kb          |127192599           |251378              |1.98 |
|TSS_up_10kb         |231546606           |374469              |1.62 |
|TES_down_1kb        |29649117            |152904              |5.16 |
|TES_down_5kb        |127730472           |481509              |3.77 |
|TES_down_10kb       |227659677           |679466              |2.98 |


### Using JB6-D6_S24

|Summary||
|---|---|
|Total Reads  |                  24465458  |
|Total Tags  |                   27421073  |
|Total Assigned Tags       |    24575371 |

|Group               |Total_bases         |Tag_count           |Tags/Kb|
|--------------------|--------------------|--------------------|----------|  
|CDS_Exons       |    38597831          |  8676355       |      224.79|
|5'UTR_Exons       |  17899861         |   738663        |      41.27    |
|3'UTR_Exons       |  40840862           | 4258645        |     104.27|
|Introns           |  1314525783         | 10146644        |    7.72|
|TSS_up_1kb        |  28450585           | 50607           |    1.78|
|TSS_up_5kb        |  127192599          | 149552       |       1.18|
|TSS_up_10kb       |  231546606          | 251337        |      1.09|
|TES_down_1kb      |  29649117           | 113066         |     3.81|
|TES_down_5kb      |  127730472          | 354458          |    2.78|
|TES_down_10kb     |  227659677          | 503727           |   2.21|


## Notes from John

###  no difference in QC between Yanping and Ifat project samples.

###  Ifat samples were processed with a 1x 48-sample SMARterv3 kit “box”, and Simon+Anja project samples with a 1x 96-sample SMARTerv3 (more recently = JB8 NextSeq data!)
### it would be worth checking any if these “JB8” samples to see if the Ifat problem has “disappeared”. -> I’ve attached an email about Simon’s samples in the “JB8” batch in case it helps?

 

In case you’re ready to “bioinformatics-QC” more of Ifat samples, there are at least 2 other Ifat samples that were MORE “limiting” for the amount of input RNA that IG_13, of which the most limiting are IG_36 and IG_40. There were 3 other Ifat samples that were LESS limiting than IG_13, and these are IG_8, IG_9 and IG_10.

 

It would be good to know more asap, as this may help instruct my next “controls” for troubleshooting this problem. For the time being, this would at least use some of Yanping and Ifat samples to repeat the SMARTerv3/Nextera-XT processing, but perhaps include Simon and/or Anja samples, if these Simon/Anja samples do not have the Ifat sample problems? Using possibly the same SMARTerv3 kit that was used for Simon+Anja samples?

# samples for analysis

all of JB7

JB6_N702_S502 (= JH8_B2),

JB6_N701_S503 (= GM1_C1),

JB6_N704_S503 (= GM4_C4),

JB6_N702_S504 (= JCK_82),

JB6_N705_S504 (= JH8_D5), and

JB6_N706_S504 (= YPG-9_D6)


JB8-N703-S503 (IG27_C3) __ 

IG27 and 26 should be similar from JB7
