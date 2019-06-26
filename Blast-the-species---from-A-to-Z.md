1. In terminal connect to the server
```
ssh cab
```
You are in your home directory now.

2. download scripts from GitHub

```
git clone https://github.com/najasplus/retrieve_fasta.git
```
Now your home directory contains folder "retrieve_fasta" with the scripts and input description file. You change working directory to "retrieve_fasta"

```
cd retrieve_fasta
```

List the directory contents:
```
ls
```

3. Create a blast query file:

```
touch query.fa # creates the file
vi query.fa #opens it with a vi text editor
```

In VI editor: 
press <i> to go to insert mode
press <shift + ins> to paste the buffer content
press <esc> to exit insert mode
type <:wq> to save changes and exit

4. Edit the file sample_input.json in vi. Please refer to the manual for details (https://github.com/najasplus/retrieve_fasta#1-prepare-json-input-file)

Change example query file to "query.fa"
Original line:
"query": "/ebio/ecnv_projects/zebrafish_natural_variation/data/Sanger_assemblies/rerio_genomic_sequences/obelix_kcnj13_exon7_coding.fa"

Edited line:
"query": "query.fa"

5. run blast to inspect the output with given parameters
```
python3 blast_inspection.py sample_input.json
```
you can inspect the output files using command 
```
less -S <filename>
```
6. If you are satisfied, run
```
python3 retrieve_fasta.py sample_input.json
```
7. You working directory now contains files named <prefix>.<sample>.fa or <prefix>.fa that combines sequences from all requested samples.
To print out the result file on the screen:
```
cat <prefix>.fa
```
