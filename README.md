# Réduction d'incertitude sur les projections climatiques (CMIP6)

Projet réalisé dans le cadre du Master 1 – UE Statistique pour données environnementales  
Encadrants : Didier Swingedouw

## Sujet

Ce projet a pour objectif de réduire l’incertitude sur les projections futures de température moyenne globale fournies par les modèles climatiques du consortium CMIP6. L’approche consiste à exploiter des données d’observation pour construire des estimateurs plus précis que la moyenne multi-modèle classique.

## Données

- 21 modèles climatiques CMIP6 (simulations de 1850 à 2099)
- 1 série temporelle d’observations (1850–2021), avec incertitudes
- Anomalies de température globale annuelle (référence : période préindustrielle 1850–1900)

## Méthodes

**Cas univarié :**
- Moyenne multi-modèle
- Moyenne pondérée (pondération selon performance et indépendance)
- Régression linéaire entre température passée et future
- Filtre de Kalman one-step

**Validation et analyse :**
- Validation croisée Leave-One-Out
- Analyse de l'incertitude (écarts-types)
- Sensibilité aux paramètres (σ_D, σ_S)
- Analyse critique des hypothèses : linéarité, indépendance, gaussianité

**Extension multivariée :**
- Régression avec différentes fenêtres temporelles
- Régression sur années successives
- Réduction de dimension (ACP), sélection de variables

## Outils

- Python
- Jupyter Notebook
- Bibliothèques : numpy, pandas, scikit-learn, matplotlib

