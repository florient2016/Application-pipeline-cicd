# Project 1 : projet « payment-validator »

# Entreprise: TechCorp Solutions

# Objectif:
À la fin de ce lab, vous saurez:
- configurer Git, 
- créer la structure complète d’un projet Python, 
- implémenter un validateur de paiement incluant la vérification Luhn, 
- rédiger une documentation README.md, 
- ignorer les fichiers temporaires, réaliser des commits selon « Conventional Commits » et explorer l’historique avec plusieurs formats de << git log >>.

# Contexte:
Marie, développeuse frontend, doit créer un nouveau microservice de validation de paiement. La semaine dernière, elle a perdu deux jours de travail après avoir copié des fichiers manuellement et écrasé une version plus récente. Pour éviter toute nouvelle perte de code et instaurer de bonnes pratiques, elle initialise un dépôt Git et met en place une structure Python testable dès le premier jour, avec documentation, dépendances et historique lisible.

## *Step 1:* Configurer Git
Exécutez la commande de configuration du nom d’utilisateur afin d’identifier correctement l’auteur des commits. La commande exacte à exécuter est :
```bash
git config --global user.name "Marie Dupont <CHANGE_ME>"
```
Cette commande enregistre dans le fichier de configuration global de Git le nom d’auteur qui sera attaché à tous les futurs commits sur la machine.

Configurez maintenant l’adresse e-mail utilisée pour les commits avec la commande complète suivante :

```bash
git config --global user.email "marie.dupont@techcorp.example <CHANGE_ME>"
```
Cette commande garantit que les systèmes d’audit de TechCorp relieront chaque commit à la bonne personne.

Definir l’éditeur par défaut que Git ouvrira pour rédiger les messages de commit et de merge.
```bash
git config --global core.editor "code --wait"
```
L’option --wait force VS Code à bloquer jusqu’à la fermeture du fichier, ce qui permet à Git d’attendre que le message soit enregistré.

Definir la branche par defaut
```bash
git config --global init.defaultbranch "main"
```

Vérifiez la configuration appliquée
```bash
git config --global --list
```

## *Step 2:* Créer la structure du projet Python « payment-validator »
Créez un répertoire de travail propre et initialisez un dépôt vide. Utilisez la séquence de commandes suivante dans un terminal à l’emplacement souhaité :
```bash
mkdir -p $HOME/payment-validator
cd ~/payment-validator
git init
```
La commande git init crée le sous-répertoire .git contenant l’index et la configuration locale

Mettez en place la structure Python standardisée qui sépare le code applicatif, les tests et la documentation.
```bash
mkdir -p src/payment_validator tests docs
touch src/payment_validator/__init__.py README.md requirements.txt .gitignore pytest.ini
```

## *Step 3:* Ajout de code validateur de paiement
Créez le fichier src/payment_validator/validator.py.
Ce fichier contient les lignes de code pour la validation de montants, de devises et des numéros de carte par l’algorithme de Luhn :

