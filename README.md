 # Prophet : Prévision de Séries Temporelles

## 1. Introduction à Prophet

### Qu'est-ce que Prophet ?

**Prophet** est une bibliothèque open-source développée par **Facebook (Meta)** en 2017 pour la prévision de séries temporelles.

### Caractéristiques principales

- **Langage** : Python et R
- **Type** : Modèle additif généralisé (GAM - Generalized Additive Model)
- **Créateurs** : Sean J. Taylor et Benjamin Letham
- **Première version** : Février 2017

### À qui s'adresse Prophet ?

- **Analystes business** : Interface simple, pas besoin d'être expert en statistiques
- **Data scientists** : Paramètres ajustables pour affiner les prévisions
- **Entreprises** : Prévisions de ventes, trafic web, demande de produits

---

## 2. Pourquoi Prophet ?

### Solutions apportées par Prophet

- **Simple à utiliser** : Paramètres par défaut performants
- **Robuste** : Gère automatiquement les outliers et données manquantes
- **Flexible** : Saisonnalité multiple, jours fériés, événements
- **Interprétable** : Décomposition claire (tendance + saisonnalité)
- **Rapide** : Entraînement en secondes, pas en heures

---

## 3. Architecture

Prophet est conçu selon le principe du **"Analyst-in-the-Loop"** :

1. **Automatisation intelligente** : Détection automatique des patterns (les saisonnalités (annuelle, hebdomadaire, quotidienne); les changepoints (ruptures de tendance))
2. **Contrôle humain** : L'analyste peut ajuster selon son expertise métier
3. **Itération rapide** : Tester plusieurs configurations facilement

### Approche modulaire (le modèle est construit comme un assemblage de briques indépendantes, possibilité de les activer, désactiver ou ajuster séparément)

Prophet décompose le problème en **composantes indépendantes** :

```
Prévision = Tendance (Linéaire ou logistique) + Saisonnalité (Annuelle, Hebdomadaire, Quotidienne, Custom) + Effets événements (Jours fériés) + Erreur
```

Chaque composante est modélisée séparément, puis combinée.

---

## 4. Le Modèle Mathématique

### Formule Générale de Prophet

Prophet modélise une série temporelle y(t) comme :

```
y(t) = g(t) + s(t) + h(t) + εₜ
```

**Où :**
- **y(t)** : Valeur prévue au temps t
- **g(t)** : Fonction de tendance (trend)
- **s(t)** : Saisonnalité périodique (seasonality)
- **h(t)** : Effets des jours fériés (holidays)
- **εₜ** : Terme d'erreur (bruit)

---

### 4.1 Tendance g(t)

**Deux options :**

