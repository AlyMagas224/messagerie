Babil, messagerie instantanée

Projet Fil-Rouge du cours 8WEB101 Conception et programmation de sites Web à l'UQAC.

Équipe : Aly Magassouba et Mamadou Saliou Conde

Site en ligne : https://alymagas224.github.io/messagerie

On peut aussi y accéder depuis n'importe quel navigateur avec : https://www.monbabil.com


Présentation

Pour ce projet, nous avons créé Babil, une messagerie instantanée sur le Web. Elle permet de discuter en temps réel avec ses contacts, soit en conversation privée, soit dans des salons de groupe. On peut envoyer des messages texte et des images.

Nous avons fait le site en HTML, CSS et JavaScript. Il est hébergé sur GitHub Pages. Pour enregistrer les comptes, les salons et les messages, nous utilisons Supabase.


Fonctionnalités principales

Inscription et connexion : l'utilisateur crée son compte avec son courriel, un mot de passe, un pseudo et une couleur pour son avatar.

Contacts : on ajoute un contact avec son pseudo, on peut le retirer et on voit s'il est en ligne.

Salons : on retrouve ses conversations privées et ses groupes, classés selon l'activité, avec le nombre de messages non lus.

Messages en temps réel : les messages arrivent tout de suite, sans avoir besoin de recharger la page.

Heure des messages : chaque message affiche son heure, et les conversations sont séparées par jour (aujourd'hui, hier ou la date).

Mot de passe oublié : l'utilisateur reçoit un lien par courriel pour choisir un nouveau mot de passe.


Fonctionnalités secondaires

Notifications : un son, une notification du navigateur et le nombre de messages non lus dans l'onglet.

Images : on peut envoyer une image avec le bouton trombone, en la collant ou en la glissant dans la conversation (PNG, JPEG, GIF ou WEBP, 5 Mo au maximum).

En ligne ou hors ligne : une pastille verte montre qui est connecté, sinon on voit l'heure de la dernière connexion.

En train d'écrire : on voit quand l'autre personne est en train de taper un message.

Envoyé, reçu, lu : une coche quand le message est envoyé, deux coches quand il est reçu, et deux coches en couleur quand il est lu.


Notre fonctionnalité supplémentaire : les réactions emoji

Nous avons choisi d'ajouter les réactions. On peut réagir à un message avec 👍 ❤️ 😂 😮 😢 ou 🎉. Les réactions apparaissent sous le message avec leur nombre. En passant la souris dessus, on voit qui a réagi, et on peut retirer sa réaction en cliquant de nouveau. Les réactions sont enregistrées dans Supabase et tout le monde dans la conversation les voit en même temps.


Technologies utilisées

HTML5 pour la structure des pages.

CSS3 pour le style, avec un thème clair et un thème sombre, et un affichage adapté au téléphone.

JavaScript, sans framework, pour toute l'interactivité.

Supabase pour la base de données, les comptes, le temps réel et le stockage des images.

GitHub Pages pour mettre le site en ligne.


Organisation des fichiers

Les pages du site sont à la racine : index.html (accueil), inscription.html, connexion.html, chat.html (la messagerie), profil.html, aide.html (aide et FAQ) et 404.html (page introuvable).

Le dossier assets contient le logo et les illustrations.

Le dossier css contient les feuilles de style.

Le dossier js contient le JavaScript : config.js pour la connexion à Supabase, services pour l'accès aux données, utils pour les petites fonctions utiles, pages pour les scripts des pages publiques et chat pour tout ce qui concerne la messagerie.

Le dossier supabase contient schema.sql, le fichier qui crée les tables et les règles de sécurité de la base de données.

Le dossier docs contient conception.md, avec notre arborescence, nos maquettes et notre modèle de données.


Sécurité

Un utilisateur peut seulement voir les messages des conversations dont il fait partie. Nous avons utilisé les règles de sécurité de Supabase (Row Level Security) pour ça.

C'est le serveur qui enregistre l'auteur et l'heure de chaque message, donc personne ne peut se faire passer pour quelqu'un d'autre.

Les messages sont affichés comme du simple texte, ce qui empêche quelqu'un d'injecter du code dans la page.


Déroulement du projet

Séance 2 : nous avons fait la conception du site, l'arborescence et les maquettes.

Séance 3 : nous avons écrit la structure HTML et publié le site sur GitHub Pages.

Séance 4 : nous avons fait le style en CSS.

Séance 5 : nous avons ajouté le JavaScript pour envoyer et afficher les messages.

Séance 6 : nous avons relié le site à Supabase pour enregistrer les données.

Séance 7 : nous avons optimisé le site et l'avons adapté au téléphone.

Séance 8 : nous avons terminé le projet, fait les tests et écrit la documentation.
