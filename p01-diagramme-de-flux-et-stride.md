# PPE-C32-P01 — Diagramme de flux et analyse STRIDE d'une application web

**Étudiante :** Rrudhani Deaa — Classe E1A
**Cours :** DevSecOps — Compétence PPE-C32 (modélisation des menaces)
**Outil :** OWASP Threat Dragon 2.6.2 (application de bureau, interface en français)
**Application étudiée :** MediRDV, application fictive de prise de rendez-vous médicaux (toutes les données sont fictives)

> 📷 **Version illustrée avec toutes les captures d'écran :** [hackmd.io/@deaarrdh2/B1dEMOaemg](https://hackmd.io/@deaarrdh2/B1dEMOaemg)

---

## 1. Objectif du TP

Le but est de faire la **modélisation des menaces** d'une application web au moment de sa conception, avant qu'une seule ligne de code soit écrite :

1. dessiner le **diagramme de flux de données (DFD)** de l'application ;
2. placer les **frontières de confiance** ;
3. trouver les menaces élément par élément avec la méthode **STRIDE** ;
4. proposer une **contre-mesure testable** pour chaque menace ;
5. savoir repérer et corriger les **erreurs d'analyse** les plus fréquentes ;
6. rendre le modèle, le rapport et une synthèse.

> Pourquoi au moment de la conception : une faille trouvée sur un schéma se corrige en changeant une flèche ou une règle. La même faille trouvée en production demande de réécrire du code, de redéployer, et parfois de prévenir les utilisateurs.

---

## 2. Rappels de cours

### 2.1 Les éléments d'un DFD

| Élément | Forme dans Threat Dragon | Rôle |
|---|---|---|
| Acteur (entité externe) | Rectangle | Personne ou système qu'on ne contrôle pas |
| Processus | Cercle | Programme qui reçoit, traite et renvoie des données |
| Stockage | Deux lignes horizontales | Endroit où les données sont enregistrées |
| Flux de données | Flèche | Données qui circulent d'un élément à un autre |
| Frontière de confiance | Ligne en pointillés | Limite entre deux zones de niveau de confiance différent |

### 2.2 La méthode STRIDE

| Lettre | Nom dans Threat Dragon | Propriété attaquée | Exemple |
|---|---|---|---|
| **S** | Usurpation d'identité | Authentification | Se connecter avec le compte d'un autre |
| **T** | Falsification | Intégrité | Modifier des données sans en avoir le droit |
| **R** | Répudiation | Traçabilité | Nier avoir fait une action |
| **I** | Divulgation d'information | Confidentialité | Lire des données qu'on ne devrait pas voir |
| **D** | Déni de service | Disponibilité | Rendre le service inutilisable |
| **E** | Élévation de privilège | Autorisation | Obtenir plus de droits que son propre compte |

### 2.3 Types STRIDE possibles selon l'élément

| Élément | Types applicables | Pourquoi |
|---|---|---|
| Acteur | S, R | On peut se faire passer pour lui, ou il peut nier ses actions |
| Processus | S, T, R, I, D, E | Il traite les données, donc tout peut l'atteindre |
| Stockage | T, R, I, D | Les données peuvent être modifiées, lues, effacées ou rendues indisponibles |
| Flux | T, I, D | Les données en transit peuvent être modifiées, lues ou bloquées |

### 2.4 Statuts et priorités dans Threat Dragon

- **Status :** N/A (non applicable), **Ouvrir** (menace non traitée), **Mitigé** (une contre-mesure est prévue).
- **Priorité :** à venir, Faible, **Moyen**, **Élevé**, Critique.
- Un élément qui a au moins une menace au statut **Ouvrir** s'affiche **en rouge** sur le diagramme.

---

## 3. L'application MediRDV

MediRDV permet :

- aux **patients** de créer un compte, prendre, consulter et annuler leurs rendez-vous ;
- au **secrétariat médical** de gérer les agendas des praticiens ;
- d'envoyer des **rappels par SMS** grâce à un prestataire externe ;
- de garder une **trace** de toutes les actions dans un journal d'audit.

Architecture retenue :

