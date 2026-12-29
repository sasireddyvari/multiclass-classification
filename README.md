# Multiclass Image Classification

CNN-based image classification with training experiments, a saved model and application entry points.

**Status:** Application prototype.

## Problem and approach

Separates image model experimentation from application delivery; legacy cloud configuration illustrates deployment options.

## Architecture / workflow

```text
Image → preprocessing → CNN → predicted class → application response
```

## Advantages and trade-offs

Separates image model experimentation from application delivery; legacy cloud configuration illustrates deployment options.

No independently reproduced accuracy or currently verified cloud deployment. Historical deployment URLs are not evidence of availability.

## Repository structure

`CNN.py`, `CNN_Practice.ipynb`, `multiClassClassifierCNN_Model.h5`, `predict.py`, `app.py`, `application.py`, `templates/`, cloud configuration files.

## Installation and usage

Review `requirements.txt` in an isolated environment, inspect the model-loading and application entry points, and run only with trusted model artifacts.

## Testing and benchmarks

No independently reproduced accuracy or currently verified cloud deployment. Historical deployment URLs are not evidence of availability.

## License

No explicit license file was identified in the repository root.
