# District data

`districts.json` powers the by-district lookup tool and the district-tailored flyer.

## Schema

Each entry is one school district:

```json
{
  "name": "Wake County Public Schools",
  "total": 12000,          // per-student total revenue
  "federal": 1200,         // per-student federal revenue
  "local": 5400,           // per-student local revenue
  "state": 5400,           // per-student state revenue
  "pct_federal": 0.10,     // federal share of total
  "pct_local": 0.45,
  "pct_state": 0.45,
  "est_cut": 45000000,     // estimated $ cut from the amendment
  "est_cut_pct": 0.18,     // cut as a share of district budget
  "est_cut_per_ada": 1800, // cut per student (avg daily attendance)
  "teachers": 800,         // teachers paid by the cut $
  "support_staff": 500,    // support staff paid by the cut $
  "ada": 25000,            // avg daily attendance
  "total_district_budget": 250000000
}
```

Fields can be null if you don't have that data for a given district.

## Where to get the data

1. **Per-student revenue** (federal, local, state breakdown): the [NCES Education
   Finance Peer Tool](https://nces.ed.gov/edfin/search/search_intro.asp) has every
   public school district in the country.
2. **Estimated cut from the amendment**: your state-level budget research org
   (e.g., Missouri uses the Missouri Budget Project's district-level analysis).
   This is the hardest piece to source — usually a one-off spreadsheet.
3. Merge them by district name. See `scripts/` (if present) or write your own
   Python/Excel merge.

## Sample data shipped here

The three sample districts in this file are placeholders. Replace with your real
state's data before publishing.