- un **Front web** (l'interface affichée dans le navigateur) ;
- une **API REST** hébergée sur SRV-APP01, qui contient la logique métier et le contrôle des accès ;
- une **base de données** qui contient les comptes et les rendez-vous ;
- un **journal d'audit** séparé.

---

## 4. Jour 1 : installation et création du modèle

### Étape 1 : télécharger Threat Dragon

Sur la page GitHub d'OWASP Threat Dragon, dans **Releases**, j'ai téléchargé la version **2.6.2** pour Windows (fichier `.exe`), puis je l'ai installée.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> On utilise la version de bureau plutôt que la version web, pour enregistrer le modèle directement sur le PC sans compte GitHub.

### Étape 2 : passer l'interface en français

En haut de la fenêtre, j'ai cliqué sur le menu des langues et choisi **Français**. Les types STRIDE apparaissent alors en français (Usurpation d'identité, Falsification…).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### Étape 3 : créer le modèle

Sur l'accueil, j'ai cliqué sur **Créer un nouveau modèle vide**.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

J'ai ensuite rempli :

- **Titre :** `MediRDV - Prise de rendez-vous médicaux`
- **Auteur :** `Rrudhani Deaa`
- **Description de haut niveau du système :** `Modèle de menaces de l'application fictive MediRDV (front web, API, base de données, envoi de SMS), réalisé avant le développement.`

Dans la partie **Diagrammes**, j'ai cliqué sur **Ajouter un nouveau diagramme**, choisi le type **STRIDE** et l'ai nommé `DFD niveau 0 - MediRDV`, avec la description `Diagramme de flux de données de MediRDV : acteurs, processus, stockages, flux et frontières de confiance`.

> Le niveau 0 est la vue d'ensemble de l'application : un seul schéma avec tous les grands éléments.

> **Capture 1** — Formulaire du modèle MediRDV rempli (titre, auteur, réviseur, description, diagramme STRIDE).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

En ouvrant le diagramme, on arrive sur un canevas vide, avec les éléments à gauche et les panneaux Propriétés et Menaces en bas :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### Étape 4 : enregistrer le modèle

J'ai cliqué sur **Sauvegarder**. Threat Dragon n'avait pas les droits pour écrire directement dans `C:\HTML`, donc le modèle a d'abord été enregistré dans mon dossier utilisateur. Je l'ai ensuite copié avec l'Explorateur dans :

```
C:\HTML\p01_Rrudhani_Deaa\modele\MediRDV.json
```

> Le modèle est un fichier **JSON** : c'est du texte, donc on peut l'ouvrir dans VS Code, le versionner avec Git et le rouvrir dans Threat Dragon sur un autre poste.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

---

## 5. Jour 2 : le diagramme de flux (DFD)

### 5.1 Ajouter les éléments

J'ai ouvert le diagramme, puis pour chaque élément :

1. je l'ai fait glisser depuis le panneau **Entités** à gauche ;
2. j'ai cliqué dessus ;
3. j'ai rempli son **Nom** dans le panneau **Propriétés** en bas.

| Élément | Type | Propriétés cochées / description |
|---|---|---|
| Patient | Acteur | — |
| Secrétariat médical | Acteur | — |
| Fournisseur SMS | Acteur | Prestataire externe |
| Front web MediRDV | Processus | Interface web dans le navigateur |
| API MediRDV | Processus | `API REST sur SRV-APP01 : logique métier et contrôle des accès.` |
| Base de données MediRDV | Stockage | **Encrypté** et **Conserve les identifiants** |
| Journal d'audit | Stockage | **Est un journal** |

> Les cases cochées sur les stockages servent à l'analyse : **Conserve les identifiants** signale une cible de valeur, **Encrypté** indique que les données sont chiffrées au repos, **Est un journal** signale un stockage qui sert de preuve.

> **Capture 2** — Propriétés de la Base de données MediRDV (cases Encrypté et Conserve les identifiants cochées).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

Propriétés des autres éléments :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 5.2 Tracer les flux de données

Pour chaque flux :

1. je survole l'élément de départ, des petits ronds (les **ports**) apparaissent sur ses bords ;
2. je tire une flèche depuis un port jusqu'à l'élément d'arrivée ;
3. je clique sur le **texte au milieu de la flèche** pour ouvrir ses propriétés ;
4. je remplis le **Nom**, le **Protocole** et je coche **Encrypté** et/ou **Réseau public**.

