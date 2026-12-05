
Published December 5, 2026 | Version v2.1.1


# This implementation guide documents the structure, workflows, datasets, and analytical artifacts across The Code.zip  supporting the paper "Same Patient, Different Words, Different Diagnosis? Evaluating Semantic Stability in Clinical LLMs" on DiagnosisQA and MedQA-USMLE.

Purpose: Evaluates prompt sensitivity and semantic stability of clinical LLMs across DiagnosisQA and MedQA-USMLE.

1.	Data folder: Stores the raw source datasets (DiagnosisQA_Full and MedQA-USMLE_Full).
2.	Candidates (Generated candidates folder): Contains the 100×10 generated paraphrase sets alongside their NLI-verified outputs.
3.	NLI Thresholds (NLI-verified- for various threshold values folder): Organizes the threshold-filtered JSONL files and acceptance rate charts across values ranging from 0.70 to 0.90.
4.	Clinical Audits (LLM-as-a-Judge & Clinical Audit Artifacts folder): 
-	LLMs-as-a-Judge folder: Contains these subfolders:
	a)- GPT-5.2-As-Judge: Contains NLI-verified candidate JSONL files evaluated/associated with GPT-5.2 acting as judge across        both datasets (MedQA and DiagnosisQA).
  b)-MedLlama3-As-Judge: Contains NLI-verified candidate JSONL files evaluated/associated with MedLlama3 acting as judge           across both datasets (MedQA and DiagnosisQA).
 	c)-NLI-filtered-Charts-Figures: summary charts visualizing NLI filtering outcomes.

-	Clinical Audit Artifacts folder: The Excel files include data for verification and comparisons between physicians' opinions  and the results obtained using (GPT-5.2 + MedLlama3) as evaluation tools.
  
5.	Generation & NLI Notebooks: The variations generation notebook creates the prompt variants, while the NLI-validation notebook handles NLI filtering.
6.	Inference Notebooks: Sensitivity analysis-OpenAI, Sensitivity Analysis-Ollama, sensitivity analysis-hugging face, and sensitivity analysis-local notebooks execute the model evaluations.
7.	Analysis Notebooks: Comparative analysis; compile results. These notebooks aggregate and compare experimental outcomes.
8.	Outputs & Assets (Outputs + Predictions/16  LLMs): Stores prediction JSONLs, full-precision runs, CSV/LaTeX tables (RQ1_results, Table 6 - results, tables), and PDF/PNG figures.
