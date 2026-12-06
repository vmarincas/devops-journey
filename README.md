# devops-journey

Drumul meu de la RPA (UiPath) la Azure DevOps Engineer, documentat zi de zi.

O singură aplicație crește săptămână de săptămână: de la un script Bash până la un serviciu
(Python, FastAPI + Postgres) care rulează în producție pe Azure, cu infrastructură ca cod,
CI/CD, Kubernetes și monitorizare.

## Structura

```
devops-journey/
├── README.md            # ce e proiectul, arhitectura, cum se rulează
├── LOG.md               # jurnalul zilnic, cea mai nouă zi sus
├── weeks/               # notițe + exerciții pe săptămână
├── app/                 # aplicația (Python, FastAPI + Postgres)
├── infra/               # Terraform / Bicep
├── k8s/                 # manifeste, Helm chart
├── tests/               # testele săptămânale, cu răspunsurile mele
├── flashcards/          # cardurile Anki, ca TSV
└── .github/workflows/   # CI/CD
```

## Reguli de lucru

- Nimic direct pe `main`: fiecare schimbare intră printr-un branch și un pull request.
- Branch-uri: `feat/...`, `fix/...`, `docs/...`, `chore/...`, `test/...`.
- Commit-uri în format [Conventional Commits](https://www.conventionalcommits.org/):
  `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`, `test: ...`.
- Fără secrete în cod: chei, token-uri, parole și connection string-uri stau în afara repo-ului.
- `LOG.md` se completează în fiecare zi de lucru.

## Stadiul

Săptămâna 0: setup.