| N° | Nom | De → Vers | Protocole | Encrypté | Réseau public |
|---|---|---|---|---|---|
| F1 | Identifiants et demandes de RDV | Patient → Front web | HTTPS | ✔ | ✔ |
| F2 | Pages et confirmations | Front web → Patient | HTTPS | ✔ | ✔ |
| F3 | Gestion des agendas | Secrétariat médical → Front web | HTTPS | ✔ | ✔ |
| F4 | Appels API (jeton + données) | Front web → API | HTTPS | ✔ | |
| F5 | Réponses API | API → Front web | HTTPS | ✔ | |
| F6 | Requêtes SQL | API → Base de données | TLS | ✔ | |
| F7 | Résultats SQL | Base de données → API | TLS | ✔ | |
| F8 | Demande d'envoi de SMS | API → Fournisseur SMS | HTTPS | ✔ | ✔ |
| F9 | Accusé d'envoi (webhook) | Fournisseur SMS → API | HTTPS | ✔ | ✔ |
| F10 | Événements d'audit | API → Journal d'audit | Écriture locale | | |

> Pourquoi un flux aller et un flux retour plutôt qu'une flèche double : les menaces ne sont pas les mêmes dans les deux sens. Par exemple, F6 (requêtes) peut porter une injection SQL, alors que F7 (résultats) peut porter une fuite de données.

> Le **webhook** (F9) est un appel que le fournisseur SMS fait vers notre API pour dire « le SMS est bien parti ».

Les flux une fois tracés, avant d'être renommés :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

Le DFD avec les flux nommés :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> **Captures 3** — Propriétés de chaque flux, de F1 à F10 (nom, protocole, cases cochées).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 5.3 Placer les frontières de confiance

J'ai fait glisser **Trust Boundary** depuis le panneau **Délimitations**, puis je l'ai déplacée et étirée pour qu'elle coupe les bons flux. Je l'ai nommée dans **Propriétés** et j'ai ajouté une description.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

| N° | Nom | Flux qui la traversent | Description |
|---|---|---|---|
| FC1 | Internet / Application | F1, F2, F3 | Les utilisateurs arrivent depuis Internet, une zone qu'on ne contrôle pas. |
| FC2 | Application / Zone de données | F6, F7, F10 | La base et le journal contiennent les données sensibles et sont isolés de l'application. |
| FC3 | Système / Prestataire externe | F8, F9 | Les données sortent vers un prestataire qu'on ne contrôle pas. |

> Une frontière de confiance marque l'endroit où les données changent de niveau de confiance. Tous les flux qui la traversent doivent être analysés en priorité.

> **Capture 4** — Les trois frontières de confiance FC1, FC2 et FC3 placées sur le diagramme.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> **Capture 5** — DFD complet : 7 éléments, 10 flux et 3 frontières.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 5.4 Problèmes rencontrés au Jour 2

| Problème | Solution |
|---|---|
| Des flèches en trop créées sans le vouloir | Survoler la flèche : un petit **✖ rouge** apparaît sur elle, un clic dessus la supprime |
| Une flèche double entre l'API et la base | Supprimer la flèche double et faire deux flux séparés, F6 et F7 |
| Le flux Front web → API nommé « F1 » par erreur | Renommé en **F4** |
| Le flux du secrétariat sans nom | Nommé **F3 - Gestion des agendas** |
| Les libellés de F2 et F3 qui se chevauchaient | Déplacer le rectangle Secrétariat médical |
| F3 qui partait de l'intérieur du rectangle Secrétariat | Rattacher le début de la flèche au port de droite du rectangle |
| F8 qui entrait dans le rectangle Fournisseur SMS | Déplacer le rectangle pour que la flèche s'arrête sur son bord |

> Attention : le **✖ rouge** qui apparaît au survol d'une flèche la supprime. Pour sélectionner un flux sans le supprimer, il faut cliquer sur son **texte au milieu**. En cas d'erreur : **Ctrl+Z**.

Le diagramme avec les flèches en trop, avant le nettoyage :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