```bash
# src/payment_validator/validator.py
from __future__ import annotations

from dataclasses import dataclass
from decimal import Decimal, InvalidOperation, ROUND_HALF_UP
from typing import Iterable, Set


@dataclass(frozen=True)
class ValidationResult:
    """Représente le résultat d'une validation.

    Attributes
    ----------
    ok : bool
        Indique si la validation est passée.
    message : str
        Détail lisible sur la raison d'échec ou de succès.
    """

    ok: bool
    message: str


class PaymentValidator:
    """Valide les champs essentiels d'une transaction de paiement.

    Cette classe offre trois méthodes principales:
    - validate_amount: vérifie que le montant est numérique, positif et avec deux décimales.
    - validate_currency: vérifie que la devise appartient à une liste autorisée.
    - validate_card_number: vérifie le numéro de carte via l'algorithme de Luhn.

    Parameters
    ----------
    allowed_currencies : Iterable[str]
        Ensemble des devises ISO 4217 autorisées, par exemple {"EUR", "USD", "GBP"}.
    """

    def __init__(self, allowed_currencies: Iterable[str]) -> None:
        self._allowed: Set[str] = {c.upper() for c in allowed_currencies}

    def validate_amount(self, amount: str | Decimal) -> ValidationResult:
        """Valide le montant en s'assurant qu'il est positif et à 2 décimales.

        Le montant est normalisé à deux décimales avec arrondi demi-supérieur.

        Parameters
        ----------
        amount : str | Decimal
            Montant fourni par l'appelant, souvent sous forme de chaîne issue d'un formulaire.

        Returns
        -------
        ValidationResult
            Résultat avec message explicite.
        """
        try:
            dec = Decimal(str(amount))
        except (InvalidOperation, ValueError):
            return ValidationResult(False, "Montant invalide: impossible de le convertir en nombre décimal.")

        if dec <= Decimal("0"):
            return ValidationResult(False, "Montant invalide: doit être strictement positif.")

        quantized = dec.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
        if quantized != dec and dec.as_tuple().exponent < -2:
            return ValidationResult(False, "Montant invalide: plus de deux décimales détectées.")
        return ValidationResult(True, "Montant valide.")

    def validate_currency(self, currency: str) -> ValidationResult:
        """Valide que la devise est autorisée.

        Parameters
        ----------
        currency : str
            Devise ISO 4217 en trois lettres.

        Returns
        -------
        ValidationResult
        """
        if not currency or len(currency) != 3:
            return ValidationResult(False, "Devise invalide: format ISO 4217 attendu à trois lettres.")
        code = currency.upper()
        if code not in self._allowed:
            return ValidationResult(False, f"Devise non prise en charge: {code}.")
        return ValidationResult(True, "Devise valide.")

    def validate_card_number(self, card_number: str) -> ValidationResult:
        """Valide un numéro de carte par l'algorithme de Luhn.

        L'algorithme de Luhn consiste à doubler un chiffre sur deux en partant de la droite,
        soustraire 9 si le résultat est supérieur à 9, puis vérifier que la somme modulo 10 est nulle.

        Parameters
        ----------
        card_number : str
            Numéro de carte fourni, espaces et tirets autorisés.

        Returns
        -------
        ValidationResult
        """
        if not card_number:
            return ValidationResult(False, "Numéro de carte manquant.")
        digits = [ch for ch in card_number if ch.isdigit()]
        if len(digits) < 12 or len(digits) > 19:
            return ValidationResult(False, "Numéro de carte invalide: longueur attendue entre 12 et 19 chiffres.")
        total = 0
        parity = (len(digits) - 2) % 2
        for idx, ch in enumerate(digits):
            d = int(ch)
            if idx % 2 == parity:
                d *= 2
                if d > 9:
                    d -= 9
            total += d
        if total % 10 != 0:
            return ValidationResult(False, "Numéro de carte invalide: échec de la vérification Luhn.")
        return ValidationResult(True, "Numéro de carte valide.")
```
L’algorithme de Luhn est implémenté sans dépendances externes.
Une alternative serait d’extraire luhn_check en fonction pure pour réutilisation par d’autres validateurs, mais garder la méthode au sein de la classe rend l’API plus simple pour l’équipe.

Ajout des tests unitaires de base dans tests/test_validator.py pour valider le comportement

```bash
# tests/test_validator.py
from decimal import Decimal

from payment_validator.validator import PaymentValidator


def test_validate_amount_ok():
    pv = PaymentValidator({"EUR", "USD", "GBP"})
    res = pv.validate_amount("12.50")
    assert res.ok is True
    assert "valide" in res.message.lower()


def test_validate_amount_too_many_decimals():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_amount("1.234")
    assert res.ok is False
    assert "deux décimales" in res.message.lower()


def test_validate_currency_supported():
    pv = PaymentValidator({"EUR", "USD"})
    res = pv.validate_currency("eur")
    assert res.ok is True


def test_validate_currency_unsupported():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_currency("JPY")
    assert res.ok is False
    assert "non prise en charge" in res.message


def test_validate_card_number_luhn_ok():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_card_number("4539 1488 0343 6467")  # Visa de test valide
    assert res.ok is True


def test_validate_card_number_luhn_fail():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_card_number("4539 1488 0343 6460")
    assert res.ok is False
    assert "luhn" in res.message.lower()
```
Ces tests valident un « happy path » et quelques erreurs typiques. Le choix d’une carte Visa de test connue pour passer Luhn rend le test déterministe.
En production, vous n’utiliseriez pas de véritables PAN (Primary Account Numbers) et remplaceriez par des numéros de test fournis par les PSP.

