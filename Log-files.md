The software generates a log file, **general.log**, that contains all the information about all the computations performed, allowing the user to have a broad overview of how to adjust the waiting time and memory of the individual process.
This is an example of **general.log** file content.
```sh
Starting timestamp#2023-05-03 20:24:52
Input file: ./input/input.fa
Processes: 2
Out-format: 6 qseqid sseqid slen qstart qend length mismatch gapopen gaps sseq
Diamond: yes
Tool: blastx
Binary: /home/lorenzo/Documenti/diamond/diamond
Database: /home/lorenzo/Documenti/swiss-prot/swissprot.dmnd
Sequences: 100
Average runtime: 0:03:09

Max runtime: 0:03:10

Min runtime: 0:03:09

Ending timestamp#2023-05-03 20:28:05
Total elapsed time: 00:03:13
```