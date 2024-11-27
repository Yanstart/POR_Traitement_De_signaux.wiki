# Documentation Principale du Système de Suivi Oculaire

## Introduction
Ce système permet de visualiser les données de suivi oculaire sur une vidéo. Il superpose un point indiquant où regarde l'utilisateur, avec des effets visuels pour une meilleure lisibilité. Le système synchronise les données de suivi avec la vidéo et applique des traitements pour un rendu fluide et précis.

## Prérequis Système
```python
import cv2          # OpenCV pour le traitement vidéo
import pandas as pd  # Pandas pour la manipulation des données
import numpy as np   # NumPy pour les calculs numériques
import os           # Gestion des fichiers
```

### Dépendances Externes

#### Packages Python
- [Python](https://www.python.org/) 3.x
- [OpenCV (cv2)](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) pour le traitement vidéo
- [Pandas](https://pandas.pydata.org/docs/) pour la manipulation des données
- [NumPy](https://numpy.org/doc/stable/) pour les calculs numériques

#### Outils Externes
- [FFmpeg](https://ffmpeg.org/documentation.html) pour le traitement audio/vidéo
  - [Guide d'installation FFmpeg](https://ffmpeg.org/download.html)

### Liens vers la Documentation des Classes
- [Documentation de la Classe Config](https://github.com/Yanstart/POR_Traitement_De_signaux/wiki/Docs-Classe-Config)
- [Documentation de la Classe VideoProcessor](https://github.com/Yanstart/POR_Traitement_De_signaux/wiki/Docs-Classe-VideoProcessor)
- [Documentation de la Classe EyeTrackingDataProcessor](https://github.com/Yanstart/POR_Traitement_De_signaux/wiki/Docs-Classe-EyeTrackingDataProcessor)
- [Documentation de la Classe PointVisualizer](https://github.com/Yanstart/POR_Traitement_De_signaux/wiki/Docs-Classe-PointVisualizer)

### Ressources Additionnelles
- [Guide OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)
  - [Traitement Vidéo avec OpenCV](https://docs.opencv.org/4.x/dd/d43/tutorial_py_video_display.html)
  - [Dessin avec OpenCV](https://docs.opencv.org/4.x/dc/da5/tutorial_py_drawing_functions.html)
- [Documentation Pandas](https://pandas.pydata.org/docs/)
  - [IO Tools (Text, CSV, HDF5, ...)](https://pandas.pydata.org/docs/user_guide/io.html)
- [Documentation NumPy](https://numpy.org/doc/stable/)
  - [Manipulation des Arrays](https://numpy.org/doc/stable/reference/arrays.html)
  - [Routines Mathématiques](https://numpy.org/doc/stable/reference/routines.math.html)
- [Documentation FFmpeg](https://ffmpeg.org/documentation.html)
  - [Guide des Codecs](https://trac.ffmpeg.org/wiki/Encode/H.264)
  - [Guide de Streaming](https://trac.ffmpeg.org/wiki/StreamingGuide)

## Fonction Principale

### `main()`

[Le reste de la documentation reste identique...]

## Voir Aussi
- [OpenCV Tutorials](https://docs.opencv.org/4.x/d9/df8/tutorial_root.html)
- [FFmpeg Wiki](https://trac.ffmpeg.org/wiki)
- [Python Multiprocessing](https://docs.python.org/3/library/multiprocessing.html) (pour futures améliorations)
- [Pandas Cookbook](https://pandas.pydata.org/pandas-docs/stable/user_guide/cookbook.html)
- [NumPy User Guide](https://numpy.org/doc/stable/user/index.html)