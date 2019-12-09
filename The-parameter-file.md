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