Le diagramme avec les libellés qui se chevauchaient, avant les corrections visuelles :

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

---

## 6. Jour 3 : analyse STRIDE

### 6.1 Méthode

Pour chaque menace :

1. cliquer sur l'élément concerné (ou sur le texte du flux) ;
2. dans le panneau **Menaces** à droite, cliquer sur **+ Nouvelle Menace** ;
3. remplir **Titre**, **Type**, **Description** ;
4. **Status :** Ouvrir ; **Priorité :** Moyen ou Élevé ; **Score** et **Mesures de mitigation :** vides ;
5. cliquer sur **Appliquer**, puis sur **Sauvegarder**.

> Attention : sur une nouvelle menace, le bouton rouge **Retirer** la supprime. Il faut bien cliquer sur **Appliquer**.

Threat Dragon numérote les menaces dans l'ordre de création, de **#1** à **#14**.

### 6.2 Les 14 menaces

| N° | Élément | Titre | Type | Priorité |
|---|---|---|---|---|
| #1 | Patient | Vol de compte patient | Usurpation d'identité (S) | Élevé |
| #2 | Patient | Annulation niée par le patient | Répudiation (R) | Moyen |
| #3 | Secrétariat médical | Action sur l'agenda non traçable | Répudiation (R) | Moyen |
| #4 | Fournisseur SMS | Faux accusé d'envoi SMS | Usurpation d'identité (S) | Moyen |
| #5 | API MediRDV | Jeton d'accès volé ou forgé | Usurpation d'identité (S) | Élevé |
| #6 | API MediRDV | Messages d'erreur trop détaillés | Divulgation d'information (I) | Moyen |
| #7 | API MediRDV | Saturation de l'API | Déni de service (D) | Élevé |
| #8 | API MediRDV | Accès aux fonctions du secrétariat | Élévation de privilège (E) | Élevé |
| #9 | Base de données MediRDV | Injection SQL | Falsification (T) | Élevé |
| #10 | Base de données MediRDV | Vol des données de santé | Divulgation d'information (I) | Élevé |
| #11 | Journal d'audit | Effacement des traces | Falsification (T) | Moyen |
| #12 | Flux F4 | Modification de la requête de RDV | Falsification (T) | Élevé |
| #13 | Flux F8 | Motif médical dans le SMS | Divulgation d'information (I) | Moyen |
| #14 | Flux F8 | Envoi massif de SMS abusifs | Déni de service (D) | Moyen |

**Répartition :** S = 3, T = 3, R = 2, I = 3, D = 2, E = 1. On a 8 menaces de priorité élevée et 6 de priorité moyenne.

### 6.3 Descriptions des menaces

- **#1 Vol de compte patient :** Un attaquant réutilise des identifiants volés pour se connecter au compte d'un patient et voir ou annuler ses rendez-vous.
- **#2 Annulation niée par le patient :** Un patient nie avoir annulé un rendez-vous, et le cabinet ne peut pas prouver le contraire faute de trace horodatée.
- **#3 Action sur l'agenda non traçable :** Un membre du secrétariat supprime un créneau, et personne ne peut savoir qui l'a fait car le compte est partagé.
- **#4 Faux accusé d'envoi SMS :** Un attaquant envoie un faux accusé d'envoi en se faisant passer pour le fournisseur SMS, et l'application croit que le rappel est parti.
- **#5 Jeton d'accès volé ou forgé :** Un attaquant appelle l'API avec un jeton volé ou forgé et se fait passer pour un patient légitime.
- **#6 Messages d'erreur trop détaillés :** Un attaquant provoque une erreur et l'API renvoie un message détaillé (version, requête SQL) qui l'aide à préparer une attaque.
- **#7 Saturation de l'API :** Un attaquant envoie des milliers de requêtes par minute et rend le service indisponible pour les vrais patients.
- **#8 Accès aux fonctions du secrétariat :** Un patient connecté appelle une route réservée au secrétariat car l'API ne vérifie pas son rôle, et il modifie les agendas.
- **#9 Injection SQL :** Un attaquant injecte du SQL dans un champ du formulaire et modifie ou supprime des rendez-vous dans la base.
- **#10 Vol des données de santé :** Un attaquant qui récupère une sauvegarde de la base lit en clair les données de santé des patients.
- **#11 Effacement des traces :** Un administrateur malveillant efface les lignes du journal pour cacher ses actions.
- **#12 Modification de la requête de RDV :** Un patient modifie la requête (l'identifiant du rendez-vous) pour déplacer ou annuler le rendez-vous d'un autre patient.
- **#13 Motif médical dans le SMS :** Le texte du SMS contient le motif du rendez-vous, donc le fournisseur et l'opérateur voient une donnée de santé.
- **#14 Envoi massif de SMS abusifs :** Un attaquant crée de faux rendez-vous en masse, ce qui déclenche des milliers de SMS payants qui épuisent le crédit du compte.

