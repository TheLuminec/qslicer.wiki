---
title: '#3 ML Epic Structure'
---
Here's an example structure for breaking down an ML project into smaller, sprint-sized issues in GitLab, including how to set it up with an epic and relevant sub-issues.

### Example Epic: **Train Image Classifier for Defect Detection**

#### Epic Issue:
```markdown
# 🧠 Train Image Classifier for Defect Detection

**Epic Goal:**  
Develop and deploy a machine learning model to classify defective and non-defective products from images.

---

### 📅 Sprint 1 Goals
- Data Collection and Preprocessing
- Initial Model Training & Evaluation

---

### ✅ Checklist (Linked Issues)
- [ ] [#101] Data Collection & Labeling
- [ ] [#102] Data Preprocessing & Augmentation
- [ ] [#103] Model Prototyping & Architecture Selection
- [ ] [#104] Initial Model Training
- [ ] [#105] Evaluation (Initial Metrics & Results)

---

### 🔗 Related Issues:
- [#101](#) Data Collection
- [#102](#) Preprocessing
- [#103](#) Model Prototyping
- [#104](#) Training
- [#105](#) Evaluation

---

### 📂 Dependencies:
- [ ] **#201** Data storage access
- [ ] **#202** Cloud/Compute resources

---

### 📝 Notes:
- Consider using pre-trained models for faster prototyping.
- Expect the first model to be basic, but refine in the next sprint.
```

### Breakdown into Smaller Issues (Example):

#### Issue #101: **Data Collection & Labeling**
```markdown
# 📊 Data Collection & Labeling

**Objective:**  
Gather and label images of defective and non-defective products for training the classifier.

---

### Checklist:
- [ ] Collect X images from production line (defective & non-defective)
- [ ] Label images manually or using semi-automated tools
- [ ] Store data in an accessible cloud storage bucket or database
- [ ] Document labeling procedure for future use

---

### Related Issues:
- [ ] **#102** Data Preprocessing
```

#### Issue #102: **Data Preprocessing & Augmentation**
```markdown
# 🔄 Data Preprocessing & Augmentation

**Objective:**  
Clean and preprocess collected data for model training, including augmentation techniques.

---

### Checklist:
- [ ] Resize images to target size (e.g., 224x224)
- [ ] Normalize pixel values
- [ ] Augment dataset (e.g., rotation, flipping, brightness)
- [ ] Split data into train/validation/test sets
- [ ] Ensure balanced dataset (if needed, apply synthetic data augmentation)

---

### Related Issues:
- [ ] **#101** Data Collection
- [ ] **#103** Model Prototyping
```

#### Issue #103: **Model Prototyping & Architecture Selection**
```markdown
# 🏗️ Model Prototyping & Architecture Selection

**Objective:**  
Select the model architecture for defect detection and build initial prototype.

---

### Checklist:
- [ ] Review common architectures (e.g., CNNs like ResNet, VGG)
- [ ] Prototype with a basic CNN model
- [ ] Compare initial architectures for performance
- [ ] Document chosen architecture with rationale

---

### Related Issues:
- [ ] **#102** Data Preprocessing
- [ ] **#104** Initial Model Training
```

#### Issue #104: **Initial Model Training**
```markdown
# 🏋️‍♂️ Initial Model Training

**Objective:**  
Train the first version of the model with the preprocessed dataset.

---

### Checklist:
- [ ] Set up training pipeline (use Cloud/Compute resources)
- [ ] Train model on the prepared data
- [ ] Monitor training loss/accuracy
- [ ] Save checkpoints and logs

---

### Related Issues:
- [ ] **#103** Model Prototyping
- [ ] **#105** Evaluation
```

#### Issue #105: **Evaluation (Initial Metrics & Results)**
```markdown
# 🧪 Evaluation (Initial Metrics & Results)

**Objective:**  
Evaluate the performance of the trained model using relevant metrics and compare with baseline.

---

### Checklist:
- [ ] Calculate accuracy, precision, recall, and F1 score
- [ ] Compare against baseline model (if available)
- [ ] Document results and insights
- [ ] Decide whether further training or improvements are needed

---

### Related Issues:
- [ ] **#104** Initial Model Training
```

### Example Epic & Milestone Linking in GitLab:
1. **Epic** - This acts as the overarching task that links together all related issues. It can be tagged with a milestone for a specific sprint.
2. **Linked Issues** - Each smaller task (issue) is linked to the epic and can be marked with dependencies (`blocks`, `is blocked by`) to ensure correct sequence of work.
3. **Milestones** - Set milestones for the epic. For example, `Sprint 1 - Data Collection & Training`, `Sprint 2 - Model Optimization & Deployment`.

---

### Notes:
- You can use **GitLab's "epic" feature** to link all these issues under a larger goal, or simply use the checklist and link issues within the description.
- The **dependencies** section can be used to clarify when one issue depends on the completion of another (for example, training cannot begin until data preprocessing is done).

---
