# Hospital data source

Both notebooks use the same 10,000 records in [medical_clean.csv](medical_clean.csv). The WGU *Medical Data Considerations and Dictionary* supplies the definitions below.

| Field | Meaning in this analysis |
|---|---|
| `ReAdmis` | Readmitted within a month of release. The classifier maps yes to 1 and no to 0. The file has no paired dates to recalculate a fixed 30-day interval. |
| `Initial_days` | Completed duration of the initial stay. The sensitivity check drops this field alone. |
| `Doc_visits`, `Services` | Count of primary physician visits and the primary service received during the stay. Both remain in the sensitivity check. |
| `TotalCharge` | Average daily charge excluding specialized treatments. Used for clustering only. |
| `HighBlood` | Indicator of high blood pressure. The dictionary does not specify who reported it. |
| `Income`, `Marital` | May describe the patient or primary insurance holder. |
| `CaseOrder` | Source row order. The models exclude this field and the identifiers. |

In the supplied file, none of the 5,563 stays under 48 days and all 2,698 stays of at least 60 days carried the readmission label. This pattern motivates the feature-timing check. The file alone does not establish how it arose or whether it would recur elsewhere.
