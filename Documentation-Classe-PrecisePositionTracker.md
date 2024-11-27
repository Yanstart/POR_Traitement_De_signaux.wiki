

## Description
La classe `PrecisePositionTracker` assure le suivi précis des positions du regard avec un système de lissage et de calcul de vélocité. Elle permet d'obtenir un mouvement fluide et naturel en filtrant les petites variations et les tremblements.

## Prérequis
- Une instance de la classe `Config` pour accéder aux paramètres de configuration

## Constructeur

```python
def __init__(self, config):
```

### Description
Initialise un nouveau tracker de position avec historique.

### Paramètres
- `config` : Instance de la classe `Config`

### Attributs initialisés
```python
self.config = config                # Configuration du système
self.position_history = []          # Historique des positions
self.velocity = (0, 0)             # Vélocité initiale (x, y)
```

## Méthodes

### `update(self, new_position)`

#### Description
Met à jour la position actuelle en appliquant un lissage basé sur l'historique des positions.

#### Paramètres
- `new_position` : Tuple `(x, y)` représentant la nouvelle position

#### Préconditions
- `new_position` doit être un tuple de deux entiers ou flottants

#### Postconditions
- Historique des positions mis à jour
- Vélocité mise à jour
- Position lissée calculée et retournée

#### Processus
1. **Initialisation de l'historique** (si vide)
   ```python
   if not self.position_history:
       self.position_history = [new_position] * self.config.position_history_size
       return new_position
   ```

2. **Calcul de la vélocité actuelle**
   ```python
   current_velocity = (
       new_position[0] - self.position_history[-1][0],  # Vélocité en x
       new_position[1] - self.position_history[-1][1]   # Vélocité en y
   )
   ```

3. **Mise à jour de la vélocité lissée**
   - Utilise une moyenne pondérée entre l'ancienne et la nouvelle vélocité
   - Le poids est déterminé par `velocity_weight` de la configuration

4. **Application du lissage de position**
   - Combine la position précédente et la nouvelle position
   - Utilise le `smoothing_factor` de la configuration

5. **Mise à jour de l'historique**
   - Ajoute la nouvelle position lissée
   - Conserve uniquement les N dernières positions (N = `position_history_size`)

#### Retour
- Tuple `(x, y)` représentant la position lissée

### `get_movement_direction(self)`

#### Description
Détermine la direction générale du mouvement sur l'axe horizontal.

#### Préconditions
- L'historique des positions doit être initialisé

#### Retour
- `-1` : Mouvement vers la gauche
- `0` : Pas de mouvement significatif
- `1` : Mouvement vers la droite

#### Processus
1. Vérification de l'historique minimal
   ```python
   if len(self.position_history) < 2:
       return 0
   ```

2. Détection du mouvement
   - Utilise un seuil minimal (0.1) pour filtrer les micro-mouvements
   - Compare la vélocité horizontale pour déterminer la direction

## Notes d'utilisation

### Paramètres importants
1. **Lissage (`smoothing_factor`)**
   - Influence la fluidité du mouvement
   - Valeurs plus élevées = mouvement plus lisse mais plus de latence

2. **Poids de la vélocité (`velocity_weight`)**
   - Influence la réactivité aux changements de direction
   - Valeurs plus élevées = réponse plus rapide mais moins stable

3. **Taille de l'historique (`position_history_size`)**
   - Influence la quantité de positions utilisées pour le lissage
   - Plus grande = plus lisse mais plus de latence

### Conseils pratiques
- Ajuster les paramètres selon le type de mouvement à suivre
- Un historique court (2-3 positions) est recommandé pour le suivi oculaire
- Le seuil de mouvement (0.1) peut être ajusté selon la sensibilité désirée