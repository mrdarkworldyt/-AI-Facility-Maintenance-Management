**FMMS Facility & Maintenance** [Dashboard](#dashboard) [Assets](#assets) [Work orders](#orders) [Maintenance plan](#schedule) [Failure prediction](#predict) [Reports](#reports)

# Failure prediction

A logistic-regression model scores each asset from age, time since service, past failures, load, temperature and vibration.

Model trained in your browser on 480 synthetic maintenance histories. Accuracy on 120 held-out cases: **64%**. Treat these scores as a demonstration. Retrain on your own failure history before relying on them.

| Asset | Failure risk |  | Main drivers | Likely window |  |
| --- | --- | --- | --- | --- | --- |
| **Chiller 1** |  | 88% High | vibration and past failures | Within \~11 days |  |
| **Boiler 1** |  | 79% High | vibration and temperature | Within \~19 days |  |
| **Lift A** |  | 68% High | asset age and vibration | Within \~29 days |  |
| **AHU 3** |  | 58% Medium | vibration and asset age | Within \~37 days |  |
| **Pump P-04** |  | 58% Medium | vibration and load | Within \~38 days |  |
| **Generator 1** |  | 52% Medium | vibration and asset age | Within \~43 days |  |
| **Chiller 2** |  | 26% Low | load and asset age | Beyond 90 days |  |
| **Pump P-05** |  | 22% Low | load and vibration | Beyond 90 days |  |
| **Fire panel** |  | 20% Low | days since service and asset age | Beyond 90 days |  |
| **Lift B** |  | 19% Low | load and vibration | Beyond 90 days |  |

## What the model learned

Asset age

weight 1.34

Days since service

weight 0.67

Past failures

weight 1.63

Load

weight 0.88

Temperature

weight 0.87

Vibration

weight 1.51