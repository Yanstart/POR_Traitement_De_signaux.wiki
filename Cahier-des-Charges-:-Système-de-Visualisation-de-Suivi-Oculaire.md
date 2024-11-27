

## 1. Objectif du Projet

### 1.1 But Principal
Développer un système de visualisation du point de regard (POR) sur une vidéo, permettant de représenter visuellement où l'utilisateur regarde à chaque instant. Le système doit créer une nouvelle vidéo avec un indicateur visuel superposé représentant le point de regard.

### 1.2 Fonctionnalités Clés
- Superposition d'un point de regard visuellement attractif sur la vidéo
- Lissage des mouvements pour éliminer les saccades naturelles
- Conservation de l'audio original
- Adaptation à différentes résolutions vidéo

## 2. Spécifications Techniques

### 2.1 Architecture du Système
Le système sera composé de quatre composants principaux :
1. **Gestionnaire de Configuration**
   - Gestion des paramètres système
   - Validation des fichiers d'entrée
   - Configuration des paramètres visuels et de traitement

2. **Processeur Vidéo**
   - Lecture de la vidéo source
   - Traitement frame par frame
   - Génération de la vidéo finale avec audio

3. **Processeur de Données Oculaires**
   - Lecture des données de suivi
   - Synchronisation avec les frames vidéo
   - Calcul des positions en temps réel

4. **Visualiseur de Points**
   - Rendu visuel du point de regard
   - Effets visuels (halo, transparence)
   - Adaptation à la résolution

### 2.2 Paramètres Configurables
- Résolution source et cible
- Paramètres de lissage du mouvement
- Apparence visuelle du point de regard
- Chemins des fichiers source et destination

## 3. Contraintes Techniques

### 3.1 Format des Données
- **Vidéo**
  - Format : AVI ou MP4
  - Codec : Compatible H.264
  - Audio : Préservé dans le résultat final

- **Données de Suivi**
  - Format : CSV (délimité par tabulations)
  - Encodage : UTF-8
  - Colonnes requises pour les deux yeux (gauche et droit)

### 3.2 Dépendances Logicielles
- Python 3.x
- Bibliothèques :
  - OpenCV pour le traitement vidéo
  - Pandas pour la gestion des données
  - NumPy pour les calculs
  - FFmpeg pour le traitement audio

## 4. Spécifications de Performance

### 4.1 Traitement du Signal
- Lissage adaptatif des mouvements
- Facteur de lissage configurable
- Gestion de la vélocité pour un rendu naturel
- Taille d'historique paramétrable

### 4.2 Rendu Visuel
- Point de regard avec effet de halo
- Transparence configurable
- Adaptation automatique à la résolution
- Décalages configurables pour l'affichage

## 5. Critères de Validation

### 5.1 Tests Fonctionnels
1. **Validation des Entrées**
   - Vérification des fichiers source
   - Validation du format des données
   - Contrôle des paramètres

2. **Qualité du Rendu**
   - Fluidité du mouvement
   - Visibilité du point de regard
   - Synchronisation audio/vidéo

3. **Performance**
   - Traitement frame par frame efficace
   - Gestion mémoire optimisée
   - Conservation de la qualité vidéo

### 5.2 Gestion des Erreurs
- Validation des fichiers d'entrée
- Gestion des données manquantes
- Messages d'erreur explicites

## 6. Livrables Attendus

### 6.1 Composants du Système
- Code source documenté
- Configuration par défaut
- Documentation technique complète

### 6.2 Documentation
- Guide d'installation
- Documentation des classes
- Instructions d'utilisation
- Description des paramètres

## 7. Contraintes de Développement

### 7.1 Standards de Code
- Code Python orienté objet
- Documentation complète des classes
- Gestion des exceptions
- Nommage explicite des variables

### 7.2 Environnement
- Système d'exploitation : Cross-platform
- Python 3.x avec environnement virtuel
- FFmpeg installé sur le système

## 8. Évolutions Futures Possibles
- Interface graphique utilisateur
- Support de formats vidéo additionnels
- Génération de heatmaps
- Analyse statistique des données de regard