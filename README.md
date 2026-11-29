# SAST Quality Gate

A single GitHub Actions workflow that combines **secret scanning**, **SAST**, **dependency and IaC scanning** and **code quality analysis** into one required **quality gate** for pull requests.

> Reference implementation built for learning and portfolio purposes. Adjust severities and thresholds to your team's policy.

## Pipeline

```
          push / pull request
                  |
   +--------------+--------------+----------------------+
   |              |              |                      |
secret-scan      sast     dependency-and-iac-scan   code-quality
(Gitleaks)     (Semgrep)         (Trivy)             (SonarQube)
   |              |              |                      |
   +--------------+--------------+----------------------+
                  |
            quality-gate  (passes only if every check succeeds)
```

## Gates

| Check | Tool | Fails the gate when |
|---|---|---|
| Secrets | Gitleaks | Any secret is found in the code or Git history |
| SAST | Semgrep (`p/default`, `p/owasp-top-ten`) | A rule finding is reported |
| Dependencies, IaC, secrets | Trivy | A HIGH or CRITICAL finding with an available fix is reported |
| Code quality | SonarQube | The SonarQube quality gate is not passed |

The final job, `quality-gate`, depends on all four checks and fails if any of them did not succeed.

## Setup

1. **SonarQube (optional).** Add the repository secrets `SONAR_TOKEN` and `SONAR_HOST_URL`. Until they exist, the code-quality check is skipped and reported as successful.
2. **Make the gate mandatory.** In **Settings, Branches, Branch protection rules**, protect `main` and enable *Require status checks to pass before merging*, then select **quality-gate**.
3. **Review results.** Semgrep results appear in the **Security** tab (code scanning).

## Repository layout

| Path | Purpose |
|---|---|
| `.github/workflows/quality-gate.yml` | The combined workflow |
| `sonar-project.properties` | SonarQube project settings |
| `src/app.py` | Small sample code to scan |

## Individual tool repositories

- [gitleaks-secret-scanning](https://github.com/Gaurav77727/gitleaks-secret-scanning)
- [semgrep-sast-pipeline](https://github.com/Gaurav77727/semgrep-sast-pipeline)
- [trivy-security-scanning](https://github.com/Gaurav77727/trivy-security-scanning)
- [sonarqube-quality-analysis](https://github.com/Gaurav77727/sonarqube-quality-analysis)

## License

MIT
