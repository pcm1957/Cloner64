# Cloner 64 for macOS

A DNA sequence analysis and molecular cloning application for macOS, built as a modern 64-bit replacement for Serial Cloner. Native Swift/SwiftUI for Apple Silicon and Intel Macs.

## Download and Install

1. Download the latest version from the **[Releases](https://github.com/pcm1957/Cloner64/releases)** page and unzip it.
2. Drag **Cloner 64** into your **Applications** folder.
3. Clear the download marker, as below, then open it normally.

A full user handbook (PDF) is attached to each release, and is also inside the app under Help › Cloner 64 Help.

Cloner 64 is not signed with an Apple Developer certificate, so macOS blocks it the first time you open it.

**On macOS 14 and earlier:** right-click Cloner 64 in your Applications folder, choose **Open**, then click **Open** again in the dialogue that appears. That's all.

**On macOS 15 (Sequoia) and later** that no longer works — the app may appear in the Dock but never open a window. Instead open Terminal (Applications › Utilities › Terminal), copy the line below, paste it in, and press Return:

```
xattr -dr com.apple.quarantine "/Applications/Cloner 64.app"
```

Copy the whole line including the quote marks — they are needed because of the space in "Cloner 64". If it worked, nothing is printed and you simply get a fresh prompt; Cloner 64 will then open normally. If Terminal says "Operation not permitted", switch Terminal on under System Settings → Privacy & Security → App Management and run the line again.

This removes the download quarantine marker from Cloner 64 only. It changes no other security setting.

## Features

### Files and Sequences
- Create, open, edit and save DNA and protein sequences; circular and linear topologies; undo/redo
- Multiple sequence windows open at once; welcome screen with a sample pUC19 file
- **XDNA** (.xdna) and **XPRT** (.xprt) — Serial Cloner DNA and protein formats (read/write)
- **FASTA** (.fasta, .fa, .fna; protein .faa) — read/write. A .fasta file containing protein sequence can be opened as protein
- **GenBank** (.gb, .gbk) and **APE** (.ape) — read/write
- **SnapGene** (.dna) — read, detected by its binary signature

### Sequence Editor
- Colour-coded feature overlays, line numbering, complementary strand display
- Find drawer for sequences, enzyme sites and ORFs
- Selection information: base composition, GC content, Tm and translation
- Lock/unlock editing, upper/lowercase, reverse, complement, reverse complement, RNA ↔ DNA

### Graphical Map
- Circular and linear maps with collision-avoiding feature and enzyme labels
- Restriction sites by category: unique, double, blunt, or a chosen set of enzymes
- Context-aware methylation sensitivity (Dam, Dcm, CpG)
- Change a feature's colour directly from the map
- Zoom, adjustable label size, split view with the sequence; export as PDF or PNG; print

### Sequence Map
- Text-based restriction map with cut sites marked on the sequence
- Optional translation frames above and below the DNA
- Search for a DNA or an amino acid sequence: enter DNA 5′ to 3′ or protein N to C, and both strands and the reading frames on display are searched. Each hit is highlighted on the strand or frame it belongs to, and a line under the toolbar says where the hits are
- Header records whether the map was built from the full enzyme library or from **My Enzymes** only
- Feature list with editable colours; copy and print

### Restriction Enzymes
- About 160 enzymes, with isoschizomers consolidated and methylation sensitivity data
- Add, edit or remove enzymes; changes are saved and can be exported or imported
- **My Enzymes** — star the enzymes in your freezer and limit suggestions to them, throughout the app; clear the whole list in one step to start again
- Site Usage table (cut positions, fragment sizes, methylation flags)
- Compatible Cohesive Ends reference (e.g. BamHI + BglII)

### Feature Library
- Automatic feature scanning against 147 verified elements in 11 collections: origins, selection markers, promoters, terminators, reporters, affinity and epitope tags, protease sites, linkers, regulatory and recombination elements, two-hybrid elements and primer binding sites
- Create, import and export your own collections

### Cloning Tools
- **Build a Construct** — in silico ligation with sticky-end compatibility checking, end processing (fill/trim) and construct verification
- **Predictive Cloning** — screens enzyme combinations for a vector and insert and ranks what works, laid out as three steps. Scores directionality, internal cuts, methylation and more; supports partial digests, compatible-end cross-cloning, multi-source scanning and PCR routes. In fusion mode it checks the reading frame at every junction, leaves out strategies that would not give a fusion protein, and suggests vectors carrying the same tag in another frame when no enzyme route fits
- **Shuttle Vector Routes** — finds PCR-free multi-step routes through intermediate vectors, optionally limited to the vectors you have (**My Vectors**)
- **Cloning Vector Library** — details of common vectors (cloning sites, markers, sizes), including the frame-variant families pET-28a/b/c, pET-21a/b/c, pGEX-4T-1/2/3, pGEX-6P-1/2/3 and pBAD/His A/B/C; add your own
- **Check Construct** — suggests diagnostic digests (fingerprint, feature presence, orientation, comparison with parent)
- **Virtual Cutter** — virtual digest with a simulated agarose gel, adjustable from 0.5% to 2.0%; export as PDF or PNG; print

### PCR
- **Design PCR Primers** — primers for a region, feature or ORF with Tm, GC% and primer-dimer screening; 5′ tails; circular templates; your existing primer stock is checked first; save single primers or both of a pair
- **Run a PCR** — in silico PCR with Taq (A-overhangs) or Pfu/Phusion (blunt)

### Alignment and Proteins
- **Align Two Sequences** — DNA or protein (BLOSUM62), full length (introns appear as clean gap blocks) or best local match
- Protein viewer with Clustal-style colouring, molecular weight, pI and extinction coefficient
- Kyte-Doolittle hydropathy plot with adjustable transmembrane threshold
- NCBI BLAST search (DNA and protein) pre-loaded with your sequence
- Genetic code and IUPAC code reference tables

### Help
- Context help throughout the app: turn it on from the Help menu, then hover over any control
- The welcome window shows whether a newer release is available, with a link to this page

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| ⌘N / ⇧⌘N | New DNA / Protein Sequence |
| ⌘O | Open File |
| ⌘S / ⇧⌘S | Save / Save As |
| ⌘Z / ⇧⌘Z | Undo / Redo |
| ⌘X / ⌘C / ⌘V | Cut / Copy / Paste |
| ⇧⌘V | Paste as New Sequence |
| ⌘A | Select All |
| ⌘U / ⇧⌘U | Make Uppercase / Lowercase |
| ⌘T | Translate Selection |
| ⌘L | Feature Collection |
| ⌘B | Scan for Features |
| ⇧⌘K | Build a Construct |
| ⇧⌘D | Virtual Cutter |
| ⇧⌘R | Run a PCR |
| ⇧⌘A | Align Two Sequences |
| ⇧⌘E | Export DNA as FASTA |
| ⌘P / ⇧⌘P | Print / Page Setup |
| ⇧⌘? | Context Help on/off |

## System Requirements

- **macOS** 13.5 (Ventura) or later
- **Apple Silicon or Intel**

## Building from Source

Requires **Xcode 26** or later. Clone the repository, open `Cloner 64.xcodeproj`, and choose Product → Run (⌘R).

```
DNA_Cloner_macOS/
├── Models/      Data models, file parsers, analysis logic
├── Views/       SwiftUI views, window managers, app entry point
├── Managers/    Window managers and library extensions
└── Resources/   Info.plist
```

48 Swift source files, about 45,000 lines of code.

## Acknowledgements

Inspired by Serial Cloner, created by Franck Perez, and by Christian Marck's Strider — tools that shaped how a generation of biologists worked with DNA sequences.

---

**Version**: 1.6  
**Last Updated**: December 2026  
**Platform**: macOS 13.5+
