# Module 10: Building Your Own GFF3 Parser

*Estimated time: ~25 minutes*

A **parser** is a program designed to read a structured file format, extract the important pieces, and store them in clean Python data structures (such as `dict`, `list`, and `Counter`) so you can compute summary statistics or run downstream analyses.

In bioinformatics, one of the most common annotation formats is **GFF3 (General Feature Format Version 3)**. You can read the full specification in the [Ensembl GFF3 Guide](https://useast.ensembl.org/info/website/upload/gff3.html). In short:

* GFF3 files have **9 tab-separated columns**:
  `seqid  source  type  start  end  score  strand  phase  attributes`
* Lines starting with `#` are header or comment lines.
* The 9th column (`attributes`) holds `key=value` pairs separated by `;` (for example, `ID=gene1;Name=Foo;Parent=trans1`).

---

## 1. Create a Minimal Test File (`mini.gff3`)

Before testing on a full genome annotation, let's create a small sample file named `mini.gff3`. Create a quick helper script `make_mini_gff.py` in `~/python_workshop` (or create `mini.gff3` directly in VS Code) and run it:

```python
# make_mini_gff.py
sample_gff = """##gff-version 3
chr1\tdemo\tgene\t1000\t1800\t.\t+\t.\tID=g1;Name=Gene1
chr1\tdemo\tmRNA\t1000\t1800\t.\t+\t.\tID=g1.t1;Parent=g1
chr1\tdemo\texon\t1000\t1200\t.\t+\t.\tID=g1.t1.ex1;Parent=g1.t1
chr1\tdemo\texon\t1500\t1800\t.\t+\t.\tID=g1.t1.ex2;Parent=g1.t1

chr1\tdemo\tgene\t3000\t4200\t.\t-\t.\tID=g2;Name=Gene2
chr1\tdemo\tmRNA\t3000\t4200\t.\t-\t.\tID=g2.t1;Parent=g2
chr1\tdemo\texon\t3000\t3200\t.\t-\t.\tID=g2.t1.ex1;Parent=g2.t1
chr1\tdemo\texon\t3400\t3600\t.\t-\t.\tID=g2.t1.ex2;Parent=g2.t1
chr1\tdemo\texon\t4000\t4200\t.\t-\t.\tID=g2.t1.ex3;Parent=g2.t1

chr2\tdemo\tgene\t500\t1300\t.\t+\t.\tID=g3;Name=Gene3
chr2\tdemo\tmRNA\t500\t1300\t.\t+\t.\tID=g3.t1;Parent=g3
chr2\tdemo\texon\t500\t800\t.\t+\t.\tID=g3.t1.ex1;Parent=g3.t1
chr2\tdemo\texon\t1000\t1300\t.\t+\t.\tID=g3.t1.ex2;Parent=g3.t1
"""

with open("mini.gff3", "w") as f:
    f.write(sample_gff)

print("Wrote mini.gff3")
```

Run `python make_mini_gff.py`, then click `mini.gff3` in VS Code's Explorer sidebar to verify the tab-separated columns.

---

## 2. Plan the Data Structures

We want our parser to collect:

* `feature_counts`: counts by feature type (`gene`, `mRNA`, `exon`, …)
* `genes`: `gene_id -> {seqid, start, end, strand}`
* `transcripts`: `mrna_id -> {gene_id, seqid, start, end, strand}`
* `exons_by_tx`: `mrna_id -> list of (start, end)`
* `genes_by_seqid`: `seqid -> list of gene_ids` (for per-contig statistics)

---

## 3. Write a Helper Function for Column 9 (`attributes`)

First, let's design and test a helper function `parse_attrs()` that splits semicolon-delimited `key=value` pairs into a Python dictionary:

```python
def parse_attrs(attr_field: str) -> dict:
    """
    Parse a GFF3 attributes string like 'ID=g1;Parent=g0;Name=Foo'
    into a dict. Handles empty fields '.'.
    """
    out = {}
    attr_field = attr_field.strip()
    if attr_field == "." or not attr_field:
        return out
    for chunk in attr_field.split(";"):
        if not chunk:
            continue
        if "=" in chunk:
            k, v = chunk.split("=", 1)
            out[k] = v
        else:
            # Some files have flag-like attributes without '='
            out[chunk] = True
    return out


# Quick test
print(parse_attrs("ID=g1;Parent=g0;Note=hello"))
```

---

## 4. Prototype Reading `mini.gff3` & Summary Statistics

To test our parser before turning it into a command-line script, create a prototype file called `prototype_gff3.py` containing `parse_attrs()` from Section 3 above, and append the code below directly underneath it (if you run this block on its own without `parse_attrs()`, Python will raise a `NameError`):

```python
from collections import defaultdict, Counter

feature_counts = Counter()
genes = {}                           # gene_id -> dict
transcripts = {}                     # mrna_id -> dict
exons_by_tx = defaultdict(list)      # mrna_id -> list[(start, end)]
genes_by_seqid = defaultdict(list)   # seqid -> [gene_ids]

with open("mini.gff3") as fh:
    for line in fh:
        line = line.rstrip("\n")
        if not line or line.startswith("#"):
            continue  # skip blank lines and comments

        parts = line.split("\t")
        if len(parts) != 9:
            continue  # skip malformed lines

        seqid, source, ftype, start, end, score, strand, phase, attrs = parts
        start, end = int(start), int(end)  # GFF3 uses 1-based inclusive coordinates
        a = parse_attrs(attrs)

        feature_counts[ftype] += 1

        if ftype == "gene":
            gid = a.get("ID")
            if gid:
                genes[gid] = {
                    "seqid": seqid,
                    "start": start,
                    "end": end,
                    "strand": strand,
                }
                genes_by_seqid[seqid].append(gid)

        elif ftype in ("mRNA", "transcript"):
            tid = a.get("ID")
            parent_gene = a.get("Parent")
            if tid and parent_gene:
                transcripts[tid] = {
                    "gene_id": parent_gene,
                    "seqid": seqid,
                    "start": start,
                    "end": end,
                    "strand": strand,
                }

        elif ftype == "exon":
            parent_tx = a.get("Parent")
            if parent_tx:
                exons_by_tx[parent_tx].append((start, end))

# Summary statistics
print("Feature counts:", dict(feature_counts))
print("Genes:", len(genes))
print("Transcripts:", len(transcripts))
print("Total exons:", sum(len(v) for v in exons_by_tx.values()))

# GFF3 coordinates are inclusive: length = end - start + 1
gene_lengths = {gid: (g["end"] - g["start"] + 1) for gid, g in genes.items()}
n = len(gene_lengths)
if n > 0:
    avg = sum(gene_lengths.values()) / n
    mn_gid = min(gene_lengths, key=gene_lengths.get)
    mx_gid = max(gene_lengths, key=gene_lengths.get)

    print(f"Average gene length: {avg:.1f} bp")
    print(f"Shortest gene: {mn_gid} ({gene_lengths[mn_gid]} bp)")
    print(f"Longest gene:  {mx_gid} ({gene_lengths[mx_gid]} bp)")
else:
    print("No gene features found.")

print("Genes per contig:")
for seqid, gids in genes_by_seqid.items():
    print(f"  {seqid}: {len(gids)}")

strand_counts = Counter(g["strand"] for g in genes.values())
print("Genes by strand:", dict(strand_counts))

exons_per_tx = {tid: len(exons_by_tx.get(tid, [])) for tid in transcripts}
avg_exons = sum(exons_per_tx.values()) / max(1, len(exons_per_tx))
print("Exons per transcript:", exons_per_tx)
print(f"Average exons/transcript: {avg_exons:.2f}")

exons_per_gene = defaultdict(int)
for tid, exs in exons_by_tx.items():
    gid = transcripts.get(tid, {}).get("gene_id")
    if gid:
        exons_per_gene[gid] += len(exs)

print("Exons per gene:", dict(exons_per_gene))
```

---

## 5. Turn It into a Reusable Command-Line Program (`parse_gff3.py`)

Hard-coding `"mini.gff3"` inside a script means you would have to edit the Python file every time you want to analyze a different genome! Instead, Python's built-in `argparse` module lets your script accept **any** input file path directly from the terminal.

In VS Code, create a new file in `~/python_workshop` called **`parse_gff3.py`** (**File > New File** or click the New File icon in the Explorer sidebar), paste the complete program below, and save it:

```python
# parse_gff3.py
from collections import defaultdict, Counter
import argparse

feature_counts = Counter()
genes = {}                           # gene_id -> dict
transcripts = {}                     # mrna_id -> dict
exons_by_tx = defaultdict(list)      # mrna_id -> list[(start, end)]
genes_by_seqid = defaultdict(list)   # seqid -> [gene_ids]


def parse_attrs(attr_field: str) -> dict:
    """
    Parse a GFF3 attributes string like 'ID=g1;Parent=g0;Name=Foo'
    into a dict. Handles empty fields '.'.
    """
    out = {}
    attr_field = attr_field.strip()
    if attr_field == "." or not attr_field:
        return out
    for chunk in attr_field.split(";"):
        if not chunk:
            continue
        if "=" in chunk:
            k, v = chunk.split("=", 1)
            out[k] = v
        else:
            out[chunk] = True
    return out


# --- argparse: accept the input file path from the command line ---
parser = argparse.ArgumentParser(description="Summarize a GFF3 file (simple parser).")
parser.add_argument("gff3", help="Path to input GFF3 file")
args = parser.parse_args()

with open(args.gff3, "r") as fh:
    for line in fh:
        line = line.rstrip("\n")
        if not line or line.startswith("#"):
            continue  # skip comments

        parts = line.split("\t")
        if len(parts) != 9:
            continue

        seqid, source, ftype, start, end, score, strand, phase, attrs = parts
        start, end = int(start), int(end)  # GFF3 uses 1-based inclusive coords
        a = parse_attrs(attrs)

        feature_counts[ftype] += 1

        if ftype == "gene":
            gid = a.get("ID")
            if gid:
                genes[gid] = {
                    "seqid": seqid,
                    "start": start,
                    "end": end,
                    "strand": strand,
                }
                genes_by_seqid[seqid].append(gid)

        elif ftype in ("mRNA", "transcript"):
            tid = a.get("ID")
            parent_gene = a.get("Parent")
            if tid and parent_gene:
                transcripts[tid] = {
                    "gene_id": parent_gene,
                    "seqid": seqid,
                    "start": start,
                    "end": end,
                    "strand": strand,
                }

        elif ftype == "exon":
            parent_tx = a.get("Parent")
            if parent_tx:
                exons_by_tx[parent_tx].append((start, end))

print("Feature counts:", dict(feature_counts))
print("Genes:", len(genes))
print("Transcripts:", len(transcripts))
print("Total exons:", sum(len(v) for v in exons_by_tx.values()))

# GFF3 coordinates are inclusive; length = end - start + 1
gene_lengths = {gid: (g["end"] - g["start"] + 1) for gid, g in genes.items()}

n = len(gene_lengths)
if n > 0:
    avg = sum(gene_lengths.values()) / n
    mn_gid = min(gene_lengths, key=gene_lengths.get)
    mx_gid = max(gene_lengths, key=gene_lengths.get)

    print(f"Average gene length: {avg:.1f} bp")
    print(f"Shortest gene: {mn_gid} ({gene_lengths[mn_gid]} bp)")
    print(f"Longest gene:  {mx_gid} ({gene_lengths[mx_gid]} bp)")
else:
    print("No gene features found.")

print("Genes per contig:")
for seqid, gids in genes_by_seqid.items():
    print(f"  {seqid}: {len(gids)}")

strand_counts = Counter(g["strand"] for g in genes.values())
print("Genes by strand:", dict(strand_counts))

exons_per_tx = {tid: len(exons_by_tx.get(tid, [])) for tid in transcripts}
avg_exons = sum(exons_per_tx.values()) / max(1, len(exons_per_tx))
print("Exons per transcript:", exons_per_tx)
print(f"Average exons/transcript: {avg_exons:.2f}")

exons_per_gene = defaultdict(int)
for tid, exs in exons_by_tx.items():
    gid = transcripts.get(tid, {}).get("gene_id")
    if gid:
        exons_per_gene[gid] += len(exs)

print("Exons per gene:", dict(exons_per_gene))
```

Test `parse_gff3.py` from your VS Code integrated terminal on `mini.gff3` (and try `--help` to see the automatic usage message generated by `argparse`!):

```bash
python parse_gff3.py --help
python parse_gff3.py mini.gff3
```

---

## 6. Test on a Real *E. coli* Genome Annotation

Now let's download the real *Escherichia coli* K-12 GFF3 file from NCBI, uncompress it with `gunzip`, and run the exact same `parse_gff3.py` program on it, without changing a single line of Python code!

=== "Linux / Windows (WSL)"
    ```bash
    wget --no-check-certificate https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.gff.gz
    gunzip GCF_000005845.2_ASM584v2_genomic.gff.gz
    ```

=== "macOS"
    ```bash
    curl -LO https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.gff.gz
    gunzip GCF_000005845.2_ASM584v2_genomic.gff.gz
    ```

Now run your parser on the *E. coli* annotation file:

```bash
python parse_gff3.py GCF_000005845.2_ASM584v2_genomic.gff
```

!!! info "Why Does *E. coli* Report `Transcripts: 0` and `Total exons: 0`?"
    Your parser is working properly! *E. coli* is a prokaryote without introns or RNA splicing, so NCBI RefSeq annotates coding sequences as **`CDS`** instead of eukaryotic `mRNA` and `exon` features. Look at the `Feature counts` line printed at the top of your output to verify how many `CDS` features were counted.

Next, check out optional NumPy bonus topics in [Extras (NumPy Axes & Broadcasting)](extras.md).
