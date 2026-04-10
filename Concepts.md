# 🧠 2. Concepts à maîtriser

Avant de plonger la tête la première dans le code de notre radio, il est important de comprendre les règles du jeu. Le langage C et l'environnement Linux peuvent sembler intimidants au début, mais une fois que l'on comprend la logique derrière, tout devient très clair !

Voici le "kit de survie" des concepts que tu vas rencontrer dans ce projet. Lis-les tranquillement.

---

## 🏗️ 1. L'usine à code : La Compilation et le Makefile

Contrairement au Python ou au JavaScript, l'ordinateur ne peut pas lire le langage C directement. Il faut **traduire** ton texte en langage machine (des 0 et des 1). C'est le rôle du compilateur (l'outil `gcc` que nous avons installé).

* **Le fichier source (`.c`) :** C'est ton texte, compréhensible par un humain.
* **Le fichier objet (`.o`) :** C'est le brouillon traduit par l'ordinateur.
* **L'exécutable :** C'est le programme final, prêt à être lancé.

**Le problème :** Quand tu as 10 fichiers `.c`, taper la commande de traduction pour chacun d'eux est un enfer.
**La solution : Le Makefile !**
C'est un fichier texte (comme un livre de recettes) qui dit à l'ordinateur : *"Voici comment assembler mon projet"*. Grâce à lui, tu n'auras qu'à taper la commande `make` dans ton terminal, et il compilera tout automatiquement, en ne retraduisant que les fichiers que tu as modifiés !

---

## 📍 2. Les Pointeurs et la Mémoire (Le grand frisson du C)

En C, tu es le maître absolu de la mémoire de ton ordinateur. Mais un grand pouvoir implique de grandes responsabilités.

* **La variable classique :** C'est une boîte dans laquelle tu ranges une valeur (ex: `int age = 20;`).
* **Le Pointeur (l'étoile `*`) :** Ce n'est pas une boîte. C'est un post-it sur lequel tu notes **l'adresse** d'une boîte. 

**Pourquoi c'est utile ?** Imagine que tu as un fichier audio (MP3) de 50 Mo en mémoire. Si tu veux le donner à une autre fonction de ton programme, le copier prendrait trop de temps et de place. À la place, on utilise un pointeur : on donne juste l'*adresse* de la musique à la fonction.

* **Le loyer (`malloc`) et l'expulsion (`free`) :** Quand notre radio lit de la musique, elle a besoin d'espace temporaire (un buffer). En C, on doit demander cet espace au système (c'est le `malloc()`). **Attention !** Quand la chanson est finie, tu DOIS rendre cet espace au système en utilisant `free()`. Si tu oublies, c'est ce qu'on appelle une **fuite de mémoire** (Memory Leak), et ton PC finira par planter !

---

## 🤹 3. Les Threads et le Mutex (Faire deux choses à la fois)

Par défaut, un programme lit les instructions de haut en bas, l'une après l'autre. 
Mais notre radio doit faire plusieurs choses **en même temps** :
1. Lire la playlist en boucle.
2. Écouter sur le réseau si tu essaies de prendre le direct (Live) avec ton micro.

C'est là qu'interviennent les **Threads** (les fils d'exécution). Ce sont comme des bras supplémentaires pour ton programme. Un bras mixe la musique, l'autre bras attend la connexion réseau.

**Le problème des Threads : Le Mutex**
Que se passe-t-il si les deux bras essaient d'attraper le micro en même temps ? C'est le crash ! 
Pour éviter cela, on utilise un **Mutex** (Mutual Exclusion). Vois ça comme un **bâton de parole**. Si le Thread A tient le Mutex, le Thread B doit attendre qu'il le repose pour pouvoir agir. Nous l'utiliserons pour basculer de la Playlist au Direct en toute sécurité.

---

## 📡 4. Le Réseau : Client, Serveur et Flux (Stream)

Notre radio ne se contente pas de jouer de la musique sur tes enceintes, elle l'envoie sur Internet. Voici le chemin du son :

1. **La Source (Notre programme C) :** Il décode le fichier `.mp3` ou `.ogg`, le transforme en son pur, et l'envoie sur le réseau avec le bon mot de passe.
2. **Le Serveur (Icecast2) :** C'est la grande tour radio de la ville. Il reçoit la musique de notre programme, et la multiplie pour l'envoyer à tous ceux qui écoutent.
3. **Le Client (Toi, tes amis) :** C'est le navigateur web ou VLC qui se connecte au serveur Icecast pour écouter le flux (*stream*) en direct.

---

## 🚀 Prêt pour la suite ?

Si tu as compris globalement ces 4 points, tu es largement armé pour affronter le code ! 

👉 Passe maintenant au gros morceau : **[3. Le Cœur de la Radio (Core Radio)](Core-Radio)** pour comprendre comment notre programme principal fonctionne !