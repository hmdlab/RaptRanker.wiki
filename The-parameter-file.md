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

## Parameters for I/O
### file_type
Set the FASTA(1) or FASTQ(2) format. For example, if you input .fastq files you would write as `"file_type":2,`.

### input_file_nums
The number of input files.

### input_file_list
The information about each input file.  `round_id`,`round_name` and `file_path` are need for each input file.
* `round_id` is the numeric ID for each input file. We recommend use the SELEX round number.
* `round_name` is the text for each input file. This text will be used in score name (ex. `"round_name":"foo1R"` 
 -> Frequency_foo1R, Enrichment_foo1R, ....).
* `file_path` is the **full-path** for the input file.

The following is an example when input three FASTQ files (5R--7R).
```
"file_type":2,
"input_file_nums":3,
"input_file_list":[
    {
      "round_id":5,
      "round_name":"Round5",
      "file_path":"/path/to/5R.fastq"
    },
    {
      "round_id":6,
      "round_name":"Round6",
      "file_path":"/path/to/6R.fastq"
    }, 
    {
      "round_id":7,
      "round_name":"Round7",
      "file_path":"/path/to/7R.fastq"
    } #In the end of input file list (between "}" and "]"), "," is NOT need.
  ],
...
```
Please note that "," needs at after "}" in case of there is next input file, and "," DO NOT need between "}" and "]" (in the case of the last input file).

## Parameters for filtering
### forward_primer,reverse_primer
The nucleotide sequences for filtering. RaptRanker extracts only the sequences whose both fix regions is the same as these. In some cases, the forward fix sequence include T7-promoter, barcode sequences, and so on. If they are inculded, please include them in forward_primer. Please note that they are "a primer-binding region" (they are in sequenced sequences), it is not "a primer sequence". 

### add_forward_primer,add_reverse_primer
The nucleotide sequences for secondary structure prediction. Please note that they are "a primer-binding region" (they are in sequenced sequences), it is not "a primer sequence". 

For example, if the template sequence is `TAATACGACTCACTATA-GGGAGCAGGAGAGAGGTCAGATG-30N-CCTATGCGTGCTAGTGTGA` (T7 promoter - forward primer binding region - random region - reverse primer binding region), the parameters should be set as following.

```
"forward_primer":"TAATACGACTCACTATAGGGAGCAGGAGAGAGGTCAGATG",
"reverse_primer":"CCTATGCGTGCTAGTGTGA",
"add_forward_primer":"GGGAGCAGGAGAGAGGTCAGATG",
"add_reverse_primer":"CCTATGCGTGCTAGTGTGA",
```

### sequence_maximum_length,sequence_minimum_length
The upper/lower limits of the length of **random region**. RaptRanker extracts only the random regions whose lengths L are sequence_minimum_length ≤ L ≤ sequence_maximum_length. We usually use +-5nt from the design (ex. 30N -> `"sequence_maximum_length":35,` and `"sequence_minimum_length":25,`).

## Prameters for clustering
