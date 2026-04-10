# 📻 Bienvenue sur Radio Academy !

Tu as toujours voulu apprendre le langage C, mais les tutoriels classiques avec des mathématiques abstraites t'ennuient ? Tu veux comprendre comment fonctionne vraiment Linux, comment on manipule du son, ou comment faire communiquer des ordinateurs sur un réseau ?

**Tu es exactement au bon endroit.**

Radio Academy est un projet pédagogique *par la pratique*. Plutôt que d'apprendre la théorie dans le vide, nous allons construire ensemble un projet concret de A à Z : **une véritable Webradio intelligente, gérée par une IA, avec un visualiseur graphique et un outil de prise de direct.**

---

## 🎯 Ce que tu vas apprendre ici

Ce projet a été découpé pour te faire découvrir pas à pas les concepts fondamentaux de l'informatique moderne :

* **Le langage C** : Tu vas comprendre la gestion de la mémoire, les pointeurs, et comment faire tourner plusieurs tâches en même temps (les *Threads*).
* **L'environnement Linux** : Fini l'interface Windows ! On va compiler avec `gcc`, écrire des `Makefile`, et naviguer dans le terminal (via WSL).
* **Le Multimédia** : Tu vas découvrir la puissance de *FFmpeg* pour transcoder de l'audio, et utiliser *Piper* pour générer des voix de synthèse bluffantes.
* **Le Réseau** : Tu apprendras comment un flux Icecast fonctionne, comment faire des requêtes web (API HTTP), et comment ouvrir des *Sockets TCP* pour transmettre du son en direct.

---

## 🧩 Les 3 piliers du projet

Le code source est divisé en trois grands modules indépendants que nous allons explorer :

### 🧠 1. Le Cœur de la Radio (Core)
C'est le cerveau de l'opération. Un programme C qui tourne en boucle sous Linux. Il lit tes fichiers audio, les envoie sur internet, interroge des API, et génère des annonces vocales pour donner l'heure et la météo comme un vrai animateur.

### 👁️ 2. Le Visualiseur Graphique
Parce que voir la musique, c'est quand même plus sympa ! Une application graphique développée en C avec la bibliothèque *Raylib*. Elle se connecte au flux audio et réagit dynamiquement aux fréquences et aux décibels de la musique.

### 🎙️ 3. Le Client de Direct (Live)
Un script pensé pour Windows qui te permet, d'un simple clic, d'interrompre la playlist automatique de la radio pour prendre l'antenne en direct avec ton propre microphone.

---

## 🚀 Prêt à te lancer ?

Il n'y a pas besoin d'être un expert pour commencer, il suffit d'être curieux. Ne t'inquiète pas si tu ne comprends pas tout du premier coup : le code a été pensé pour être lu, cassé et réparé !

👉 **Étape 1 :** Commence par préparer ton ordinateur en suivant le guide des **[Prérequis & Installation](Installation)**.