
Pour fabriquer un fichier **`requirements.txt`** correspondant à ton environnement virtuel Python (`venv`), voici les méthodes les plus courantes — selon ce que tu veux faire 👇

---

### 🧰 **Cas 1 : tu veux lister les packages déjà installés dans ton `venv`**

Si ton environnement virtuel est déjà activé et contient toutes les dépendances nécessaires :

```bash
pip freeze > requirements.txt
```

Cela crée un fichier `requirements.txt` dans ton dossier courant contenant toutes les versions exactes des packages installés, par exemple :

```
numpy==1.26.4
matplotlib==3.9.2
torch==2.3.1
scipy==1.14.0
```

✅ **Avantage** : reproductible à l’identique ailleurs avec

```bash
pip install -r requirements.txt
```

---

### ⚙️ **Cas 2 : tu veux créer manuellement ton `requirements.txt`**

Si tu veux garder le contrôle (par exemple, ne pas inclure tous les packages de dev), tu peux écrire à la main un fichier comme :

```
numpy>=1.26
matplotlib
torch==2.3.1
```

Puis tu peux l’installer avec :

```bash
pip install -r requirements.txt
```

---

### 🧽 **Cas 3 : tu veux filtrer ou nettoyer un `requirements.txt`**

Parfois, `pip freeze` sort **trop** de dépendances (y compris internes à d’autres paquets).
Pour filtrer, tu peux utiliser [[pipreqs](https://pypi.org/project/pipreqs/)](https://pypi.org/project/pipreqs/), qui génère le fichier en se basant sur ton code source :

```bash
pip install pipreqs
pipreqs /chemin/vers/ton/projet
```

Il va créer un `requirements.txt` ne contenant **que** les packages réellement utilisés dans ton code.

---

### 🔍 Exemple complet

```bash
python3 -m venv venv
source venv/bin/activate        # (sur Linux/macOS)
# ou venv\Scripts\activate.bat  # (sur Windows)

pip install numpy matplotlib torch
pip freeze > requirements.txt
```

→ `requirements.txt` contiendra :

```
matplotlib==3.9.2
numpy==1.26.4
torch==2.3.1
```

---

