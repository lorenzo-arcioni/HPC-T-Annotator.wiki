The purpose of this tutorial is to show an example of execution that the user can do with sequences that he finds within this repository, on your local machine. So once the database and the Diamond software have been downloaded, using the command-line tool, proceed with code generation and start the computation.

First, we start by cloning the repository into a folder on our filesystem on the HPC machine
```sh
git clone https://github.com/lorenzo-arcioni/HPC-T-Annotator
```
After that, move to the HPC-T-Annotator directory.
```sh
cd HPC-T-Annotator
```
And finally we run the **main** script with the following parameters, the computation will be completed in a few seconds.
```sh
./main.sh -i ./Tutorial/Altererythrobacter_sp/GIMP01.1.fsa_nt -t 4 -b `diamond path` -d `database path` -T blastx -p 2 -D
```
Eventually, we will find the output file of the calculation in the **tmp** directory with the name **final_blast.tsv**.