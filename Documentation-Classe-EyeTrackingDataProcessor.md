

## Description
La classe `EyeTrackingDataProcessor` gère le chargement et le traitement des données de suivi oculaire. Elle assure la synchronisation entre les données de regard et les frames vidéo, tout en appliquant les transformations nécessaires pour une visualisation précise.

## Prérequis
```python
import pandas as pd              # Pour la manipulation des données
from PrecisePositionTracker import PrecisePositionTracker  # Pour le suivi précis
```

## Constructeur
```python
def __init__(self, config):
```

### Description
Initialise un processeur de données de suivi oculaire.

### Paramètres
- `config` : Instance de la classe `Config`

### Attributs initialisés
```python
self.config = config                    # Configuration du système
self.data = None                        # Données brutes
self.frame_count = 0                    # Nombre total de frames
self.current_row = 0                    # Index de la ligne courante
self.increment = 0                      # Pas d'incrémentation
self.position_tracker = PrecisePositionTracker(config)  # Tracker de position
```

## Méthodes Principales

### `load_data(self)`

#### Description
Charge les données de suivi oculaire depuis le fichier CSV spécifié dans la configuration.

#### Préconditions
- Le fichier spécifié dans `config.data_path` doit exister
- Le fichier doit contenir les colonnes requises pour les coordonnées oculaires

#### Postconditions
- `self.data` contient les données brutes
- `self.eye_data` contient les colonnes sélectionnées pour le traitement

#### Format des données requises
Colonnes nécessaires :
```
L POR X [px], L POR Y [px]  # Position œil gauche
R POR X [px], R POR Y [px]  # Position œil droit 
L EPOS X/Y/Z               # Position 3D œil gauche
R EPOS X/Y/Z               # Position 3D œil droit
```

### `initialize_processing(self, frame_count)`

#### Description
Initialise les paramètres de traitement en fonction du nombre de frames vidéo.

#### Paramètres
- `frame_count` : Nombre total de frames dans la vidéo

#### Préconditions
- Les données doivent être chargées (`load_data` appelé)
- `frame_count` doit être positif

#### Postconditions
- `self.frame_count` est défini
- `self.increment` est calculé pour synchroniser données et vidéo

### `get_coordinates(self, target_resolution)`

#### Description
Calcule les coordonnées du regard pour la frame courante.

#### Paramètres
- `target_resolution` : Tuple `(width, height)` de la résolution cible

#### Préconditions
- Le traitement doit être initialisé
- `target_resolution` doit être un tuple de deux entiers positifs

#### Postconditions
- Retourne les coordonnées traitées ou None si fin des données

#### Étapes de traitement
1. Vérification de la disponibilité des données
2. Calcul des coordonnées de base
3. Application du tracking précis
4. Application des offsets
5. Incrémentation de l'index courant

#### Retour
- `None` si fin des données
- Tuple `(x, y)` des coordonnées finales

## Méthodes Privées

### `_scale_coordinates(self, point_data, target_resolution)`

#### Description
Calcule la moyenne des positions des deux yeux et adapte à la résolution cible.

#### Paramètres
- `point_data` : Données de position des deux yeux
- `target_resolution` : Résolution cible

#### Processus
1. Calcul de la moyenne entre œil gauche et droit
2. Mise à l'échelle selon les résolutions source et cible

#### Retour
- Tuple `(x, y)` des coordonnées mises à l'échelle

### `_apply_offsets(self, position)`

#### Description
Applique les décalages configurés aux coordonnées.

#### Paramètres
- `position` : Tuple `(x, y)` des coordonnées à ajuster

#### Processus
1. Détermination de la direction du mouvement
2. Application du décalage horizontal selon la direction
3. Application du décalage vertical fixe

#### Retour
- Tuple `(x, y)` des coordonnées ajustées

## Notes d'utilisation

### Processus typique d'utilisation
```python
processor = EyeTrackingDataProcessor(config)
processor.load_data()
processor.initialize_processing(video_frame_count)

while processing_frames:
    coordinates = processor.get_coordinates(target_resolution)
    if coordinates is None:
        break
    # Utiliser les coordinates...
```

### Points importants
- S'assurer de la correspondance entre la fréquence des données et celle de la vidéo
- Vérifier la cohérence des résolutions source et cible
- Les offsets peuvent être ajustés dans la configuration selon les besoins
- Le tracking précis peut être paramétré via la configuration pour plus ou moins de lissage

### Gestion des erreurs
- Vérifie l'existence des fichiers de données
- Gère la fin des données de manière gracieuse
- Assure la conversion des types de données