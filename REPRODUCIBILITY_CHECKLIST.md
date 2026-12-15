# Reproducibility Checklist — ALG Grant #786

## Environment
- [ ] Notebook runs top-to-bottom from a fresh Colab/Jupyter runtime.
- [ ] Python and major package versions are recorded.
- [ ] Required downloads work without hidden local files.
- [ ] Runtime is reported when training is substantial.

## Randomness
- [ ] Random seed(s) are set and reported.
- [ ] Major project results use at least two seeds when feasible, or explain why not.
- [ ] Variability is reported rather than only the best run.

## Data
- [ ] Dataset source is identified.
- [ ] Train/validation/test separation is explicit.
- [ ] Preprocessing statistics are fit on training data only.
- [ ] Subsetting/sampling is documented.
- [ ] Dataset citation/license requirements are retained.

## Models and Evaluation
- [ ] Architecture and key hyperparameters are reported.
- [ ] Baselines are justified.
- [ ] Metrics match the task.
- [ ] Figures have titles, labels, readable legends, and short text interpretations.
- [ ] Negative/failed results and limitations are not omitted.

## Artifacts
- [ ] Required outputs are visible in the final notebook.
- [ ] External code/resources are attributed.
- [ ] No credentials, tokens, or private data are included.
