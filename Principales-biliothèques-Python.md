From [All Python Library / Module Explained, Aysha R, février 2026](https://medium.com/@tricky16122000/all-python-library-module-explained-3c511abd0075)

# Pygame
Pygame est le logiciel utilisé par ceux qui veulent **créer des jeux** en Python sans perdre la tête.

Lorsque vous importez pygame, la première chose à faire est généralement de définir un écran : largeur, hauteur. C'est votre monde.

Ensuite, on dessine des choses. Des rectangles, des cercles, des sprites, des images. Tout est question de coordonnées.

Vient ensuite la gestion des événements : entrées clavier, entrées souris, mouvements.

Vous indiquez le programme

Si la touche est enfoncée → déplacer l'objet.
C'est tout.

Pygame gère également
* animations
* détection de collision
* son
* images
La plupart des jeux Pygame sont en 2D. C'est un fait.

La 3D est techniquement possible avec OpenGL, mais à ce stade, on empile les outils les uns sur les autres et Python cesse d'être un choix pratique.

Pygame est simple, mais pas facile. Il faut tout de même comprendre les boucles de jeu.

# TensorFlow
TensorFlow est une **bibliothèque d'apprentissage automatique**.

Ce nom provient des tenseurs, qui sont essentiellement des tableaux multidimensionnels utilisés en algèbre linéaire.

TensorFlow vous permet de créer des modèles d'IA.

Des choses comme
* reconnaissance d'images
* reconnaissance vocale
* apprentissage profond
* classification
Vous prenez des données d'entraînement. Vous les importez. Vous entraînez un réseau neuronal.

TensorFlow inclut des API comme **Keras**, qui simplifient la construction de réseaux neuronaux.

Sans Keras, TensorFlow est pénible.

Avec Keras, cela devient utilisable.

TensorFlow est puissant, mais sa courbe d'apprentissage est plus abrupte qu'on ne le croit.

# PyTorch
PyTorch est également utilisé pour **construire des réseaux neuronaux**.

Il remplit la même fonction que TensorFlow, mais l'expérience est différente.

PyTorch semble plus naturel.

Vous définissez les couches. Vous les connectez. Vous lancez l'entraînement.

Il est plus souple. Moins rigide.

TensorFlow possède une structure d'écosystème intégrée plus développée. PyTorch donne davantage l'impression d'écrire du Python classique.

PyTorch s'appuie également davantage sur des bibliothèques externes pour la visualisation.

Aucune n'est objectivement meilleure que l'autre. Le débat est constant à ce sujet. Le plus souvent, le choix dépend du projet, et non d'une idéologie.

# Tkinter
Tkinter sert à créer des **interfaces utilisateur graphiques**.

Boutons. Zones de texte. Menus.

Il est fourni avec des widgets que vous pouvez placer sur un écran.

Vous contrôlez la mise en page à l'aide de grilles et de lignes.

Tkinter peut également se connecter à des bases de données, effectuer des appels d'API et afficher des graphiques à l'aide de matplotlib.

Ce n'est pas très moderne. Mais ça fonctionne.

Dans de nombreux outils internes, cela compte plus que l'esthétique.

# OpenCV
OpenCV signifie Open Computer Vision.

Il est utilisé pour l'**analyse d'images et de vidéos**.

Pas seulement la reconnaissance d'images.

Il peut le faire
* détection d'objets en temps réel
* reconnaissance faciale
* suivi de mouvement
* suivi manuel
* réalité augmentée
C'est l'un des outils fondamentaux des systèmes de vision par ordinateur.

Les robots utilisent ceci.

Les systèmes de sécurité utilisent ceci.

Même les filtres de webcam les plus simples utilisent ce procédé.

# NumPy
NumPy signifie Numerical Python.

Sa fonction principale est la **gestion des tableaux**.

Les listes Python existent, mais elles sont inefficaces pour les opérations numériques.

Les tableaux NumPy sont stockés en mémoire plus efficacement.

Ils soutiennent
* tableaux multidimensionnels
* matrices
* tenseurs
Une matrice est un tableau 2D.

Un tenseur possède plus de 2 dimensions.

NumPy est plus rapide grâce à sa façon de stocker et de traiter les données.

Presque toutes les bibliothèques scientifiques ou de données en Python dépendent de NumPy.

# Pandas
Pandas est utilisé pour **travailler avec des données structurées**.

Il introduit le **DataFrame**.

Un DataFrame est fondamentalement un tableau.

Lignes et colonnes.

Tu peux
* charger les fichiers CSV
* données propres
* données filtrées
* données d'exportation
* Pandas est construit sur la base de NumPy.

NumPy gère les nombres bruts.

Pandas gère les informations structurées.

# Kivy
Kivy est utilisé pour **créer des applications mobiles et des interfaces tactiles**.

Elle met l'accent sur les interfaces utilisateur naturelles.

Gestes tactiles. Voix. Interaction au-delà du clavier et de la souris.

Il utilise des widgets comme
* étiquettes
* boutons
* images
Les applications Kivy peuvent fonctionner sur différentes plateformes.

Moins courantes que les applications web, elles n'en sont pas moins utiles pour certaines interfaces.

# Beautiful Soup
Beautiful Soup est utilisé pour le **web scraping**.

Il extrait les éléments HTML des pages web.

Vous pouvez tirer
* links
* éléments div
* texte
Il analyse le HTML.

Il n'interagit pas avec le site web. Il se contente de le lire.

# Mechanical Soup
Mechanical Soup sert également à **extraire des données du Web**.

Il est davantage axé sur l'interaction avec les sites web.

Particulièrement utile pour traiter des formulaires et des interactions structurées.

Moins couramment utilisé que Beautiful Soup ou Selenium.

# Selenium
Le sélénium est différent.

Il automatise les navigateurs. Il peut cliquer sur les boutons.

Remplir les formulaires.

Charger les pages dynamiques.

Beautiful Soup ne peut pas faire ça.

Selenium simule un utilisateur réel.

C'est plus lent, mais plus puissant.

# Scrapy
Scrapy est un framework de scraping complet.

Pas seulement une bibliothèque.

Ça peut
* explorer les sites web
* extraire des données
* données de traitement
Il est utilisé pour le raclage à grande échelle.

Pas des scripts rapides. De vrais systèmes.

# SQLite
SQLite est une **base de données sans serveur**.

Il stocke les données dans un fichier.

Vous pouvez créer des tables.

Insérer des données. Interroger des données.

Aucun serveur requis.

Idéal pour les petits et moyens projets.

# Pillow
Pillow est utilisé pour le **traitement d'images**.

Tu peux
* modifier les images
* appliquer les filtres
* redimensionner les images
Elle est basée sur la bibliothèque PIL originale.

Utilisé dans les applications web, le prétraitement de l'IA et l'automatisation.

# Matplotlib
Matplotlib est utilisé pour la **visualisation des données**.

Graphiques. Diagrammes. Diagrammes.

Il est souvent utilisé avec NumPy et Pandas.

Ce n'est pas toujours joli.

Mais il est fiable.

# SymPy
SymPy est un logiciel de **calcul symbolique**.

Non numérique. Symbolique.

Ça peut
* résoudre des équations
* différencier
* intégrer
Il fonctionne comme une machine mathématique.

# SciPy
SciPy s'appuie sur NumPy.

Cela ajoute
* statistiques
* calcul
* algèbre linéaire
NumPy constitue la base. SciPy représente l'extension.

# Scikit-learn
Scikit-learn est utilisé pour l'**apprentissage automatique**.

Elle se concentre sur l'apprentissage automatique traditionnel.

Pas d'apprentissage profond.

Classification. Régression. Clustering.

Plus simple que TensorFlow et PyTorch.

# PyBrain
PyBrain a été utilisé pour les **réseaux neuronaux**.

Il n'est plus activement maintenu.

Il existe désormais de meilleures alternatives.

TensorFlow et PyTorch l'ont remplacé.

# Theano
Le logiciel Theano a été utilisé pour les **calculs numériques**.

Il prenait en charge l'accélération GPU.

Il n'est plus activement entretenu.

Elle a influencé les bibliothèques modernes.

# NLTK
NLTK signifie Natural Language Toolkit (Boîte à outils de traitement du langage naturel).

Utilisé pour le **traitement automatique du langage naturel**.

Ça peut
* tokeniser le texte
* langage de processus
* analyser le texte
Utilisé dans les moteurs de recherche, les chatbots et l'analyse de texte.

# Pickle

Pickle est utilisé pour la **sérialisation*.

Il convertit les objets Python en flux d'octets.

Vous pouvez les stocker.

Envoyez-les.

Reconstruisez-les plus tard.

Utile pour sauvegarder des modèles ou l'état d'un programme.

# Pyglet
Pyglet est utilisé pour
* graphique
* son
* gestion des entrées
Il prend en charge OpenGL.

Utilisé dans le développement de jeux.

# Visual Python
Visual Python permet la **création de graphismes et de simulations 3D**.

Utile pour
* simulations physiques
* visualisation
Code minimal requis.

# Turtle
Turtle est utilisée pour le **dessin**.

Souvent utilisé pour l'apprentissage.

Cela peut créer
* motifs
* formes
* fractales
Simple mais efficace.

# RPy
RPy permet à Python d'utiliser le #langage de programmation R#.

R est axé sur les statistiques.

Python gère la logique. R gère l'analyse.

# spaCy
spaCy est utilisé pour le **traitement automatique du langage naturel** (TALN) avancé.

Ça peut
* analyser le texte
* extraire des informations
* identifier les parties du discours
Plus moderne que NLTK.

# Bokeh
Bokeh est utilisé pour la visualisation interactive des données.

Graphiques camemberts.

Graphiques.

Tableaux de bord interactifs.

Souvent utilisé pour les données financières.

# Plotly
Plotly est également utilisé pour la visualisation.

Graphiques interactifs.

Visualisations Web.

Un design plus moderne que matplotlib.

# SQLAlchemy
SQLAlchemy vous permet de travailler avec des bases de données en utilisant Python.

Au lieu d'écrire directement du SQL.

Vous pouvez utiliser des objets Python.

Il prend en charge plusieurs bases de données.

# FastAPI
FastAPI est utilisé pour la création d'API.

Les API permettent aux programmes de communiquer.

FastAPI est rapide.

Et efficace.

Utilisé dans les systèmes backend.

# Django
Django est un framework web complet.

Il comprend
* système de base de données
* panneau d'administration
* logique backend
Utilisé pour la création d'applications web complètes.

# Flask
Flask est un framework web plus léger.

Plus flexible.

Moins de fonctionnalités intégrées.

Plus adapté aux petits projets.

# PyWin32
PyWin32 permet à Python d'interagir avec Windows.

Opérations système.

Automation.

Accès au registre.

# Py2exe
Py2exe convertit les scripts Python en exécutables Windows.

Les utilisateurs peuvent exécuter des programmes sans installer Python.

Utile pour la distribution.

# PyQt
PyQt est utilisé pour la création d'applications de bureau.

Il utilise le framework Qt.

Vous pouvez créer des interfaces complexes.

Multiplateforme.

Applications de niveau professionnel.