Mettre a jour le fichier requirements.txt
```bash
pytest==8.2.1
pytest-cov==5.0.0
```

Créez un pytest.ini pour configurer la découverte et la couverture de code :
```bash
[pytest]
addopts = -q --cov=payment_validator --cov-report=term-missing
testpaths = tests
```
Cette configuration exécute les tests en mode concis, calcule la couverture sur le package payment_validator et affiche les lignes manquantes.

cree un fichier .gitignore adapté aux projets Python pour éviter de versionner des artefacts temporaires et des environnements virtuels :
```bash
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# Distribution / packaging
.build/
dist/
build/
.eggs/
*.egg-info/

# Virtual environments
.venv/
venv/

# Pytest / coverage
.pytest_cache/
.coverage
htmlcov/

# IDEs
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```
Complétez un README.md dès le départ pour clarifier l’intention du service et fournir un exemple de démarrage rapide :

#---------------------------------------------------------
# payment-validator

Service Python de validation de paiements pour TechCorp Solutions.

## Description

Ce composant vérifie trois éléments critiques avant toute tentative d'autorisation:
1. Le montant est positif et exprimé avec deux décimales.
2. La devise appartient à une liste blanche (ISO 4217).
3. Le numéro de carte passe la vérification de Luhn.

## Installation

Créer un environnement virtuel et installer les dépendances:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
#----------------------------------------------------------

Example d'utilisation
```bash
from payment_validator.validator import PaymentValidator

pv = PaymentValidator({"EUR", "USD", "GBP"})
print(pv.validate_amount("12.50"))
print(pv.validate_currency("EUR"))
print(pv.validate_card_number("4539 1488 0343 6467"))
```
Tests
```bash
pytest
```

## *Step 4:* Premiers commits « Conventional Commits » et exploration d’historique
Initialisez l’environnement virtuel localement pour vérifier les tests avant de committer. 
Exécutez la séquence complète ci-dessous :
```bash
python3 -m venv .venv 
source .venv/bin/activate 
pip install --upgrade pip 
pip install -r requirements.txt 
pytest
```
Cette chaîne crée l’environnement, active le contexte, met à jour `pip`, installe les dépendances et lance les tests. 
Un échec indique un problème de chemin d’import, souvent corrigé en ajoutant un fichier `__init__.py` manquant ou en exécutant `pytest` depuis la racine.

Ajoutez tous les fichiers au stage Git et réalisez les premiers commits . 
Utilisez les commandes exactes suivantes :
```bash
git add .
git commit -m "chore(repo): initial project structure with src/tests/docs"
git commit --allow-empty -m "docs(readme): add project description and quickstart"
git add .
git commit -m "feat(validator): implement amount, currency and Luhn checks with tests"
```

Le premier commit structure le dépôt, le second illustre un commit documentaire, le troisième introduit la fonctionnalité. 
L’option `--allow-empty` est employée ici pour montrer un commit documentaire dissocié, bien que dans la pratique vous regrouperiez README et structure initiale. Git répond avec des SHA pour chaque commit. Un message « nothing to commit, working tree clean » signifie que rien n’a changé, ce qui se résout en re-vérifiant le stage via `git status`.

Explorez l’historique de manière lisible avec différentes variantes de `git log` :

```bash
git log --oneline
git log --graph --decorate --oneline --all
git log --pretty=format:"%h %ad | %s%d [%an]" --date=iso
```

La première commande montre une liste condensée, 
la seconde affiche le graphe des branches, 
la troisième produit un formatage horodaté ISO utile pour les audits. 

Vérifiez que les tests passent localement avec la commande suivante :
```bash
pytest -q
```

Contrôlez l’état Git en exécutant :
```bash
git status
```
Git doit retourner « nothing to commit, working tree clean ». 
Inspectez enfin l’historique formaté ISO avec :
```bash
git log --pretty=format:"%h %ad | %s%d [%an]" --date=iso | head -n 3
```

