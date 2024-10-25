# Summary of Class Notes Part II

You can also check the GitHub page, [Intro_to_Linux_for_HPC](https://github.com/vari-bbc/Intro_to_Linux_for_HPC/tree/main) or the book page https://vari-bbc.github.io/Intro_to_Linux_for_HPC/index.html

## FASTQ File Structure
- A **FASTQ file** consists of sequences, with each read starting with an "@" symbol.
- Each read has **four lines**:
  1. Identifier
  2. Sequence
  3. Separator line
  4. Quality scores

## Read Counting in FASTQ Files
- The number of reads in a FASTQ file can be estimated by:
  - **Counting lines** that start with "@" using the command:
    ```bash
    grep -c '^@' <filename>
    ```
  - **Dividing the total number of lines by 4**, since each read occupies four lines.
  - To count all occurrences of "@", use:
    ```bash
    grep '@' <filename>
    ```

## Checksum and File Integrity
- To ensure data integrity, generate **MD5 checksums** for FASTQ files in a directory using:
    ```bash
    md5sum <filename>
    ```

## Using zcat with FASTQ Files
- The `zcat` command can be used to view the contents of gzipped FASTQ files. It can also be piped into other commands for processing, such as:
    ```bash
    zcat <filename>.gz | wc -l
    ```
  - This counts the lines, which can then be divided by 4 to estimate the number of reads.

## Understanding .gz vs .zip
- `.gz` files are compressed using the Gzip algorithm, typically used for single files.
- `.zip` files can compress multiple files and folders and are handled differently.

## Salmon for RNA-Seq Data
- Salmon is a tool for quantifying transcript abundance from RNA-seq data.
- Outputs include:
  - TPM (Transcripts Per Million)
  - NumReads
  - Saved in files like `quant.sf`
- Salmon normalizes data for better comparisons across samples.

## TPM vs RPKM
- **RPKM (Reads Per Kilobase of transcript per Million mapped reads)**:
  - Normalizes expression within samples.
  - Less reliable for comparisons across samples.
- **TPM (Transcripts Per Million)**:
  - Offers better reliability for comparisons due to its two-step normalization process.
  - Preferable for analyzing gene expression levels.

## SLURM Command Explanation
- The command for resource allocation is:
    ```bash
    srun -p quick --nodes=1 --ntasks-per-node=1 --time=01:30:00 --pty bash
    ```
  - `--ntasks-per-node=1` specifies one CPU per node.

## Command Line Tips and Tricks

### Common Characters
- **Slash (/)**: Used in Unix-like systems for paths and URLs (e.g., `/root`, `http://example.com`).
- **Backslash (\)**: Used in Windows file paths (e.g., `C:\Program Files`) and as an escape character in programming.
- **Tilde (~)**: Represents the home directory of the current user in Unix-like systems (e.g., `~/Documents`).
- **Dot (.)**: Represents the current directory (e.g., `./`) and is used in file extensions (e.g., `file.txt`).
- **Root Directory (/)**: The top-level directory in Unix-like systems.

### Paths
- **Relative Path (./Data)**: Starts from the current directory. For example, `./Data` refers to the Data folder located within the current directory.
- **Absolute Path (/home/user/Data)**: Specifies the location from the root directory, regardless of the current directory.

### Command Line Syntax
- **Syntax**: `command [options] [arguments]`

### Example Commands
- To list files in long format in the specified directory:
    ```bash
    ls -l /home/user
    ```
- To search for "error" in `logfile.txt`, ignoring case:
    ```bash
    grep -i "error" logfile.txt
    ```
- To copy directories recursively:
    ```bash
    cp -r /source/folder /destination/folder
    ```

### Executing Commands
- Type your command and press Enter or Return to execute it.

### Case Sensitivity
- Linux is case-sensitive. For example, `File.txt`, `file.txt`, and `FILE.TXT` are different files.

### Handling Spaces
- Use underscores (_) or enclose names in quotes ("") or escape spaces with backslashes (\) to handle spaces in file names.

### Autocomplete
- Press Tab to autocomplete commands or file names. Double-tapping Tab shows all possible completions.

### Wildcards
- Use the asterisk (*) to match any characters in file names:
    - To list all files and directories:
        ```bash
        ls *
        ```
    - To list all .txt files:
        ```bash
        ls *.txt
        ```

### Canceling Commands
- Press Control + C to cancel a running command in the terminal.



---
# Class Notes Part III

## STAR and Salmon RNA-seq Workflow

1. **Clone RNA-seq Workflow Repository**
   `git clone https://github.com/vari-bbc/rnaseq_workflow.git rnaseq_workflow_testrun`
   - Replace "rnaseq_workflow_testrun" with your desired folder name.

2. **Create Symbolic Links for Raw Data**
   `ln -sr ../../0_fastqs/* ./raw_data`

3. **Extract Species Information**
   `cat /varidata/research/projects/bbc/versioned_references/2023-05-03_15.28.41_v12/bin/species.tsv | cut -f2-3`

## MultiQC Metrics
- **% Aligned**: If below 90%, it may indicate incorrect species identification.
- **% rRNA**: Should be between 0.6% - 0.8%.
- **% Duplicates**: Less than 70% is acceptable; 40% - 50% is excellent.

## Creating an R Project in RStudio
Benefits of using an R Project:
1. **Organized Working Directory**: Keeps project files (R scripts, data, figures) together.
2. **Automatic Working Directory Setup**: RStudio sets the working directory to the project folder upon opening.
3. **Reproducibility**: Code and files remain organized for easier result reproduction.
4. **Version Control Integration**: Supports package development and version control.

## Prefiltering Genes in R
- **Keep Genes with Total Read Counts ≥ 10**
   `keep <- rowSums(counts(dds)) >= 10 # counts() is the same as assay(dds, "counts")`
   `message(str_glue("Keeping {sum(keep)} genes."))`
   `dds <- dds[keep, ]`
   `dim(dds)`
   `dim(se)`

## R Markdown Book
- Example of converting data to a data frame:
   `ego_BP_df <- ego_BP |> as.data.frame() |> vs %>%`
