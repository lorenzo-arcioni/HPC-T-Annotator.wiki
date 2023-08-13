## Benchmark 1
A performance analysis was carried out on the entire application aimed at estimating the computation times on HPC platforms and highlighting the causes of slowdowns derived from such platforms. In particular, it emerged that, while achieving excellent performance on non-overloaded machines, performance tends to decrease when using the software on machines with high competition for job execution. The ideally achievable performance of the software (expected time) is still reported in the graphs to provide a clear idea of the execution times on dedicated machines or non-overloaded ones - the expected time is the time the entire algorithm would take if all processes started at the same time. As for performance analysis, we will use the transcriptome of Hyla Sarda (Mediterranean tree frog) as a reference and annotate it using the Diamond tool on the Swiss-Prot database, respectively using: 1, 10, 100, 200, 300 processes.

$$\begin{table*}[ht]
\centering
\caption{Performance metrics for \textit{Hyla sarda} transcriptome aligment using Diamond software with Swiss-Prot database on HPC Cluster}
\begin{tabular}{ccccccc}
\toprule
\textbf{Processes} & \textbf{Expected Time (min)} & \textbf{Actual Time (min)} & \textbf{Speed-Up (Expected)} & \textbf{Speed-Up (Actual)} & \textbf{Efficiency (Expected)} & \textbf{Efficiency (Actual)} \\
\midrule
1 & 118.32 & 118.32 & 1.00 & 1.00 & 100.00\% & 100.00\% \\
10 & 93.21 & 101.38 & 1.27 & 1.17 & 12.69\% & 11.67\% \\
100 & 64.40 & 76.43 & 1.84 & 1.55 & 1.84\% & 1.55\% \\
200 & 15.08 & 26.39 & 7.85 & 4.48 & 3.92\% & 2.24\% \\
300 & 6.54 & 12.22 & 18.09 & 9.68 & 6.03\% & 3.23\% \\
\bottomrule
\label{table:hylasarda}
\end{tabular}
\end{table*}
$$

<p align="center"><img src="https://github.com/lorenzo-arcioni/HPC-Annotator/blob/main/Images/Hyla-sarda_table.png" alt="Hyla sarda times" style="height:70%; width:70%;"/></p>
<p align="center"><img src="https://github.com/lorenzo-arcioni/HPC-Annotator/blob/main/Images/Hyla-sarda_graph.png" alt="Hyla sarda Times Graph" style="height:60%; width:60%;"/></p>

We notice how the overall execution time continues to decrease as the number of processes used increases; this data does not surprise us as we expect this trend until the number of processes equals the number of sequences (in this way, each process is assigned only one sequence). However, this is not always possible, as the number of sequences can be very high and it would not be possible to have such a high number of nodes on physical machines.

## Benchmark 2

The following benchmark was executed using Diamond on the Swiss-Prot protein database, which includes taxonomic information and has a size of approximately 357MB (in the version optimized for the Diamond software). As benchmark references, the transcripts of the following organisms  were analyzed, obtained using the blastx function of the Diamond tool.

<p align="center"><img src="https://github.com/lorenzo-arcioni/HPC-Annotator/blob/main/Images/Benchmark-SP-table.PNG" alt="Organisms times" style="height:90%; width:90%;"/></p>
<p align="center"><img src="https://github.com/lorenzo-arcioni/HPC-Annotator/blob/main/Images/diamond_graph.png" alt="Organisms Times Graph" style="height:80%; width:80%;"/></p>

## Speed-Up analysis

Speed-up is a metric used to measure the improvement in performance of a program or system when executing a specific task using multiple processors or resources, compared to when using a single processor or resource. It is defined as the ratio of the time taken to complete the task using a single processor or resource, to the time taken to complete the same task using multiple processors or resources.

<p align="center"><img src="https://github.com/lorenzo-arcioni/HPC-Annotator/blob/main/Images/Hyla-sarda_speedup.png" alt="Hyla sarda Speed-Up Graph" style="height:40%; width:40%;"/></p>

As we can see, the software's speed-up is expected to increase as the number of processors available for computation increases. In other words, the more processes (jobs) we use to divide the workload of the annotation software, the greater performance gain we would have.