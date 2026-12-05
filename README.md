# Titanic EDA

A small exploratory data analysis of the Titanic passenger list, done with pandas and matplotlib. I wanted to see who survived and what made a difference.

## Dataset

`titanic.csv` in the `data` folder. It lists 891 passengers with their age, sex, passenger class, fare and whether they survived.

## Questions

1. What was the overall survival rate?
2. Did survival depend on sex?
3. Did survival depend on passenger class?
4. Did survival depend on age?

## How to run

```bash
pip install -r requirements.txt
jupyter notebook titanic_eda.ipynb
```

Then run the cells top to bottom.

## Findings

- Only 38.4% of the 891 passengers survived.
- Women survived far more often than men: 74.2% vs 18.9%.
- First class passengers survived most (63.0%), then second class (47.3%), then third class (24.2%).
- Children had the highest survival rate of any age group at 50.4%, while passengers over 60 had the lowest at 22.7%.