Note: Si `pytest` échoue avec « ModuleNotFoundError: No module named 'payment_validator' », exécutez les tests depuis la racine du dépôt et vérifiez la présence de `src/payment_validator/__init__.py`. Ajoutez si manquant et relancez. Si `git commit` ouvre un éditeur inattendu et bloque, fermez l’éditeur après avoir sauvegardé ou redéfinissez l’éditeur avec `git config --global core.editor "nano"`. Si `Decimal` rejette des montants avec une erreur « InvalidOperation », c’est souvent dû à une virgule au lieu du point décimal ; normalisez l’entrée côté appelant ou remplacez la virgule par un point et documentez ce comportement dans le README.

## Resumer:
Vous avez configuré Git, initialisé un dépôt propre, écrit un validateur de paiement testable, documenté le projet et produit des commits conformes. 
Ces bases éliminent déjà les pertes de code et préparent l’équipe aux workflows de branches et de collaboration GitLab des labs suivants.

# *Application 2:* Branches, développement isolé et merge avec résolution de conflit

## Objectif

À la fin de ce lab, vous saurez créer et naviguer entre des branches, développer une fonctionnalité isolée, fusionner proprement en mode fast-forward, provoquer un conflit volontairement, 
interpréter les marqueurs de conflit et le résoudre manuellement tout en garantissant l’absence de régression par les tests.

## Contexte
Pierre doit ajouter la devise JPY au service sans casser la version stable. Il travaille donc sur une branche dédiée, 
fait évoluer le code et les tests, puis fusionne dans `main` seulement lorsque les tests sont au vert. Ensuite, l’équipe va simuler un conflit pour apprendre à le résoudre proprement.

## *step1:* Créer et utiliser une branche de fonctionnalité

Utiliser la commande suivant:
```bash
git checkout -b feat/add-jpy-support
```
Cette commande crée la branche `feat/add-jpy-support`

Modifiez le code pour accepter JPY. Ici, le choix est de documenter explicitement JPY dans le README et d’ajuster les tests de devise, tout en gardant la classe configurable. 
Ajoutez un test qui exige que `JPY` soit accepté lorsque la classe est initialisée avec cette devise. 
Remplacez le contenu de `tests/test_validator.py` par la version complète ci-dessous incluant le cas JPY supplémentaire :

```python
# tests/test_validator.py
from decimal import Decimal

from payment_validator.validator import PaymentValidator


def test_validate_amount_ok():
    pv = PaymentValidator({"EUR", "USD", "GBP", "JPY"})
    res = pv.validate_amount("12.50")
    assert res.ok is True
    assert "valide" in res.message.lower()


def test_validate_amount_too_many_decimals():
    pv = PaymentValidator({"EUR", "JPY"})
    res = pv.validate_amount("1.234")
    assert res.ok is False
    assert "deux décimales" in res.message.lower()


def test_validate_currency_supported_eur():
    pv = PaymentValidator({"EUR", "USD"})
    res = pv.validate_currency("eur")
    assert res.ok is True


def test_validate_currency_supported_jpy():
    pv = PaymentValidator({"EUR", "USD", "JPY"})
    res = pv.validate_currency("JPY")
    assert res.ok is True


def test_validate_currency_unsupported():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_currency("CAD")
    assert res.ok is False
    assert "non prise en charge" in res.message


def test_validate_card_number_luhn_ok():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_card_number("4539 1488 0343 6467")
    assert res.ok is True


def test_validate_card_number_luhn_fail():
    pv = PaymentValidator({"EUR"})
    res = pv.validate_card_number("4539 1488 0343 6460")
    assert res.ok is False
    assert "luhn" in res.message.lower()
```
Lancez les tests sur la branche de fonctionnalité pour garantir que l’ajout logique est cohérent avec l’API actuelle.
```bash
source .venv/bin/activate 
pytest -q
```

Enregistrez vos modifications avec un message « feat » clair et normé. 
Exécutez les commandes suivantes :

```bash
git add tests/test_validator.py
git commit -m "feat(currency): add JPY as supported currency with tests"
```

## *Step 2:* 



