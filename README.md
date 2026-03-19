# Designing an Interactive Genomic Data Tool for Clinical Scientists

## 1. Problem

Clinical genomic analysis generates complex signals such as copy number variation (CNV), B-allele frequency (BAF), and sequencing depth.

While pipelines can compute these metrics reliably, **interpreting them remains a bottleneck**, especially for clinical scientists who are not computationally trained.

Existing workflows often require:
- navigating multiple files (BAM, VCF, QC outputs)  
- using command-line tools  
- manually integrating different signals  

This creates friction, slows down analysis, and increases the risk of misinterpretation.

**Goal:**  
Design a tool that allows scientists to **interactively explore and interpret genomic signals in a single, intuitive interface**, without requiring programming knowledge.

---

## 2. Users

**Primary users:**  
- Clinical lab scientists  
- Molecular diagnostics teams  

**Key needs:**
- Quickly identify abnormal regions (CNVs, LOH, structural changes)  
- Understand signal consistency across multiple data types  
- Trust the outputs without needing to inspect raw data  
- Minimize reliance on bioinformatics support for routine interpretation  

---

## 3. My Role

I designed and built an **interactive R Shiny application** to support genomic data interpretation.

**Responsibilities:**
- Translating pipeline outputs into visual representations  
- Designing user workflows for data exploration  
- Structuring how multiple signals are presented together  
- Iterating based on how scientists interpret results in practice  

---

## 4. Key Challenges

### 4.1 Ambiguity of biological signals
CNV and BAF signals are inherently noisy and context-dependent.  
The challenge was not just displaying the data, but enabling **correct interpretation without oversimplification**.

---

### 4.2 Fragmented data sources
Relevant information exists across multiple outputs:
- depth profiles  
- variant calls  
- genomic annotations  

Users typically need to mentally integrate these.

---

### 4.3 User interpretation gap
Scientists do not think in terms of:
- BAM files  
- variant calling pipelines  

They think in terms of:
- "Is this region abnormal?"  
- "What does this mean biologically?"

---

### 4.4 Risk of overwhelming the user
Displaying all available data can quickly become unusable.  
The challenge was balancing **completeness vs clarity**.

---

## 5. Design Decisions

### Layered visualization
Combined multiple signals (depth, BAF, annotations) into a unified view  
→ reduces need for cross-referencing multiple tools  

---

### Progressive disclosure
- Start with a genome-wide or chromosome-level overview  
- Allow zooming into regions of interest  

→ supports both scanning and deep inspection  

---

### Interpretation-first design
Prioritized outputs that answer:
> "What should I look at?"

Instead of exposing raw intermediate data  

---

### Default configurations
Pre-set parameters and views to reduce cognitive load  
→ users can get meaningful insights without tuning settings  

---

### Alignment with mental models
Organized visualizations based on how scientists reason about:
- genomic regions  
- abnormalities  
- biological interpretation  

---

## 6. Outcome / Impact

- Enabled scientists to explore genomic data **without writing code**  
- Reduced dependency on bioinformatics support for routine analysis  
- Improved speed of identifying clinically relevant regions  
- Provided a shared visual interface for discussion between computational and experimental teams  

---

## 7. What I Would Improve

- Add automated summaries (e.g., "likely CNV region detected")  
- Integrate ML-based prioritization of regions of interest  
- Improve UI responsiveness and scalability for larger datasets  
- Expand support for additional data types (e.g., structural variants)  

---

## 8. Screenshots (Optional)

_Add screenshots here if available:_
- Overview plot (genome-wide or chromosome-level)  
- Zoomed-in region showing CNV/BAF signals  

---

## 9. Key Takeaways

- Designing scientific tools requires translating **complex data into intuitive representations**  
- Usability and interpretability are as critical as computational accuracy  
- Iterating with real users is essential to align tools with actual workflows  
