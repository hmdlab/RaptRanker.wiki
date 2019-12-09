 RaptRanker input parameters with a json file. Template file is [here]().

The basic rule of json file is following. Be careful that some `{ }`, `[]`, `,`, `:` and `""` are need for json format.

```
{
  "key":value,
  "key":"text",
  "key_as_list":[
    {
     "key_1":value,
     "key_1":"text"
    },
    {
     "key_2":value,
     "key_2":"text"
    }
  ]
}
```

## Parameters for filtering
### file_type
Set the FASTA(1) or FASTQ(2) format. For example, if you input .fastq files you would write as `"file_type":2,`.

### forward_primer,reverse_primer
The nucleotide sequences for filtering. RaptRanker extracts only the sequences whose both fix regions is the same as these. In some cases, the forward fix sequence include T7-promoter, barcode sequences, and so on. If they are inculded, please include them in forward_primer. Please note that they are "a primer-binding region" (they are in template aptamer sequence of SELEX), it is not "a primer sequence". 

### add_forward_primer,add_reverse_primer
The nucleotide sequences for secondary structure prediction. Please note that they are "a primer-binding region" (they are in template aptamer sequence of SELEX), it is not "a primer sequence". 

For example, if the template sequence is `TAATACGACTCACTATA-GGGAGCAGGAGAGAGGTCAGATG-N40-CCTATGCGTGCTAGTGTGA (T7 promoter - forward primer binding region - random region - reverse primer binding region)`, the parameters should be set as like following.

```
"forward_primer":"TAATACGACTCACTATAGGGAGCAGGAGAGAGGTCAGATG",
"reverse_primer":"CCTATGCGTGCTAGTGTGA",
"add_forward_primer":"GGGAGCAGGAGAGAGGTCAGATG",
"add_reverse_primer":"CCTATGCGTGCTAGTGTGA",
```
