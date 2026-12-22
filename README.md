# complaint-text-classification

A notebook that trains and compares text classifiers for consumer complaints:
TF-IDF features, chi-square feature selection, then Naive Bayes, logistic
regression, random forest and linear SVC compared by cross-validation.

## It does not run as shipped

The first data cell reads

```python
df = pd.read_csv('complaints.csv')
```

and `complaints.csv` is not in this repository, so the notebook stops at the
load. Nothing else is missing: once that file is present, the rest of the
notebook runs from the loaded frame.

## What the data has to be

The notebook uses two columns, `Product` (the label) and `Consumer complaint
narrative` (the text). Those are the field names of the public CFPB Consumer
Complaint Database, and a CSV exported from it with those columns is the shape
this notebook expects. The notebook does not record where its own copy came
from, and this repository does not include it.

## Files

- `complaint classification.ipynb` - the notebook

## License

No license. The notebook follows a public example and works on a third-party
dataset: see `NOTICE`.
