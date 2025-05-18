---
title: ML Planning
---
> [!note] Notes:
>
> Planning a Machine Learning project can seem counter intuitive. 'How can I plan something when I don't know where the data and model will lead me?' you say? In reality, there is a methodology for a machine learning project.
>
> In a straight up development project, you will likely know more at the start of the project, such as the problem, technical, and product domains.
>
> ![dev_methodology.drawio.svg](uploads/2fce285aff63137acfe9eca3473e4596/dev_methodology.drawio.svg)
>
> A machine learning project is more exploratory but it follows a pattern. It can vary by context but a widely adopted framework is the \*\*[**Cross-Industry Standard Process for Data Mining**](https://www.datascience-pm.com/crisp-dm-2/) \*\*(CRISP-DM), adapted for machine learning:

### Machine Learning Development Lifecycle (CRISP-DM Adapted)

1. Business Understanding
   - Define the problem you're solving with ML.
   - Identify project objectives and success criteria.
2. Data Understanding
   - Collect initial data.
   - Explore the data (EDA): distributions, outliers, missing values, relationships.
   - Identify potential features and data quality issues.
3. Data Preparation
   - Clean and transform data.
   - Feature engineering (scaling, encoding, creating new features).
   - Split into training, validation, and test sets.
4. Modeling
   - Select ML algorithms (e.g., linear models, decision trees, neural networks).
   - Train models and tune hyperparameters (often via cross-validation).
   - Evaluate multiple models.
5. Evaluation
   - Assess performance using appropriate metrics (e.g., accuracy, precision, recall, RMSE).
   - Validate against business goals: is the model good enough for deployment?
6. Deployment
   - Deploy the model to production (batch or real-time).
   - Set up pipelines (e.g., CI/CD, model versioning, reproducibility).
   - Ensure monitoring is in place.
7. Monitoring and Maintenance
   - Track model performance over time (data drift, concept drift).
   - Retrain and update models as needed.
   - Monitor infrastructure (latency, failures, etc.).

### Agile Considerations

Many teams apply Agile/Scrum principles but adapt sprints to account for:

```
- Uncertainty in data exploration.
- The iterative nature of feature and model refinement.
- Experiment tracking and reproducibility.
```

If you feel the work can be completed in a single sprint, use the ML_issue template to consider the scope of the work and to help articulate the planned approach and expected results.

If the work will exceed a single sprint, consider using an Epic approach.