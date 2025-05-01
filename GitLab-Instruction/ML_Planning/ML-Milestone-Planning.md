---
title: '#1 ML Milestone Planning'
---


If machine learning work extends over **multiple sprints**, your planning should break down the work into **epics, milestones, and granular issues**. Here’s how you can organize it in GitLab for clear sprint-based tracking:

---

### 🔁 Multi-Sprint ML Work Breakdown Strategy

#### 1. **Create an Epic for the Major ML Goal**
   - **Example Epic**: `Epic: Develop ML Model for Student Dropout Prediction`
   - Use this to group all related issues across sprints.
   - Track long-term progress and discussions here.

#### 2. **Define Sprint Milestones**
   - In GitLab, create a **milestone for each sprint** (e.g., `Sprint 1`, `Sprint 2`, etc.).
   - Assign issues to milestones so you can track sprint-specific progress.

#### 3. **Break the Epic Into Smaller, Sprint-Sized Issues**
Each issue should be achievable within a single sprint. **Here’s an example breakdown**:

---

**🧠 Epic: Student Dropout Prediction Model**

- 🔹 **Sprint 1 (Exploration & Setup)**
  - Issue: Set up ML dev environment and tooling
  - Issue: Collect and validate initial dataset
  - Issue: Perform exploratory data analysis (EDA)

- 🔹 **Sprint 2 (Model Baseline)**
  - Issue: Feature engineering for demographic and engagement data
  - Issue: Train baseline model (e.g., logistic regression)
  - Issue: Evaluate baseline using F1 and ROC-AUC

- 🔹 **Sprint 3 (Model Improvement)**
  - Issue: Test tree-based models (e.g., Random Forest, XGBoost)
  - Issue: Tune hyperparameters using grid search
  - Issue: Analyze feature importance

- 🔹 **Sprint 4 (Deployment Prep)**
  - Issue: Package model with MLflow or similar
  - Issue: Prepare REST API endpoint
  - Issue: Write model card + documentation

---

#### 4. **Labeling and Linking**
- Use **labels** like `ml`, `data`, `training`, `deployment`, and `research` for filtering and clarity.
- Use **linked issues** within the epic or each other to show dependencies (`blocks`, `is blocked by`, etc.).

---

### ✅ Benefits

- Clear ownership of each piece per sprint
- Visibility into long-term and short-term goals
- Better prioritization and sprint planning
- Easy burndown charts using GitLab's milestone tracking

---

Would you like a visual diagram or GitLab board example showing how this looks in practice?