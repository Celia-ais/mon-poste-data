# Mon poste de Data Analyst

Dépôt de vérification de mon environnement de travail.
## Outils installés

- Terminal : CMD et Git Bash
Git : version 2.52
# Mon poste de Data Analyst

Dépôt de validation de mon environnement de travail, réalisé par **Prénom Nom**.

## Outils installés

| Outil | Version | Statut |
|---|---|---|
| Git / Git Bash | git version 2.56.1.windows.2
 | OK |
| VS Code | 1.145.3
 | OK |
| Python | Python 3.14.6
 | OK |
| pandas | pandas==3.1.2 | OK |
| Notebook (Jupyter VS Code ou Colab) | jupyter_core==5.9.1 | OK |
| MySQL Server | MySQL Community Server - GPL (8.4.13) | OK |
| MySQL Workbench | MySQL Workbench 26.10.0.1. | OK |
| Power BI Desktop | Version : 2.160.1233.0 64-bit (novembre 2026) | OK |

## Structure du dépôt

- `donnees/` : fichier de ventes de Café Data (janvier 2026)git add
- `scripts/` : `hello.py` et `ventes.py`
- `notebooks/` : analyse exploratoire avec graphique
- `sql/` : requêtes MySQL
- `powerbi/` : rapport Power BI
- `captures/` : preuves de fonctionnement de chaque outil

## Lancer le projet

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/ventes.py
```

## Résultat : chiffre d'affaires par produit

| Produit | CA (euros) |
|---|---|
| ... | ... |
| **Total** | **...** |

Le même résultat est obtenu en Python, dans le notebook, en SQL et dans Power BI.

## Captures

### Terminal CMD
![CMD](captures/cmd1.png)
![CMD](captures/cmd2.png)
![CMD](captures/cmd3.png)

### Git Bash ( à faire)
![Git Bash](captures/02_gitbash.png)

### Dépôt GitHub
![GitHub](captures/03_github.png)

### Python : hello.py
![hello.py](captures/04_python_hello.png)

### Python : ventes.py
![ventes.py](captures/05_python_ventes.png)

### Notebook
![Notebook](captures/06_notebook.png)

### MySQL Workbench
![MySQL](captures/07_mysql.png)

### Power BI
![Power BI](captures/08_powerbi.png)

## Ce que j'ai appris / mes difficultés

- J'ai appris la difference entre le code et les Markdown, l'utilisation du gitignore, du CMD et du Git Bash
- J'ai eu du mal à comprendre certaine consigne, c'est assez nouveau pour moi, il ya encore quelques concepte que j'ai pas totalement compris.