### Captures de création des menaces

**#1 Vol de compte patient**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#2 Annulation niée par le patient**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#3 Action sur l'agenda non traçable**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#4 Faux accusé d'envoi SMS**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> Sur cette capture, la ligne « Mesures de mitigation : vide. » avait été ajoutée par erreur dans la description. Je l'ai retirée avant d'appliquer.

**#5 Jeton d'accès volé ou forgé**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#6 Messages d'erreur trop détaillés**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#7 Saturation de l'API**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#8 Accès aux fonctions du secrétariat**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#9 Injection SQL**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#10 Vol des données de santé**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#11 Effacement des traces**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#12 Modification de la requête de RDV**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#13 Motif médical dans le SMS**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#14 Envoi massif de SMS abusifs**

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 6.4 Justification des choix

- **L'API a 4 menaces** : c'est un processus, donc les six types STRIDE s'appliquent, et tout passe par elle (patients, secrétariat, base, SMS).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

- **#5 est une usurpation et #8 une élévation de privilège** : avec un jeton volé, l'attaquant a les mêmes droits que la victime ; avec #8, un patient obtient plus de droits que son propre compte.
- **#11 est une falsification et pas une répudiation** : l'attaque modifie le contenu du journal. Effacer le journal est le moyen qui permettrait ensuite de nier.
- **#12 est placée sur le flux F4** : l'attaque se passe pendant le transport de la requête, quand le patient change l'identifiant avant l'envoi.
- **#13 et #14 sont placées sur F8** : ce flux traverse la frontière FC3 vers un prestataire externe.

