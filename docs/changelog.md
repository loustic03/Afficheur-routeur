# Changelog  

## 1.0 - 2026-01-17   
version: V1.02

- Ajout capteur PIR   
- Rallumage écran sur détection  
- Correction bug affichage valeurs
- Ajout du changelog sur la page web de l'afficheur

## 2.0 - 2026-01-18  
La version V1 est rendu obsolète  

Version: V2.00  

- Ajout Modèle ESP32-2432S028 résistif
- Mise en place de la callibration pour ESP32-2432S028 car le bus est SPI

## 2.0 - 2026-01-19  
Mise à jour de la doc  

## 2.0 - 2026-01-25 
Version V2.01
- Ajout de l'injection et passage en négatif et en rouge si injection (pas encore valider, pas de soleil ce jour)
- Ajout d'une Horloge sur une 3e pages de l'écran
- Ajout d'un programmateur journalier sur la page web pour permetre de choisir dans quel mode mettre l'afficheur
- Il y a 4 programmes horaire possibilité d'avoir l'écran sur la page normal (accueil) éteindre ou horloge
- Un case qui permet d'activer ou non le programmateur et un champ qui ouvre une popup pour l'info du mode de programme
- Ajout de modèle : ESP32-2432S028R  

## 2.0 - 2026-01-25  
Version V2.02  
- Ajout possibiliter de remonter l'info triac d'un routeur esclave et sera afficher en remplacement du triac par défaut
- Ajout du fuseau horaire pour la réunion (demande d'un utilisateur)
- Modification du code de la page web pour avoir une banière NEW VERSION  + numéro si une mise à jour est dispo
  
## 2.0 - 2026-01-27  
Version V2.03 
- Modification de la prise en compte du label sur la ligne 2 (tension ou production)
- Suppression de la ligne 4 si pas de JSY et PZEM activer (en réflexion sur l'usage future)
- Reprise de la gestion de la veille avec le programmateur actif (gestion sur les modes horloge et off) pas de besoin si page1 active

## 2.0 - 2026-01-27  
Version V2.04  
- Correction bug sur l'affichage de la vigilance
- Ajout de la récupération de TempoRte interne pour permettre à ceux qui sont sur d'ancienne version du routeur de pouvoir afficher
les couleurs Jour et Demain
- Modification de l'affichage de la ligne 4, si pas de JSY ou PZEM la ligne n'est plus afficher
- Modification pour renommer la ligne 2

## 2.0 - 2026-02-01  
Version V2.05  
- Correction bug sur la remonter d'info de TempoRte interne de l'esp quand le F1ATB est dans une version inférieur à V16.05
- Suppression du bouton plus bleu et mise en place d'un swiper sur le tactile (glissement du doigt pour changer de page)  
- Ajout d'une fonction pour les utilisateurs Jeedom, cette fonction permet de pouvoir afficher en ligne 4 de l'afficheur
la puissance totale routée depuis un virtuel qui fait la somme des puissances ( si plusieurs modules remonte l'info
→ exemple PZEM , Shelly et autres
- Mise à jour de la doc
- Ajout de pouvoir allumer/éteindre/changer de page depuis l'envoi d'une commande MQTT depuis la domotique, ne fonctionne uniquement si le programmateur est désactiver

- Ajout d'un bouton dans la page LOG pour télécharger le log en fichier.txt
  
## 2.0 - 2026-02-03  
Version V2.06  
- Ajout de la possibilité de remonter l'info d'un SSR en pourcentage pour le routeur maître ou esclave (demande de lucianow1)  
  
## 2.0 - 2026-02-07  
Version V2.07  
- Ajout d'un bargraphe représentant un chauffe eau avec segment qui augmente et clignote lors de la chauffe
- Correction bug sur remonter de température
- Ajout d'une fonction supplémentaire pour remonter la production si besoin depuis la domotique en MQTT (testé sur JEEDOM)
- Ajout d'un bargraphe dedier (batterie) pour avoir l'info si en charge et remplissage

## 2.0 - 2026-02-08
Version V2.08
- Ajout d'une aleternative pour la météo, mise en place de l'info météo open-meteo (https://open-meteo.com/en/docs)
Cette API n'utilise pas de clé API et est entierement gratuite
Sur l'afficheur openweathermap est activer par défaut, il suffit d'activer open-météo depuis la page web
- Modification de la page web
- Correction d'un bug sur le bargraphe chauffe eau
- Ajout d'un bargraphe pour une batterie de stokage et alimenter par MQTT pour savoir elle est en charge et info de son % de charge

## 2.0 - 2026-02-09  
Version V2.08  
- Correction bug sur la fonction d'alternative de la météo
- Version V2.08 à réinstaller pour prendre en compte la correction

## 2.0 - 2026-02-10  
Version V2.09
- Ajout de remonter d'un 2e routeur esclave utiliser pour le moment uniquement pour l'info température canal 0 et 1
- Modification de la page web pour le 2e esclave

## 3.0 - 2026-02-14  
Version V3.00  
- Correction bug météo
- Ajout d'un Popup 'Aide MQTT' dans le formulaire MQTT F1ATB
- Remplacement du .bin de base sur le lien de téléchargement de départ (première mise ne service donc V3 par défaut)

## 3.0 - 2026-02-15
Version V3.01  
- Ajout de l'info TEMPO sur la page de l'horloge pour ceux ayant tempo
- Modification dans le Setup le démarage du server web et correction connexion au wifi
- Ajout d'un bargraphe radiateur avec choix du routeur esclave (1 ou 2)

## 3.0 - 2026-02-20  
Version V3.02  
- Ajout rotation de l'écran (demandé) non testé sur ESP32-2432S028R
- Ajout d'une page web pour Live Data
  
![Live-data](https://github.com/user-attachments/assets/11eedb49-1e95-4cc4-af5e-e5d5957590ae)  


## 3.0 - 2026-03-01
Version V3.03  
- Ajout d'une page Energie type HA
  
  ![Page-energie avec batterie](https://github.com/user-attachments/assets/02ad3e8f-d3a1-4532-9d80-e4675cfd28a8)

- Ajout d'un bargraphe batterie de stockage, fonction possible :
  remonter du % de charge et puissance de charge
  Si les 2 infos sont remonter le bargraphe indiquera le % de charge sur les segments,
  si seul l'info de puissance de charge , les segments seront animés
- Ajout fonction pour lancer un forçage de chauffe de 30 min sur le routeur par un mouvement de glisser de doigt 
 sur l'afficheur de bas en haut et arrêter le forçage par un glisser de haut en bas
- Ajout d'une fonction de contrôle et info avec l'application Telegram (voir doc)
- Modification des fonctions perso

## 3.0 - 2026-03-08
Version V3.04   

- Correction de l'animation des points sur la page Energie Live  
- Modification du code pour l'utilisation de Telegram , passage de la fonction sur le core 0
- Ajout de l'utilisation d'un PZEM PZEM-004T brancher sur l'afficheur (permet d'avoir une info de puissance si l'afficheur est installer
  sur un tableau
  
- Utilisation de la librairie MycilaPZEM de Mathieu Carbour
  
- Pin utiliser pour le PZEM : pin 22 relier sur RX et pin 21 relier sur TX permet d'être plus simple pour l'utilisation d'un JC2432W328
- Modification en pin 35 pour le capteur PIR

## 3.0 - 2026-03-14  
Version V3.04  
Cette version est à télécharger depuis la page de téléchargement de première mise en service car le firmware passe pas dans la mise à jour classique   
- version V3.041 (mise à jour classique avec modification du code sur la réception topic pour la batterie

## 3.0 -2026-03-22  
Version V3.05  
Il n'est pas possible de télécharger cette version si la V3.04 n'est pas encore en place sur l'afficheur.

- Refonte totale des pages web
- Ajout d'un écran qui reproduit la page web VISUALISATION LIVE, elle peut-être appeler depuis le programmateur dans Mode → Dashboard Web
- Ajout d'un mode déporté de l'afficheur pour être utiliser sur la tableau électrique ou autre

![Afficheur-déporté-tableau](https://github.com/user-attachments/assets/5ac68c37-da7c-49ce-8ac0-420c9dbb0b41)

## 3.0 - 2026-03-27  
Version V3.06 / 07  
- Correction bug pour utilisation PZEM sur ESP32-2432S028 (passage en V3.07 si utilisation d'un ESP32-2432S028)
- Correction topic et payload pour info photovoltaique depuis MQTT extern
- Modification de la méthode de téléchargement des firmware depuis github
- Correction bug pour le programmateur sur écran déporté 

## 3.0 - 2026-03-29  
Version V3.08  
- Alternative de choix entre un PZEM connecté sur l'afficheur ou reception de l'info depuis MQTT extern
- Modification pour l'info puissance routé sur le mode afficheur déporté
- Modification de l'intitulé pour les fonctions PZEM écran déporté
- Correction pour le téléchargement du bin depuis le PC (problème de watchdog)
- Suppression de l'activation de la vigilance par défaut (car en mode déporté elle s'affiche sur la jauge)
- Modification pour la réception du topic production photovoltaïque (problème avec domoticz)  
 
## 3.0 - 2026-03-31  
Version V3.09  
- Ajout réglage du temps avant mise en vielle de l'afficheur entre 1 min et 15 min
- Modification de la page web paramètre et rajout d'un popup dans le champ Gestion afficheur avec le réglage de la mise en veille
- Ajout d'un téléchargement de la confiration de l'écran en fichier texte
- Préparation dans le code pour l'intégration d'un JSY 194 T
  
## 4.0 - 2026-04-06  
Version V4.00  
- Amélioration de l'affichage après changement de page si utilisation de la batterie
- Correction bug pour l'extinction pour écran ESP32-2432S028R avec l'usage du capteur PIR
- Modification de la fonction pour utilisation avec PicoMQTT avec ajout sur la page web
- Ajout du stockage sur 7 jours de l'énergie journalière du PZEM (encore en test)
- Possibilité de télécharger en fichier texte l'énergie du PZEM
- Ajout d'un bouton README qui renvoi sur le github depuis la page web accueil
 
## 4.0 - 2026-04-20  
Version V4.01  
- Possibilité d'inverser la ligne d'affichage 2 & 4, depuis la page paramètres champ Labels d'affichage écran (demande d'un utilisateur)
Attention au nombre de caractére de la ligne 4 si inverser en ligne 2
- Ajout de ne pas afficher la tension en décochant la case Afficher tension depuis la page paramètres → Labels d'affichage écran
- Prise en charge de la lecture de la 2e pince pour shelly EM pro 50 , fonction activable depuis la page paramètres dans le champ Gestion afficheur
- Amélioration pour le téléchargement du firmware depuis l'afficheur (problème erreur réseau après téléchargement)

## 4.0 - 2026-05-25  
Version V4.02  
- Correction bug pour l'afficheur principal sur le bargraphe ballon eau chaude en fonction de la sonde température déclaré dans BARGRAPHE BALLON
- Ajout totale routé de la journée sur l'écran déporté si un PZEM est utiliser
- Ajout en page 2 de l'afficheur la puissance totale routé sur les 7 derniers jours

## 4.0 - 2026-08-23  
Version V4.03  
- Modification de la méthode de récupération pour Vigiscript → necessite de faire une demande de clé API depuis:
https://www.vigiscript.fr/webmaster.php
Modification de la page web pour rentrer la clé API

## 4.0 - 26-08-2026  
Version V4.03  
- Problème de mise à jour sur la vigilance actuel  
Correction récupération du J0  
Retélécharger la V4.03  

## 4.0 - 27-09-2026  
Version V4.04  
- Ajout d'une fonction pour fixer l'IP de l'afficheur depuis la page Paramètres
   
## 4.0 - 12-10-2026  
Version V4.05  (cette version est reservée pour fonctionner avec Orkelys)
- Ajout d'une page qui relie Okelys (Okelys est un petit chef d'orchestration énergétique pour piloter un F1ATB avec batterie Zendure ou Isypower)
  
Logo de ma nouveau développement Orkelys 


<img width="222" height="215" alt="image" src="https://github.com/user-attachments/assets/720f9a02-26aa-4992-aca8-85698cc6947d" />


Nouvelle page sur l'afficheur
  
<img width="1293" height="973" alt="apercu_flux_orkel-iot" src="https://github.com/user-attachments/assets/7a4abb3e-b049-4afb-8b3e-e5e46514cea9" />
 

## 4.0 - 13-10-2026  
Version V4.06 (cette version est reservée pour fonctionner avec Orkelys)

- Ajout d'un nouveau mode déporté dédié pour la batterie
- Ce nouveau mode n'est fonctionnel uniquement avec une batterie Zendure (test validé) et isypower (encore non tester) et l'utilisation d'Orkelys
  
<img width="1293" height="973" alt="apercu_ecran_deporte_orkel-iot" src="https://github.com/user-attachments/assets/1ca8639a-5946-4d87-84dd-d98415302698" />


Modification du programmateur, tout les modes programmer permettre uniquement l'affichage de ce nouveau mode déporté au heures choisi et le mode OFF
permet d'éteindre l'afficheur   

## 4.0 - 06-11-2026  
Version V4.09  

- Ajout d'une fonction pour recevoir les infos par MQTT d'Orkel-ioT pour l'affichage de la batterie
- Modification et correction bug du bargraphe batterie

## 4.0 - 21-11-2026  
Version V4.10  (béta)

- Compatibilité avec le nouveau routeur F1ATB RMS-S3 (firmware V1.00 et suivants) : une case « RMS-S3 » par routeur (maître, esclave 1, esclave 2), on peut mélanger RMS-S3 et F1ATB classique
- Lecture des puissances, de l'état des actions, des températures, LTARF et Tempo au format du RMS-S3
- Commandes (forçage, mode) au format du RMS-S3 (dans le RMS-S3, cocher « Souscrire au forçage des Actions via le serveur MQTT »)
- Le RMS-S3 ne publie pas la tension par MQTT : elle n'est pas mise à jour pour ce routeur

## 4.0 - 22-11-2026  
Version V4.11  (béta)

- Météo : le journal donne enfin le vrai résultat (ville, température, humidité) ou la raison de l'échec : clé API non renseignée, clé refusée (code 401, une clé neuve peut mettre jusqu'à 2 h à être activée), lieu introuvable, trop de demandes, serveur injoignable. Avant, la ligne était écrite avant de lire la réponse (« null 0.00°C 0% null »)
- Météo : une réponse en erreur n'efface plus la météo affichée ; Open-Meteo écrit aussi son résultat dans le journal
- RMS-S3 : la 2e mesure est lue quel que soit son numéro (« s10 » constaté sur un vrai RMS-S3 au lieu de « s01 », elle n'était pas affichée)
- RMS-S3 : le mode du triac est lu sans tenir compte des majuscules (le RMS-S3 envoie « MULTI_SINUS »)
- Nouveau : Paramètres → « Tension (Shelly EM) » : l'afficheur lit lui-même la tension sur le Shelly EM de la mesure du F1ATB ou un autre Shelly EM, toutes les 30 s (le RMS-S3 ne publie pas la tension). Shelly EM 1re génération, Gen3, Gen4 et Pro EM, modèle trouvé tout seul en « Automatique ». Elle remplace la tension du routeur maître ; journal : tension lue ou raison de l'échec

**Réglage des topics avec un RMS-S3** (exemple : routeur nommé « toto », action « SSR xxx », broker intégré de l'afficheur)

| Où | Champ | Valeur |
|---|---|---|
| RMS-S3 | MQTT Device Name / Nom routeur | `toto` (seulement le nom, sans « _state ») |
| RMS-S3 | Serveur MQTT | adresse IP de l'afficheur, port 1883 |
| RMS-S3 | Souscrire au forçage des Actions via le serveur MQTT | coché |
| Afficheur | Topic PicoMQTT | `toto_state` |
| Afficheur | Routeur RMS-S3 (V1.00, bêta) | coché |
| Afficheur | Préfixe topic (Device Name) | `toto` |
| Afficheur | Nom du Triac | `SSR xxx` (nom exact de l'action dans le RMS-S3) |
| Afficheur | SSR routeur maître | coché si l'action est un SSR |

- Le RMS-S3 publie lui-même trois topics : `toto_state` (températures, tarif), `toto_Sources_state` (puissances) et `toto_Actions_state` (triac / SSR). L'afficheur trouve les deux derniers tout seul à partir de `toto_state`
- Les espaces sont permis dans le nom (ex. `Routeur toto_state`), mais il faut écrire exactement la même chose des deux côtés, sans espace en trop à la fin
- Si le RMS-S3 a un préfixe de publication, il faut l'ajouter devant : `prefixe/toto_state` (MQTT Explorer montre le topic exact)
- Après un changement de topic, redémarrer l'afficheur

- Nouvelle documentation complète (même lien que le bouton « Documentation ») en préparation
  
## 4.0 - 22-11-2026  
Version V4.12  (béta)
- Page web : « Aide MQTT » détaillée : F1ATB classique sans domotique, RMS-S3 (réglages dans le routeur et dans l'afficheur,
les 3 topics, la tension par Shelly EM), domotique (broker distant), les pièges (_state, majuscules, espaces, préfixe,
redémarrage) et comment vérifier (journal, MQTT Explorer). « Info Forçage » : souscription au forçage, nom de l'action
du RMS-S3. Les fenêtres d'aide longues défilent.

## 4.0 - 25-11-2026  
Version V4.13 

- Version béta 
- Nouveau : lecture de **Solar Assistant** (Raspberry relié à l'onduleur : Deye, Victron, Growatt…) par son API locale, sans MQTT : le F1ATB et l'afficheur gardent leur broker PicoMQTT. Réglage dans Options → « Solar Assistant (API locale) » : IP du Raspberry, mot de passe de Solar Assistant, lecture toutes les 10 s par défaut
- Page **Flux** avec Solar Assistant : solaire et batterie de Solar Assistant, réseau et ballon (température et routage) du F1ATB maître, maison calculée, avec les points animés, comme pour Orkel-ioT
- **Batterie** : nouvelle source « Solar Assistant » (%, charge / décharge et puissance), sans aucun topic à saisir
- **Production solaire** depuis Solar Assistant : accueil, Energie Live, Dash et Telegram
- Journal : valeurs lues et topics trouvés à la 1re lecture, ou raison de l'échec (mot de passe refusé, Raspberry injoignable…)
- Correction : une production MQTT envoyée en nombre seul (« 1234 ») est maintenant lue

**Réglage avec Solar Assistant**

| Où | Champ | Valeur |
|---|---|---|
| Afficheur → Options → Solar Assistant | Lire Solar Assistant | coché |
| | IP du Raspberry | adresse IP du Raspberry (ex. `192.168.1.42`) |
| | Mot de passe | celui de la page web de Solar Assistant (identifiant `admin`) |
| | Page Flux avec Solar Assistant | coché pour la page Flux |
| | Production solaire de Solar Assistant | coché pour la ligne production |
| Afficheur → Options → Batterie | Source des infos | « Solar Assistant (API locale) » |

- Valeurs lues dans Solar Assistant : `pv_power`, `battery_state_of_charge` et `battery_power` (+ charge / - décharge), dans `total`, sinon dans `inverter_1` puis `battery_1`
- Le réseau reste celui mesuré par le F1ATB ; la maison est calculée (solaire + réseau - batterie)

## 4.0 - 25-11-2026 (complétée le 29-12-2026)
Version V4.14

- Options → Solar Assistant : nouveau bouton **« ℹ Aide Solar Assistant »** : quoi cocher, laisser vides les topics de « Production PV », source « Solar Assistant » dans le bloc Batterie, vérification dans les logs et explication des erreurs (mot de passe refusé, injoignable, 404)
- Après l'enregistrement de Solar Assistant ou de la page Flux Orkel-ioT, retour sur la page Options (avant : page introuvable)
- Panneaux branchés sur la batterie (Zendure à entrées PV, Izypower en lecture locale) : envoyés par **Orkel-ioT V2.0.7** (champ « pvb » du message orkel-iot/etat), à part de la production
- Page **Flux Orkel-ioT** : nouvelle tuile jaune **« PV BATTERIE »** en bas, entre la batterie et le ballon, avec des points animés des panneaux vers la batterie. Elle n'apparaît que si Orkel-ioT envoie l'info : sans panneaux sur la batterie, la page ne change pas
- **Accueil** : petit texte jaune **« PV 350W »** sous la pile de la batterie, quand les panneaux produisent (batterie « Orkel-ioT (automatique) » affichée sur l'accueil)
