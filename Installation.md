# 🛠️ 1. Prérequis & Installation

Bienvenue dans l'atelier ! Avant de pouvoir écrire la moindre ligne de code, nous devons transformer ton ordinateur en une véritable machine de développement. 

Dans l'industrie professionnelle, la grande majorité des serveurs tournent sous Linux. Même si tu es sous Windows, nous allons utiliser une technologie magique appelée **WSL** (Windows Subsystem for Linux) pour avoir un vrai système Ubuntu qui tourne à l'intérieur de ton Windows !

Ne t'inquiète pas si cette page te semble longue : prends ton temps, copie-colle les commandes ligne par ligne, et tout va bien se passer.

---

## 💻 Étape 1 : Vérification du matériel (Prérequis)

Avant de commencer, assure-toi d'avoir :
* **Un PC sous Windows 10 ou 11** (à jour).
* **De l'espace disque :** Au moins **10 Go** d'espace libre (Linux, les outils de compilation et les modèles de voix IA prennent un peu de place).
* **De la mémoire (RAM) :** 8 Go sont recommandés pour faire tourner la radio, le visualiseur et la compilation en même temps sans ralentissement.
* **Une connexion Internet stable** (nous allons télécharger beaucoup de paquets).

---

## 🐧 Étape 2 : Activer la magie de Linux (WSL)

Nous allons installer **Ubuntu 22.04**, qui est la référence absolue pour le développement.

1. Clique sur le menu Démarrer de Windows, tape `PowerShell`.
2. Fais un **clic droit** sur "Windows PowerShell" et choisis **Exécuter en tant qu'administrateur**.
3. Copie-colle cette commande et appuie sur Entrée :

```powershell
wsl --install -d Ubuntu-22.04
```

4. **Redémarre ton ordinateur** si Windows te le demande.
5. Après le redémarrage, une fenêtre noire (le terminal Linux) va s'ouvrir. Il va te demander de créer un nom d'utilisateur (en minuscules, sans espaces) et un mot de passe. 
   ⚠️ *Attention : quand tu tapes ton mot de passe sous Linux, rien ne s'affiche à l'écran, c'est normal ! C'est une sécurité. Tape-le et fais Entrée.*

Bravo, tu es maintenant sous Linux ! 🎉

---

## 🏗️ Étape 3 : Les outils de base du développeur

Maintenant que tu es dans ton terminal Ubuntu, nous allons mettre à jour le système et installer les outils de base pour coder en C. Copie-colle ces commandes dans ton terminal Ubuntu :

**1. Mettre à jour la liste des logiciels :**
```bash
sudo apt update && sudo apt upgrade -y
```

**2. Installer le compilateur (gcc) et les outils de construction (make, git) :**
```bash
sudo apt install build-essential git wget tar -y
```

---

## 📻 Étape 4 : L'antenne de diffusion (Icecast2)

Avant même de coder notre radio, il nous faut une "antenne" pour la diffuser. C'est le rôle d'**Icecast2**. 
* **Comment ça marche ?** Notre programme en C (le DJ) va envoyer de la musique à Icecast. Icecast (le serveur) va créer une page web et envoyer cette musique à tous les auditeurs qui s'y connectent.

Lançons l'installation :
```bash
sudo apt install icecast2
```

Pendant l'installation, un écran bleu va apparaître dans ton terminal. **C'est très important, ne passe pas cette étape trop vite !**
1. **Configurer Icecast2 ?** Choisis `Oui` (Yes).
2. **Nom d'hôte (Hostname) :** Laisse `localhost` et fais Entrée.
3. **Mot de passe Source :** C'est le mot de passe que notre code C va utiliser pour envoyer la musique. Efface ce qui est écrit et tape exactement : `pezdia!!57`
4. **Mot de passe Relais :** Tape `pezdia!!57`
5. **Mot de passe Administrateur :** Tape `pezdia!!57`

*(Note : Nous utilisons le même mot de passe partout pour simplifier l'apprentissage, mais dans la vraie vie, il faudrait des mots de passe différents et complexes !)*

🌍 **Faisons un test !** Ouvre ton navigateur web (Chrome, Edge...) sous Windows et tape cette adresse : `http://localhost:8000`. Si tu vois la page d'accueil noire et rouge de Icecast, félicitations, ton serveur radio est en ligne !

---

## 🎧 Étape 5 : Les bibliothèques multimédias

Notre programme C va devoir lire des MP3, convertir de l'audio et se connecter à Internet. Nous allons lui installer tout ce dont il a besoin (FFmpeg, libshout pour parler à Icecast, cURL, etc.).

Copie-colle cette commande (elle installe tout d'un coup) :
```bash
sudo apt install libshout3-dev libavformat-dev libavcodec-dev libswresample-dev libavutil-dev libespeak-ng-dev libcurl4-openssl-dev libcjson-dev -y
```

**Pour le Visualiseur Graphique (Raylib) :**
```bash
sudo apt install libraylib-dev -y
```

---

## 🗣️ Étape 6 : L'Intelligence Artificielle (Piper TTS)

Notre radio utilise *Piper* pour générer des voix ultra-réalistes. Ce n'est pas un paquet standard, nous devons le télécharger manuellement. 

Place-toi dans ton dossier personnel et télécharge Piper :
```bash
cd ~
wget [https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_linux_x86_64.tar.gz](https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_linux_x86_64.tar.gz)
```

On extrait l'archive :
```bash
tar -xf piper_linux_x86_64.tar.gz
```
*(Garde ce dossier précieusement, nous le glisserons dans le projet plus tard).*

---

## 📂 Étape 7: Récupérer le code source !

Ton environnement est prêt ! Il ne reste plus qu'à télécharger le projet Radio Academy depuis GitHub.

Place-toi dans le dossier où tu veux coder (par exemple, ton dossier personnel) :
```bash
cd ~
git clone [INSERE_ICI_LE_LIEN_DE_TON_GITHUB_PRINCIPAL]
cd projet-radio
```

**Félicitations ! Tu as survécu à l'installation.** 🏆
Maintenant que ton atelier est prêt, passe à la page suivante pour découvrir les **[Concepts à maîtriser (C, Compilation, Threads)](Concepts)** avant de plonger dans le code !