| Type | Utilisation |
|------|-------------|
| **Linéaire** | Croissance continue : La métrique augmente régulièrement dans le temps (ex : revenus mensuels, trafic web, nombre de commandes) |
| **Logistique** | Marchés saturables : La croissance ralentit et se stabilise à une valeur maximale (ex : nombre d'utilisateurs dans un marché limité, parts de marché) |

---

### 4.2 Saisonnalité

Prophet utilise les **séries de Fourier** pour capturer les cycles répétitifs.

**Types de saisonnalité :**
- **Annuelle** : Cycles sur 12 mois (ex: pics de Noël)
- **Hebdomadaire** : Cycles sur 7 jours (ex: pics du weekend)
- **Quotidienne** : Cycles sur 24h (pour données horaires)
- **Personnalisée** : Toute autre période (trimestrielle, etc.)

**Exemple concret :**
- Ventes d'un e-commerce : pic en décembre (+30%), creux en février (-15%)
- Restaurant : pic samedi-dimanche (+40%), creux lundi-mardi (-20%)
- Consommation électrique : pic hiver/été, creux printemps/automne

**Plus d'harmoniques = patterns plus complexes** (mais risque de surapprentissage)

---

### 4.3 Jours Fériés

Le modèle apprend que certaines dates (Noël, Black Friday, etc.) ont un **effet spécial** sur les ventes.

**Exemple concret :**
- **Black Friday** : +200% de ventes pendant 3 jours
- **Noël** (25 déc) : +150% la veille, -50% le jour même (magasins fermés)
- **Soldes** (début janvier) : +80% pendant 2 semaines
- **Rentrée scolaire** (septembre) : +60% pour fournitures scolaires

Prophet détecte automatiquement l'effet de chaque événement et peut même inclure des fenêtres (jours avant/après).

**Exemple Python:**
```python
holidays = pd.DataFrame({
    'holiday': 'noel',
    'ds': pd.to_datetime(['2015-12-25', '2016-12-25', '2017-12-25']),
    'lower_window': -2,  # 2 jours avant
    'upper_window': 1,   # 1 jour après
})
```

---

## 5. Modes de Saisonnalité

### Mode Additif (par défaut)

**Utilisation** : Saisonnalité constante dans le temps (+50 clients chaque samedi, quelle que soit la fréquentation)

### Mode Multiplicatif

**Utilisation** : Saisonnalité proportionnelle à la tendance (Les téléchargements doublent pendant les vacances — plus la base est grande, plus le pic est important)

---

## 6. Paramètres Clés à Connaître

| Paramètre | Valeur défaut | Description |
|-----------|---------------|-------------|
| `growth` | 'linear' | Type de tendance ('linear' ou 'logistic') |
| `changepoint_prior_scale` | 0.05 | Flexibilité de la tendance (↑ = plus flexible) |
| `seasonality_mode` | 'additive' | Mode de saisonnalité ('additive' ou 'multiplicative') |
| `seasonality_prior_scale` | 10.0 | Force de la saisonnalité (↑ = plus forte) |
| `yearly_seasonality` | 'auto' | Activer/désactiver saisonnalité annuelle |
| `weekly_seasonality` | 'auto' | Activer/désactiver saisonnalité hebdomadaire |

---

## 7. Avantages et Limites

### Avantages

1. **Facilité d'utilisation**
   - Interface simple : `.fit()`, `.predict()`
   - Paramètres par défaut performants
   - Pas besoin d'expertise statistique avancée

2. **Flexibilité**
   - Jours fériés personnalisés
   - Saisonnalités multiples

3. **Interprétabilité**
   - Décomposition claire : tendance + saisonnalité
   - Visualisations intégrées
   - Facile à expliquer aux non-techniciens

4. **Performance**
   - Rapide
   - Scalable (fonctionne avec beaucoup de séries)

---

### Limites

1. **Données requises**
   - Besoin d'au moins **2 cycles complets** (2 ans pour saisonnalité annuelle)
   - Meilleur avec beaucoup d'historique (3-5 ans idéal)
   - Fréquence régulière (quotidien, hebdomadaire, mensuel)

2. **Horizon de prévision**
   - Efficace pour **court/moyen terme** (quelques mois)
   - Moins fiable au-delà de 1-2 ans

3. **Pas adapté pour :**
   - Séries très courtes (<100 observations)
   - Données très irrégulières ou chaotiques
   - Séries sans tendance ni saisonnalité claire
   - Prévisions minute par minute (trop granulaire)

4. **Complexité cachée**
   - Peut surapprent si mal configuré

---

## 8. Cas d'Usage

### Exemples concrets

| Secteur | Application | Fréquence | Saisonnalité |
|---------|------------|-----------|--------------|
| **E-commerce** | Prévision de ventes | Quotidienne | Annuelle (Noël, Black Friday) |
| **Finance** | Revenus mensuels | Mensuelle | Trimestrielle (fin de trimestre) |
| **Transport** | Trafic aérien | Hebdomadaire | Annuelle (vacances d'été) |
| **RH** | Recrutements | Mensuelle | Annuelle (rentrée) |
| **Marketing** | Visites site web | Quotidienne | Hebdomadaire (weekend) |
| **Supply Chain** | Demande produits | Hebdomadaire | Annuelle + Promotions |

---

### Exemple Détaillé : E-commerce

⚠️ **Important** : 
- Les noms `ds` et `y` sont **obligatoires**
- `ds` doit être sans timezone
- Pas de valeurs manquantes dans `ds`

**Contexte :**
- Boutique en ligne vendant des vêtements
- 3 ans d'historique de ventes quotidiennes
- Promotions régulières (Black Friday, soldes)

**Configuration Prophet :**

```python
from prophet import Prophet
import pandas as pd

# Création du DataFrame
df = pd.DataFrame({
    'ds': dates,      # Dates quotidiennes
    'y': ventes       # Ventes en €
})

# Définition des jours fériés
holidays = pd.DataFrame({
    'holiday': 'black_friday',
    'ds': pd.to_datetime(['2019-11-29', '2020-11-27', '2021-11-26']),
    'lower_window': -2,
    'upper_window': 1,
})

# Configuration du modèle
model = Prophet(
    growth='linear',                      # Croissance linéaire
    seasonality_mode='multiplicative',    # Saisonnalité proportionnelle
    yearly_seasonality=15,                # Forte saisonnalité annuelle
    weekly_seasonality=True,              # Pics weekend
    daily_seasonality=False,              # Pas de pattern horaire
    holidays=holidays,                    # Événements spéciaux
    changepoint_prior_scale=0.05          # Tendance modérée
)

# Entraînement
model.fit(df)

# Prévision 3 mois
future = model.make_future_dataframe(periods=90)
forecast = model.predict(future)

# Visualisation
model.plot(forecast)
model.plot_components(forecast)
```
---

## Ressources Complémentaires

### Documentation Officielle
- **Site web** : https://facebook.github.io/prophet/
- **GitHub** : https://github.com/facebook/prophet
- **Paper original** : Taylor, S. J., & Letham, B. (2017). "Forecasting at scale"

### Tutoriels
- **Quick Start** : https://facebook.github.io/prophet/docs/quick_start.html

### Installation

```bash
# Via pip
pip install prophet
```
---
