# EventFlow

**EventFlow** este o platformă cloud-native în **.NET 10** și **Microsoft Azure** pentru gestiunea evenimentelor, a ofertării între organizatori și event manageri, a repartizării echilibrate a voluntarilor, a contractelor PDF generate asincron și a operării pe ture (check-in/check-out QR, pauze, mese și creditare ore).

## Documentație

Pentru specificația completă (roluri, reguli de business, algoritmi și arhitectura detaliată în Microsoft Azure), consultă one-pager-ul proiectului:

- [docs/one-pager.md](docs/one-pager.md)

## Structura repository-ului

```text
eventflow/
├── docs/          # One-pager și documentație
├── src/           # EventFlow.Shared, EventFlow.Api, EventFlow.Functions
├── tests/         # Teste unitare (xUnit)
├── sql/           # Scripturi T-SQL (schemă, indexuri, seed)
├── infra/         # Infrastructură ca cod (Terraform)
├── scripts/       # Scripturi de testare și demo
└── .github/       # Workflow-uri GitHub Actions (CI/CD)
```