> **Capture 6** — `06_dfd_menaces.png` : le DFD avec les 9 éléments menacés en rouge (Patient, Secrétariat médical, Fournisseur SMS, API, Base de données, Journal d'audit, F4 et F8).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

---

## 7. Jour 4 : contre-mesures

### 7.1 Méthode

Pour chaque menace :

1. cliquer sur l'élément, puis sur le **titre de la menace** dans le panneau **Menaces** ;
2. remplir **Mesures de mitigation** avec une mesure précise **et un test** ;
3. passer le **Status** de **Ouvrir** à **Mitigé** ;
4. **Appliquer**, puis **Sauvegarder**.

> Une contre-mesure vague comme « sécuriser la connexion » ne peut pas être vérifiée. Avec un test, on sait exactement quoi essayer et quel résultat attendre.

### 7.2 Les 14 contre-mesures

**#1 Vol de compte patient**
Double authentification (code à usage unique envoyé par SMS ou par une application) et blocage du compte pendant 15 minutes après 5 échecs de connexion. Test : saisir 6 fois un mauvais mot de passe → le compte est bloqué et un message s'affiche.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#2 Annulation niée par le patient**
Chaque création, modification ou annulation de rendez-vous est enregistrée dans le journal d'audit (date, heure, compte, adresse IP) et un e-mail de confirmation est envoyé au patient. Test : annuler un rendez-vous → une ligne apparaît dans le journal et le patient reçoit l'e-mail.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#3 Action sur l'agenda non traçable**
Un compte nominatif par secrétaire (aucun compte partagé) et chaque action sur les agendas est enregistrée dans le journal d'audit avec le nom du compte. Test : modifier un agenda avec le compte d'une secrétaire → le journal affiche son nom, la date et l'action.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#4 Faux accusé d'envoi SMS**
Chaque accusé d'envoi (webhook) est signé par le fournisseur avec une clé secrète partagée (signature HMAC). L'API recalcule la signature et refuse le message si elle ne correspond pas. Test : envoyer un faux webhook sans signature valide → l'API répond 401 et ignore le message.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#5 Jeton d'accès volé ou forgé**
Chaque appel à l'API doit porter un jeton d'accès OAuth 2 (JWT) signé, valable 15 minutes. L'API vérifie la signature et la date d'expiration du jeton avant de répondre. Test : appeler l'API sans jeton, avec un jeton modifié ou expiré → l'API répond 401.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#6 Messages d'erreur trop détaillés**
Les messages d'erreur renvoyés à l'utilisateur sont génériques (« Une erreur est survenue ») et ne contiennent ni détail technique, ni requête SQL, ni chemin de fichier. Le détail de l'erreur est écrit uniquement dans le journal d'audit. Test : provoquer une erreur (paramètre invalide) → l'API répond un message générique et le détail apparaît seulement dans le journal.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#7 Saturation de l'API**
Limitation du débit : 60 requêtes par minute maximum par adresse IP et par compte. Au-delà, l'API refuse les requêtes pendant 1 minute. Test : envoyer 100 requêtes en une minute avec un script → à partir de la 61e, l'API répond 429.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#8 Accès aux fonctions du secrétariat**
Contrôle d'accès par rôle (RBAC) : chaque compte a un rôle (patient, secrétaire, administrateur) et l'API vérifie ce rôle côté serveur à chaque appel. Les routes de gestion des agendas (/agendas/*) sont réservées au rôle secrétaire. Test : appeler /agendas/modifier avec un jeton de patient → l'API répond 403.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#9 Injection SQL**
Toutes les requêtes SQL utilisent des requêtes paramétrées (les valeurs saisies ne sont jamais collées dans le texte de la requête) et chaque champ du formulaire est validé côté serveur (type, longueur, caractères autorisés). Test : saisir `' OR 1=1 --` dans le champ de recherche → l'API répond 400 et aucune donnée n'est modifiée.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#10 Vol des données de santé**
La base et ses sauvegardes sont chiffrées en AES-256, avec une clé stockée séparément (hors du serveur de base de données). Les mots de passe sont hachés avec bcrypt et ne sont jamais stockés en clair. Test : ouvrir un fichier de sauvegarde avec un éditeur de texte → le contenu est illisible, et la colonne des mots de passe ne contient que des empreintes bcrypt (`$2b$…`).

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#11 Effacement des traces**
Le journal est en ajout seul (append-only) : on peut écrire de nouvelles lignes, mais personne, même un administrateur, ne peut modifier ou supprimer les anciennes. Une copie est envoyée chaque nuit sur un serveur séparé auquel les administrateurs de l'application n'ont pas accès. Test : avec un compte administrateur, essayer de supprimer une ligne du journal → l'action est refusée et la tentative est elle-même enregistrée.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#12 Modification de la requête de RDV**
À chaque modification ou annulation, l'API vérifie côté serveur que le rendez-vous appartient bien au patient du jeton (contrôle de propriété). L'identifiant envoyé par le navigateur n'est jamais cru sans cette vérification. Test : connecté en tant que patient A, envoyer une requête d'annulation avec l'identifiant d'un rendez-vous du patient B → l'API répond 403 et le rendez-vous n'est pas modifié.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#13 Motif médical dans le SMS**
Le SMS contient seulement la date, l'heure et un lien vers l'espace patient, jamais le motif ni le nom du praticien ou de sa spécialité. Le détail du rendez-vous se consulte uniquement après connexion. Test : créer un rendez-vous et lire le SMS reçu → aucun motif ni spécialité n'apparaît. Risque résiduel accepté : le fournisseur sait qu'un patient a un rendez-vous dans un cabinet médical.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

**#14 Envoi massif de SMS abusifs**
Maximum 3 rendez-vous actifs par compte patient, CAPTCHA à la création d'un compte et d'un rendez-vous, et alerte envoyée à l'administrateur au-delà de 500 SMS par heure. Test : avec un même compte, essayer de créer un 4e rendez-vous → la création est refusée et aucun SMS n'est envoyé. Risque résiduel accepté : une attaque avec de nombreux faux comptes reste possible, mais elle est détectée par l'alerte.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 7.3 Codes HTTP utilisés dans les tests

| Code | Signification | Menaces |
|---|---|---|
| 400 | Requête invalide | #9 |
| 401 | Non authentifié (pas de preuve d'identité valable) | #4, #5 |
| 403 | Authentifié, mais pas le droit de faire cette action | #8, #12 |
| 429 | Trop de requêtes | #7 |

### 7.4 Risques résiduels acceptés

- **#13 :** le fournisseur SMS sait qu'un patient a un rendez-vous dans un cabinet médical.
- **#14 :** une attaque avec de nombreux faux comptes reste possible, mais elle est détectée par l'alerte.

> Une contre-mesure **réduit** souvent une menace sans la **supprimer**. On l'écrit honnêtement, parce qu'accepter un risque résiduel est une décision consciente du cabinet.

### 7.5 Problèmes rencontrés au Jour 4

| Problème | Solution |
|---|---|
| Confusion entre mes numéros de plan (M1 à M14) et ceux de Threat Dragon (#1 à #14) | Utiliser uniquement les numéros de Threat Dragon |
| La menace #8 semblait absente de l'API | Elle était en bas de la liste. Le doublon #15 créé entre-temps a été supprimé avec **Supprimer** |
| La contre-mesure de #8 parlait des routes /admin/* alors que la menace parle du secrétariat | Contre-mesure réécrite avec les routes /agendas/* et le rôle secrétaire |
| La #11 restée au statut Ouvrir | Status passé à **Mitigé** |

> **Capture 7** — `07_dfd_mitige.png` : le DFD sans aucun élément rouge, les 14 menaces sont au statut Mitigé.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> Les captures 6 et 7 côte à côte montrent l'avant/après : 9 éléments rouges, puis plus aucun.

---

## 8. Jour 5 : scénarios de diagnostic

Chaque scénario montre une **erreur d'analyse fréquente** (avant), puis sa **correction** (après). Après chaque scénario, le modèle a été remis dans son état correct et sauvegardé.

### 8.1 Scénario 1 : une menace mal classée

**Étapes :**
1. Ouvrir la menace **#5** (*Jeton d'accès volé ou forgé*) sur l'API.
2. Changer le **Type** en **Élévation de privilège**, sans appliquer → capture « avant ».
3. Remettre le **Type** sur **Usurpation d'identité** → capture « après ».
4. Cliquer sur **Annuler**.

**Explication :** avec un jeton volé, l'attaquant se fait passer pour un autre patient. Il a **les mêmes droits** que ce patient, pas plus : c'est une **usurpation d'identité (S)**. L'**élévation de privilège (E)**, c'est obtenir **plus de droits que son propre compte**, comme la menace #8. Le bon classement est important, parce que la contre-mesure en dépend : contre S, on **authentifie** (401) ; contre E, on **contrôle les rôles** (403).

> **Capture 8** — `08_scenario1_Avant.png` : Type sur Élévation de privilège.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> **Capture 9** — `08_scenario1_Après.png` : Type sur Usurpation d'identité.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 8.2 Scénario 2 : un flux qui traverse une frontière sans être analysé

**Étapes :**
1. Cliquer sur le texte du flux **F8**.
2. Cocher **Hors du domaine visé** et écrire la raison `Flux géré par le prestataire SMS, pas analysé.` → capture « avant ». La flèche F8 passe en pointillés.
3. Décocher la case et effacer la raison → capture « après ». F8 retrouve ses menaces #13 et #14.
4. **Sauvegarder**.

**Explication :** F8 traverse la frontière **FC3**, donc les données sortent vers un prestataire qu'on ne contrôle pas. C'est justement un flux à analyser en priorité. L'exclure ferait oublier la fuite du motif médical (#13) et l'envoi massif de SMS (#14). Même si le prestataire gère son propre système, c'est nous qui choisissons ce qu'on lui envoie et combien de fois.

> **Capture 10** — `10_scenario2_avant.png` : F8 hors du domaine visé, flèche en pointillés.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> **Capture 11** — `11_scenario2_apres.png` : F8 réintégré, avec ses menaces #13 et #14.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 8.3 Scénario 3 : une contre-mesure trop vague

**Étapes :**
1. Ouvrir la menace **#5** sur l'API.
2. Remplacer le texte de **Mesures de mitigation** par `Sécuriser l'API.`, sans appliquer → capture « avant ».
3. Cliquer sur **Annuler** et rouvrir la #5 : la vraie contre-mesure est toujours là → capture « après ».

**Explication :** « sécuriser » ne dit ni **quoi** faire, ni **comment** vérifier que c'est fait. La bonne version donne la technique précise (jeton OAuth 2 signé, valable 15 minutes) **et** le résultat attendu au test (401). N'importe qui peut alors vérifier si la mesure est en place.

> **Capture 12** — `12_scenario3_avant.png` : mitigation « Sécuriser l'API. ».

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

> **Capture 13** — `13_scenario3_apres.png` : mitigation précise et testable.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

---

## 9. Synthèse : les 5 menaces prioritaires

| Rang | Menace | Pourquoi elle est prioritaire | Contre-mesure clé |
|---|---|---|---|
| 1 | #1 et #5 : vol de compte et de jeton | Accès direct aux rendez-vous et aux données d'un patient | Double authentification + JWT signé de 15 min |
| 2 | #12 : modification de la requête de RDV | Facile à faire depuis le navigateur, touche les rendez-vous des autres patients | Contrôle de propriété côté serveur (403) |
| 3 | #10 : vol des données de santé | Données sensibles, impact légal et humain très fort | Chiffrement AES-256 + bcrypt |
| 4 | #8 : accès aux fonctions du secrétariat | Un patient pourrait modifier tous les agendas | RBAC vérifié côté serveur (403) |
| 5 | #7 : saturation de l'API | Plus aucun patient ne peut prendre rendez-vous | Limitation à 60 requêtes/min (429) |

---

## 10. Rendu

### 10.1 Exporter le modèle et le rapport

- **Modèle :** le fichier `MediRDV.json` est copié dans `C:\HTML\p01_Rrudhani_Deaa\modele`.
- **Rapport :** dans Threat Dragon, ouvrir le modèle, cliquer sur **Rapport**, puis imprimer la page en **PDF** (Ctrl+P → Microsoft Print to PDF).

> **Capture 14** — Page du modèle MediRDV, avec le bouton **Rapport** en bas.

📷 *[Voir la capture dans la version illustrée](https://hackmd.io/@deaarrdh2/B1dEMOaemg)*

### 10.2 Arborescence finale

```
C:\HTML\p01_Rrudhani_Deaa\
├── Captures\
│   ├── 01 à 05 : modèle, éléments, flux, frontières, DFD complet
│   ├── 06_dfd_menaces.png
│   ├── 07_dfd_mitige.png
│   ├── 08_scenario1_Avant.png
│   ├── 08_scenario1_Après.png
│   ├── 10_scenario2_avant.png
│   ├── 11_scenario2_apres.png
│   ├── 12_scenario3_avant.png
│   └── 13_scenario3_apres.png
├── modele\
│   └── MediRDV.json
└── P01_Rrudhani_Deaa.pdf
```

---

## 11. Conclusion

Ce TP m'a permis de modéliser les menaces d'une application web complète avant son développement :

- le **DFD** compte 7 éléments, 10 flux et 3 frontières de confiance ;
- l'analyse **STRIDE** a fait ressortir **14 menaces**, toutes traitées par une contre-mesure **testable** ;
- **2 risques résiduels** sont acceptés et expliqués ;
- les **3 scénarios** montrent les erreurs à éviter : mal classer une menace, exclure un flux qui traverse une frontière, écrire une contre-mesure qu'on ne peut pas vérifier.

Ce que je retiens :

- les menaces se concentrent là où les données **traversent une frontière de confiance** ;
- le **type STRIDE** choisi décide de la bonne contre-mesure (authentifier, contrôler les rôles, chiffrer, limiter…) ;
- une bonne contre-mesure se reconnaît au fait qu'on peut la **tester** et en connaître le résultat attendu.

---

↩️ [Retour au dépôt DevSecOps](./README.md)
