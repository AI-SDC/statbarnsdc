**ChangeLog**
Date: 04-12-2026

**This change log describes some important changes in the StatbarnSDC v1.1**

- Added new classes: Evidence and its subclass hierarchy to support risk assessment. Below are the classes added:
  - Evidence
    - CountTableEvidence
    - DependentVariableEvidence
    - DoFEvidence
    - IndependentVariableEvidence
    - MaxNumberEvidence
    - NegativeNumberCountEvidence
    - SumValueEvidence
    - Top2SumValueEvidence
    - TopNSumValueEvidence
    - ZerosAreDisclosiveEvidence

- new object property added:
  - hasEvidence

- new data property added:
  - hasStringValue
