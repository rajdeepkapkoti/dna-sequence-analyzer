
# 🧬 DNA Sequence Analyzer

A browser-based bioinformatics tool for DNA sequence analysis,
nucleotide composition, codon detection and protein translation.
Here is the direct demo link:https://rajdeepkapkoti.github.io/dna-sequence-analyzer/
## Overview

The DNA Sequence Analyzer is an educational bioinformatics
web application developed to simplify fundamental molecular
sequence analysis.

This project integrates concepts of biotechnology, molecular
biology and computational biology with web development.

## Features

- DNA sequence length calculation
- Nucleotide composition (A, T, G and C)
- GC content calculation and visualization
- Reverse complement generation
- FASTA file upload
- Start and stop codon detection
- DNA-to-protein translation
- Six-frame translation
- Preloaded sample DNA sequences
- Downloadable analysis reports
- DNA sequence validation
- Responsive user interface

## Technologies Used

- HTML5 — Website structure
- CSS3 — Styling and responsive design
- JavaScript — Sequence analysis and biological algorithms
- FileReader API — FASTA file processing
- Blob API — Downloadable analysis reports

## Biological Concepts

The project implements fundamental bioinformatics concepts:

- DNA nucleotide composition
- GC content
- Complementary base pairing
- Reverse complement
- Standard genetic code
- Start and stop codons
- Reading frames
- Protein translation

## How to Use

1. Enter a DNA sequence, select a sample sequence,
   or upload a FASTA file.
2. Click Analyze Sequence.
3. View the sequence analysis results.
4. Download the analysis report if required.

## Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Open index.html in any modern web browser.

No additional software, libraries or installation is required.

## Example

Input DNA sequence:

ATGGCTAAATGA

Expected results:

| Parameter | Result |
|---|---|
| Sequence length | 12 bp |
| GC content | 33.33% |
| Adenine | 5 |
| Thymine | 3 |
| Guanine | 3 |
| Cytosine | 1 |
| Reverse complement | TCATTTAGCCAT |
| Protein translation | MAK* |

The asterisk (*) represents a stop codon.

## Limitations

- Supports standard DNA nucleotides A, T, G and C only.
- FASTA upload processes the first sequence record only.
- Codon detection is limited to the first forward reading frame.
- Translation uses the standard genetic code.
- Translation stops at the first in-frame stop codon.
- Does not perform complete gene prediction or sequence alignment.
- Intended for educational use, not clinical diagnosis.

## Future Improvements

- Open Reading Frame (ORF) detection
- Multiple FASTA sequence analysis
- RNA sequence analysis
- Support for ambiguous nucleotide symbols
- Sequence alignment
- Amino acid composition analysis
- Python and Biopython integration

## Learning Outcomes

Through this project, I developed practical skills in:

- Fundamental bioinformatics algorithms
- Computational DNA sequence analysis
- JavaScript programming
- Front-end web development
- Software testing and debugging
- Scientific software documentation

## Developer

**Rajdeep Singh Kapkoti**

B.Tech Biotechnology

Harcourt Butler Technical University (HBTU), Kanpur

## Acknowledgements

This project was developed as a self-learning initiative
with AI-assisted programming guidance to explore the
intersection of biotechnology and computational biology.
