AGRI-FOOD CONFERENCE PAPER - REPRODUCIBILITY PACKAGE

Research Paper.docx: manuscript before the consistency revision (kept unchanged).
Research Paper - tracked changes.docx: revised manuscript; every text and table change is a Word tracked change, with comments on points to confirm. Figure 4 and Figure D1 were replaced with figures regenerated from the new run (image changes are not tracked by Word).
Secondary_Data_and_Simulation_Results.xlsx: published Canadian agricultural context and the synthetic simulation output of the same run as the manuscript tables.
Digital_Twin_Demo.html: standalone conceptual illustration; NOT a live digital twin and NOT connected to the Python simulation. Its numbers are not results of the paper.
code/sim.py: simulation model.
code/experiments_revised.py: experiment runner; writes simulation_results/.
code/update_excel.py: copies simulation_results/ into the Excel workbook.
code/README_REVISED.md: how to reproduce the results.
code/_original/: pre-correction code, kept for provenance only.
simulation_results/: summaries, scenario results, sensitivity, paired comparisons, figures, metadata and replication outputs.

Reported run: main experiment 100 replications x 600 loads per scenario (seed 2026); sensitivity 40 x 600 per setting (seed 7001).

No primary field data or live IoT data are included. Ollama/Qwen were not used in the reported experiments.

Before formal conference submission, check the conference's rules on supplementary files and on the AI-use declaration added to the manuscript.
