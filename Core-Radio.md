# 📻 3. Le Cœur de la Radio (Core)

Bienvenue dans la salle des machines ! Le dossier `1_core_radio` contient le cerveau de notre Webradio. C'est un programme écrit en C qui tourne en boucle infinie (H24) sur ton serveur Linux.

Mais un fichier C de 500 lignes, c'est illisible. C'est pour cela que nous avons découpé notre code en plusieurs "modules" (des petits fichiers `.c` et `.h`). Chaque module a une responsabilité unique, exactement comme les employés d'une vraie station de radio !

Voici comment notre équipe numérique est organisée :

---

## 👨‍💼 1. L'Orchestrateur : `main.c`
C'est le directeur de la station. Il ne fait pas le travail lui-même, mais il donne les ordres.
* **Son rôle :** Il se connecte au serveur Icecast au démarrage. Ensuite, il regarde dans le dossier `playlist/`, mélange les titres (grâce à un algorithme mathématique appelé *Fisher-Yates*), et lance une boucle infinie : *"Joue la chanson 1, puis la chanson 2, etc."*
* **L'horloge :** C'est lui qui regarde sa montre. S'il voit que 10 minutes se sont écoulées, il met la musique en pause et appelle l'animateur (`radio.c`) pour faire une annonce.

## 🎛️ 2. Les Platines de mixage : `audio.c`
C'est le technicien son. Ce module est de loin le plus complexe car il utilise **FFmpeg** (le couteau suisse de la vidéo et de l'audio).
* **Le problème :** Tes musiques sont en `.mp3` à des qualités différentes. Mais Icecast veut un format unique (`.ogg` Vorbis à 44100 Hz).
* **La solution de `audio.c` :** 1. Il **décode** le MP3 pour en faire du son pur (PCM).
  2. Il le **rééchantillonne** (Resampling) pour le mettre à la bonne vitesse.
  3. Il le **ré-encode** en OGG Vorbis.
  4. Il l'envoie sur les ondes grâce à la bibliothèque `libshout`.

## 🗣️ 3. La Voix de l'IA : `tts.c` (Text-To-Speech)
C'est la bouche de notre animateur. Il utilise le moteur **Piper** pour générer des voix incroyablement réalistes.
* **Comment ça marche ?** Tu lui donnes du texte (*"Il est 15 heures"*). Il lance une commande Linux silencieuse en arrière-plan (dans un **Thread** séparé pour ne pas bloquer la musique). Piper transforme ce texte en fichier `.wav` temporaire. Ensuite, les platines (`audio.c`) jouent ce fichier vocal !

## 🧠 4. Le Cerveau de l'animateur : `radio.c`
C'est lui qui écrit le script de l'émission.
* **Son rôle :** Quand le `main.c` lui dit *"C'est l'heure de parler"*, ce module regarde l'heure du système, tire une information amusante au hasard dans le fichier `infos.txt`, et assemble la phrase : *"Bonjour, il est 15h30. Saviez-vous que les chats dorment 16h par jour ? Retour à la musique."*
* Ensuite, il envoie ce texte à `tts.c` pour qu'il soit prononcé !

## ☎️ 5. Le Standard téléphonique : `live.c`
C'est le garde du corps à l'entrée du studio.
* **Son rôle :** Il ouvre une "Socket TCP" (une porte réseau sur le port 12345) et écoute en permanence.
* Si le Client Windows (que nous verrons plus tard) tape à la porte avec le bon mot de passe (`ANTENNE`), le garde du corps lève un drapeau rouge (notre fameux **Mutex**). 
* Le `main.c` voit ce drapeau rouge, coupe la playlist musicale, et laisse passer le flux de ton microphone en direct !

## 🌐 6. Le Chercheur du web : `api.c`
C'est le journaliste. Il utilise `libcurl` pour se connecter à Internet et récupérer des données en direct (comme la vraie météo ou les actualités via des API JSON). *Note : il est configuré de manière ultra-sécurisée pour éviter que notre radio ne plante si le site web répond mal.*

---

## 🛠️ Comment compiler et lancer la radio ?

Maintenant que tu as compris qui fait quoi, c'est l'heure de lancer l'usine !

1. Ouvre ton terminal Linux (WSL) et place-toi dans le dossier `1_core_radio`.
2. Assure-toi d'avoir mis quelques musiques (`.mp3` ou `.ogg`) dans le dossier `playlist/`.
3. Assure-toi que le dossier `piper/` est bien présent à côté du code.
4. Lance la compilation magique avec :
```bash
make
```
*(Si tout se passe bien, un fichier exécutable vert nommé `radio` va apparaître).*

5. Lance ta station :
```bash
./radio
```

**Bravo !** Retourne sur ton navigateur web à l'adresse `http://localhost:8000/stream.ogg` pour écouter ta propre émission de radio gérée par l'IA !

👉 Prochaine étape : on va donner des yeux à notre radio en explorant le **[4. Visualiseur Graphique](Visualiseur)** !
```