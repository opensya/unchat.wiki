# Infrastructure de chiffrement de bout en bout pour JavaScript

**Document :** Cahier des charges fonctionnel et technique  
**Organisation :** Opensya  
**Version :** 1.0  
**Statut :** Spécification initiale  
**Langage principal :** TypeScript  
**Protocole cryptographique principal :** Messaging Layer Security (MLS — RFC 9420)

---

# 1. Présentation du projet

## 1.1. Contexte

Le développement d'applications nécessitant des communications confidentielles implique la résolution de nombreux problèmes cryptographiques : établissement des secrets partagés, chiffrement des données, authentification des identités, renouvellement des clés, gestion des groupes, gestion des appareils et récupération sécurisée de l'historique.

Ces problématiques sont particulièrement importantes dans les applications destinées aux entreprises, où un utilisateur peut participer à plusieurs conversations, utiliser plusieurs appareils et communiquer avec des personnes qui ne sont pas nécessairement connectées au même moment.

L'objectif du projet est de fournir une infrastructure cryptographique réutilisable permettant aux développeurs d'intégrer ces fonctionnalités dans leurs applications JavaScript sans avoir à concevoir eux-mêmes un protocole cryptographique.

## 1.2. Objectif principal

Concevoir, développer et maintenir deux bibliothèques JavaScript complémentaires permettant d'intégrer le chiffrement de bout en bout dans une application existante.

Les bibliothèques doivent permettre aux participants autorisés de chiffrer et de déchiffrer leurs données sans que les serveurs chargés de leur distribution ou de leur stockage disposent des secrets nécessaires pour accéder à leur contenu.

L'infrastructure doit être suffisamment générique pour être utilisée dans différents types d'applications :

- Messagerie instantanée.
- Applications collaboratives.
- Partage sécurisé de documents.
- Communications internes d'entreprise.
- Applications de gestion de données confidentielles.
- Plateformes d'échange de données entre plusieurs participants.

## 1.3. Livrables principaux

Le projet doit fournir deux packages npm publics.

| Package | Responsabilité |
|---|---|
| `@opensya/e2ee-client` | Opérations cryptographiques exécutées sur les appareils des participants. |
| `@opensya/e2ee-server` | Gestion des informations cryptographiques publiques et coordination du protocole côté serveur. |

Les noms des packages sont provisoires.

Les deux bibliothèques doivent pouvoir être installées séparément.

Le package client ne doit pas dépendre du package serveur, et inversement. Les deux packages doivent communiquer à travers des structures de données et des contrats de protocole documentés.

---

# 2. Périmètre du projet

## 2.1. Fonctionnalités couvertes

L'infrastructure doit prendre en charge :

- Le chiffrement de bout en bout des données.
- Les communications entre deux utilisateurs.
- Les communications entre plusieurs utilisateurs.
- Les utilisateurs possédant plusieurs appareils.
- L'établissement asynchrone des secrets cryptographiques.
- Le chiffrement lorsque les destinataires sont hors ligne.
- L'ajout et la révocation des participants.
- L'ajout et la révocation des appareils.
- Le renouvellement des secrets cryptographiques.
- La vérification des identités cryptographiques.
- Le chiffrement des fichiers et des données volumineuses.
- La synchronisation sécurisée de l'historique.
- La sauvegarde et la récupération sécurisées des données.
- La protection des secrets cryptographiques persistés.
- La vérification de la cohérence des identités et des appareils.

## 2.2. Fonctionnalités exclues

Le projet ne doit pas fournir :

- Une application de messagerie complète.
- Une interface graphique.
- Un système de création de comptes utilisateurs.
- Un système d'authentification applicative.
- Un système de gestion des entreprises.
- Un serveur HTTP.
- Un serveur WebSocket.
- Un système de notifications.
- Une base de données imposée.
- Un système de stockage de fichiers imposé.
- Un système de gestion métier des conversations.
- Un système de recherche dans les messages.
- Un système de modération des contenus.

Ces responsabilités appartiennent aux applications qui utilisent les bibliothèques.

Les bibliothèques fournissent les mécanismes cryptographiques, les contrats de persistance et les informations nécessaires à leur intégration.

---

# 3. Terminologie

| Terme | Définition |
|---|---|
| User | Identité métier représentant une personne dans l'application. |
| Device | Instance autorisée d'un client cryptographique. |
| Member | Membre cryptographique d'un groupe MLS, généralement un appareil. |
| Group | Ensemble d'appareils autorisés à partager des données chiffrées. |
| Credential | Information permettant d'associer une identité à une clé de signature. |
| KeyPackage | Structure publique permettant d'intégrer un appareil dans un groupe MLS. |
| Epoch | Version de l'état cryptographique d'un groupe. |
| Proposal | Proposition de modification d'un groupe. |
| Commit | Message MLS appliquant des modifications et faisant évoluer l'état du groupe. |
| Welcome | Message permettant à un nouveau membre d'initialiser son état MLS. |
| Ciphertext | Données chiffrées. |
| Plaintext | Données non chiffrées. |
| Archive | Ensemble de données historiques protégées indépendamment des sessions MLS. |
| KeyStore | Composant chargé de conserver et de protéger les clés. |
| StateStore | Composant chargé de conserver les états cryptographiques. |
| Authentication Service | Service chargé d'établir et de vérifier les associations entre identités et clés publiques. |
| Delivery Service | Service chargé de coordonner la distribution des messages MLS. |

---

# 4. Principes fondamentaux

## 4.1. Chiffrement de bout en bout

Les données doivent être chiffrées avant de quitter l'appareil expéditeur.

Elles ne doivent pouvoir être déchiffrées que par les appareils disposant des secrets cryptographiques et des autorisations correspondantes.

Le serveur ne doit jamais recevoir :

- Les données applicatives en clair.
- Les clés privées des appareils.
- Les secrets de groupe MLS.
- Les clés de chiffrement des messages.
- Les clés de chiffrement des fichiers en clair.
- Les clés de récupération en clair.

Les éventuelles clés propres au serveur, utilisées pour signer des preuves ou authentifier ses services, doivent être distinctes des secrets permettant de déchiffrer les données des utilisateurs.

## 4.2. Indépendance technique

Les bibliothèques doivent être indépendantes :

- Des frameworks front-end.
- Des frameworks back-end.
- Des bases de données.
- Des protocoles de transport.
- Des fournisseurs cloud.
- Des structures métier des applications.
- Des interfaces utilisateur.

Elles doivent pouvoir être intégrées dans une application existante sans imposer une architecture applicative particulière.

## 4.3. Architecture hexagonale

La logique cryptographique doit être isolée des détails techniques.

Les interactions avec les environnements externes doivent passer par des ports et des adaptateurs.

Cela concerne notamment :

- La persistance des clés.
- La persistance des états MLS.
- Les fournisseurs cryptographiques.
- Le stockage des KeyPackages.
- La vérification des identités.
- Le stockage des informations de groupe.
- La gestion du temps.
- La coordination des opérations concurrentes.

## 4.4. Utilisation de standards existants

Le projet ne doit pas inventer de nouveau protocole cryptographique pour les communications.

Les standards existants doivent être privilégiés.

Les primitives cryptographiques ne doivent pas être réimplémentées manuellement lorsqu'une implémentation éprouvée et compatible existe.

Toute extension propriétaire doit être explicitement documentée, versionnée, testée et soumise à une analyse de sécurité.

## 4.5. Sécurité par défaut

Les bibliothèques doivent adopter des comportements sécurisés par défaut.

Une opération cryptographique invalide doit échouer explicitement.

Il ne doit exister aucun mécanisme de repli silencieux vers :

- Un algorithme moins sécurisé.
- Une communication non chiffrée.
- Une clé non vérifiée.
- Un générateur aléatoire non cryptographique.
- Une version incompatible du protocole.

---

# 5. Modèle de menace

## 5.1. Menaces prises en compte

L'infrastructure doit être conçue pour résister notamment aux situations suivantes :

- Interception des communications réseau.
- Compromission de la base de données du serveur.
- Accès non autorisé aux fichiers stockés.
- Modification des messages chiffrés.
- Substitution de clés publiques.
- Réutilisation de messages précédemment transmis.
- Réutilisation abusive de KeyPackages.
- Introduction non autorisée d'un appareil.
- Compromission temporaire d'un état cryptographique.
- Vol ou perte d'un appareil.
- Tentative d'accès aux futurs messages après révocation.
- Modification ou désorganisation des messages de contrôle MLS.
- Tentative de restauration d'un ancien état cryptographique.

## 5.2. Modèle de confiance

Le serveur est considéré comme potentiellement compromis ou malveillant.

Il peut stocker et distribuer les données, mais il ne doit pas être considéré comme une autorité disposant automatiquement du droit de les déchiffrer.

La confiance accordée au service d'authentification des identités doit être explicitement définie.

La vérification des identités et des appareils doit empêcher, ou permettre de détecter, l'introduction silencieuse de clés non autorisées.

## 5.3. Limites des garanties

Le chiffrement de bout en bout ne protège pas contre toutes les menaces.

Il ne garantit pas la confidentialité lorsque :

- Un appareil autorisé est activement compromis.
- Un participant autorisé divulgue volontairement des données.
- Une application cliente malveillante accède aux données après déchiffrement.
- Une clé de récupération est compromise.
- Un attaquant contrôle le code JavaScript exécuté sur l'appareil.

Le protocole ne garantit pas non plus la disponibilité des communications face à un serveur qui refuse de distribuer les messages.

Les métadonnées telles que les horaires, les volumes de données et certaines informations de routage peuvent rester visibles.

La révocation d'un appareil ne permet pas d'effacer les données qu'il a précédemment obtenues.

---

# 6. Technologies cryptographiques

## 6.1. Protocole principal

Le projet doit utiliser Messaging Layer Security (MLS), défini par la RFC 9420.

MLS doit être utilisé pour les conversations individuelles et les conversations collectives.

Une conversation entre deux utilisateurs est considérée comme un groupe cryptographique contenant les appareils autorisés de ces deux utilisateurs.

Cette approche permet de maintenir un moteur cryptographique unique.

## 6.2. Justification du choix de MLS

MLS répond aux exigences suivantes :

- Communications asynchrones.
- Établissement de secrets lorsque certains membres sont hors ligne.
- Gestion des groupes.
- Gestion de plusieurs appareils par utilisateur.
- Ajout et retrait de membres.
- Renouvellement des secrets.
- Forward Secrecy.
- Post-Compromise Security.
- Gestion efficace des changements de composition des groupes.

Les garanties de Forward Secrecy et de Post-Compromise Security dépendent du respect des conditions du protocole, notamment du renouvellement et de l'effacement des secrets.

## 6.3. Suite cryptographique initiale

La première suite cryptographique envisagée est :

`MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`

Elle repose sur les primitives suivantes :

| Technologie | Responsabilité |
|---|---|
| X25519 | Établissement de secrets cryptographiques. |
| Ed25519 | Signature et authentification cryptographique. |
| SHA-256 | Hachage cryptographique. |
| HMAC-SHA-256 | Authentification symétrique. |
| HKDF-SHA-256 | Dérivation des secrets. |
| AES-128-GCM | Chiffrement authentifié dans MLS. |
| HPKE | Protection des secrets destinés aux membres. |
| TreeKEM | Gestion et renouvellement des secrets du groupe. |
| Secret Tree | Dérivation des clés de message. |

La suite doit être implémentée conformément à la RFC 9420.

Aucune primitive ne doit être remplacée arbitrairement à l'intérieur d'une suite standardisée.

## 6.4. Chiffrement complémentaire

| Technologie | Utilisation |
|---|---|
| AES-256-GCM | Chiffrement des fichiers, archives et données externes à MLS. |
| CSPRNG | Génération des clés et valeurs aléatoires sécurisées. |
| Argon2id | Dérivation de clés depuis un mot de passe de récupération, si nécessaire. |
| Envelope Encryption | Chiffrement des fichiers et données volumineuses. |
| Key Transparency | Vérification de la cohérence des identités et des appareils. |

## 6.5. Cryptographie post-quantique

La première version ne doit pas prétendre offrir une protection post-quantique complète.

Les suites MLS classiques ne fournissent pas cette garantie.

L'architecture doit néanmoins permettre l'intégration future de suites cryptographiques post-quantiques standardisées et éprouvées.

Les technologies à surveiller sont notamment :

- ML-KEM.
- ML-DSA.
- Les extensions post-quantiques de MLS.
- Les suites HPKE hybrides compatibles.

Aucune extension post-quantique expérimentale ne doit être intégrée silencieusement dans une suite classique.

## 6.6. Technologies non retenues pour le moteur principal

Les technologies suivantes ont été étudiées, mais ne sont pas nécessaires dans l'architecture MLS retenue :

- X3DH.
- PQXDH.
- XEdDSA.
- VXEdDSA.
- Double Ratchet.
- Sesame.
- Sender Keys.

Elles ne doivent pas être ajoutées sans justification architecturale précise.

---

# 7. Architecture générale

## 7.1. Répartition des responsabilités

Le package client contient le moteur cryptographique.

Le package serveur contient les mécanismes de coordination nécessaires à son fonctionnement.

Flux général :

    Application cliente A
            |
      e2ee-client
            |
      Données chiffrées
            |
      Application serveur
            |
      e2ee-server
            |
      Données chiffrées
            |
      e2ee-client
            |
    Application cliente B

Le transport des données entre ces composants est assuré par l'application intégratrice.

## 7.2. Communication entre les packages

Les deux packages doivent échanger des structures de données documentées et versionnées.

Ces structures comprennent notamment :

- Les identités publiques.
- Les informations publiques des appareils.
- Les KeyPackages.
- Les Proposals.
- Les Commits.
- Les Welcomes.
- Les messages MLS chiffrés.
- Les informations de synchronisation.
- Les preuves de transparence.
- Les enveloppes de données chiffrées.

Les structures MLS doivent respecter les formats binaires définis par le protocole.

JSON peut être utilisé comme enveloppe applicative, mais ne doit pas remplacer arbitrairement la sérialisation cryptographique standardisée.

---

# 8. Package client

## 8.1. Identification

Nom provisoire : `@opensya/e2ee-client`

Le package client est responsable de toutes les opérations nécessitant l'accès aux secrets cryptographiques des participants.

## 8.2. Responsabilités

Le package doit permettre :

- La génération des identités cryptographiques.
- La génération des clés privées et publiques.
- La génération des KeyPackages.
- La vérification des identités distantes.
- La vérification des KeyPackages.
- La création des groupes MLS.
- L'intégration dans des groupes existants.
- L'ajout et le retrait de membres.
- Le renouvellement des secrets.
- Le chiffrement et le déchiffrement des données.
- La génération et le traitement des messages MLS.
- La persistance des états cryptographiques.
- La protection des secrets locaux.
- Le chiffrement des fichiers.
- Le chiffrement des archives.
- La synchronisation cryptographique entre appareils.
- La vérification des preuves de transparence.

## 8.3. Modules internes

| Module | Responsabilité |
|---|---|
| `crypto` | Accès aux fournisseurs cryptographiques. |
| `identity` | Gestion des identités cryptographiques. |
| `credential` | Gestion et vérification des Credentials. |
| `device` | Gestion cryptographique des appareils. |
| `key-package` | Génération et validation des KeyPackages. |
| `hpke` | Intégration du chiffrement hybride. |
| `mls` | Moteur du protocole MLS. |
| `group` | Interface de gestion des groupes cryptographiques. |
| `envelope` | Chiffrement des données externes à MLS. |
| `archive` | Chiffrement et récupération des archives. |
| `keystore` | Protection et gestion des clés. |
| `state` | Gestion des états cryptographiques persistés. |
| `transparency` | Vérification des preuves de transparence. |
| `ports` | Contrats d'intégration externes. |

Ce découpage représente des modules internes et non des packages npm publics supplémentaires.

## 8.4. API publique attendue

L'API doit exposer des opérations permettant au minimum de :

- Initialiser un client.
- Créer une identité.
- Restaurer une identité existante.
- Générer des KeyPackages.
- Créer un groupe.
- Rejoindre un groupe.
- Charger un groupe existant.
- Ajouter des membres.
- Retirer des membres.
- Renouveler les secrets.
- Chiffrer des données.
- Déchiffrer des données.
- Traiter un message de contrôle MLS.
- Chiffrer un fichier.
- Déchiffrer un fichier.
- Exporter une archive chiffrée.
- Importer une archive chiffrée.

Exemple conceptuel d'utilisation :

```typescript
import { createClient } from "@opensya/e2ee-client";

const client = await createClient({
  cryptoProvider,
  keyStore,
  stateStore,
  credentialVerifier,
});

const identity = await client.createIdentity({
  userId: "user-001",
  deviceId: "device-001",
});

const keyPackages = await client.generateKeyPackages({
  count: 20,
});

const group = await client.createGroup();

const { commit, welcome } = await group.addMembers([
  recipientKeyPackage,
]);

const encrypted = await group.encrypt(
  new TextEncoder().encode("Hello"),
);

const decrypted = await group.decrypt(receivedMessage);
```

Cet exemple définit l'expérience développeur recherchée.

Il ne représente pas encore un contrat TypeScript définitif. L'API réelle doit notamment gérer les transactions d'état, la confirmation des commits et les erreurs de concurrence.

---

# 9. Package serveur

## 9.1. Identification

Nom provisoire : `@opensya/e2ee-server`

Le package serveur est responsable de la coordination des opérations cryptographiques ne nécessitant pas l'accès aux secrets des participants.

## 9.2. Responsabilités

Le package doit permettre :

- L'enregistrement des identités publiques.
- L'enregistrement des appareils.
- La gestion des appareils autorisés.
- La publication des KeyPackages.
- La réservation et la consommation des KeyPackages.
- La gestion de leur expiration.
- La coordination des changements de groupe.
- La coordination des epochs.
- La prévention des conflits entre commits.
- La coordination de la distribution ordonnée des messages MLS.
- La fourniture des informations nécessaires au rattrapage des appareils hors ligne.
- La publication des informations et preuves de transparence.

## 9.3. Modules internes

| Module | Responsabilité |
|---|---|
| `identity` | Registre des identités publiques. |
| `device` | Registre des appareils. |
| `credential` | Coordination des informations d'authentification cryptographique. |
| `key-package` | Gestion du cycle de vie des KeyPackages. |
| `group` | Coordination des groupes. |
| `epoch` | Gestion des versions et des conflits. |
| `delivery` | Contrats de distribution des données MLS. |
| `transparency` | Publication des preuves de cohérence. |
| `ports` | Contrats de persistance et d'intégration. |

## 9.4. API publique attendue

Le package doit exposer des opérations permettant au minimum de :

- Enregistrer une identité publique.
- Enregistrer un appareil autorisé.
- Révoquer un appareil.
- Consulter les appareils autorisés.
- Publier des KeyPackages.
- Réserver atomiquement un KeyPackage.
- Consulter le stock de KeyPackages disponibles.
- Supprimer les KeyPackages expirés.
- Enregistrer les informations de coordination d'un groupe.
- Soumettre un commit à la coordination du groupe.
- Récupérer les informations nécessaires à la synchronisation.

Exemple conceptuel :

```typescript
import { createServer } from "@opensya/e2ee-server";

const server = createServer({
  identityStore,
  deviceStore,
  keyPackageStore,
  groupStore,
});

await server.registerIdentity(publicIdentity);

await server.registerDevice(publicDevice);

await server.publishKeyPackages(keyPackages);

const keyPackage = await server.claimKeyPackage({
  deviceId: "device-002",
});

await server.submitCommit({
  groupId,
  expectedEpoch,
  commit,
});
```

Le serveur ne doit pas prétendre valider cryptographiquement les éléments d'un commit dont la vérification nécessite des secrets MLS.

La validation cryptographique finale appartient aux clients.

L'authentification de l'appelant et l'autorisation métier des opérations restent sous la responsabilité de l'application intégratrice.

---

# 10. Gestion des identités et des appareils

## 10.1. Séparation des identités

L'identité métier d'un utilisateur doit être distinguée de son identité cryptographique.

Un utilisateur peut posséder plusieurs appareils.

Chaque appareil doit posséder ses propres clés privées et son propre état cryptographique.

Exemple :

    User Alice
      ├── Device A1 — Smartphone
      ├── Device A2 — Computer
      └── Device A3 — Tablet

    User Bob
      ├── Device B1 — Smartphone
      └── Device B2 — Computer

Chaque appareil constitue un membre cryptographique indépendant.

## 10.2. Génération des clés

Les clés privées doivent être générées sur l'appareil qui les utilisera.

Le serveur ne doit pas générer les clés privées des utilisateurs.

Les clés doivent être générées à partir d'un générateur aléatoire cryptographiquement sécurisé.

Les différentes utilisations des clés doivent être séparées conformément aux standards employés.

## 10.3. Autorisation d'un nouvel appareil

L'ajout d'un appareil doit nécessiter une autorisation cryptographique vérifiable.

Le processus recommandé est le suivant :

1. Le nouvel appareil génère ses clés.
2. Il produit une demande d'autorisation.
3. Un appareil déjà approuvé vérifie la demande.
4. L'appareil approuvé signe ou autorise cryptographiquement l'association.
5. Le serveur enregistre les informations publiques.
6. Les autres appareils peuvent vérifier cette autorisation.
7. Le nouvel appareil publie ses KeyPackages.
8. Il peut être intégré dans les groupes autorisés.

Le transfert de la demande peut utiliser un QR code, une communication locale ou tout autre canal approprié.

La bibliothèque ne doit pas imposer de mécanisme d'interface utilisateur.

La procédure exacte d'autorisation, le format signé, la protection contre le rejeu et la récupération lorsqu'aucun appareil approuvé n'est disponible doivent faire l'objet d'une spécification de sécurité dédiée.

## 10.4. Révocation d'un appareil

La révocation doit entraîner :

- La modification de son statut dans le registre.
- L'invalidation de ses KeyPackages non consommés.
- Son exclusion des groupes concernés.
- Le renouvellement des secrets de ces groupes.
- L'arrêt de la distribution des futures données à cet appareil.

La révocation dans le registre serveur ne suffit pas à garantir l'exclusion cryptographique.

Un membre autorisé doit produire un changement MLS valide excluant l'appareil.

La protection des futurs messages commence après l'application du changement cryptographique correspondant.

L'application doit disposer d'un moyen de suivre les révocations encore en attente.

---

# 11. Établissement asynchrone des secrets

## 11.1. Exigence fondamentale

Les participants ne doivent pas être obligés d'être connectés simultanément pour établir une conversation sécurisée.

Un appareil connecté doit pouvoir créer une conversation et chiffrer des données à destination d'appareils hors ligne, lorsque les informations cryptographiques publiques nécessaires sont disponibles.

Cette exigence est prioritaire.

## 11.2. Utilisation des KeyPackages

Chaque appareil doit générer des KeyPackages à l'avance.

Les KeyPackages publics sont transmis au serveur.

Les clés privées correspondantes restent sur l'appareil.

Lorsqu'un participant souhaite intégrer un appareil dans un groupe, il récupère un KeyPackage disponible et vérifie son authenticité, sa validité et sa compatibilité.

MLS et HPKE permettent ensuite de protéger les secrets nécessaires à l'intégration de cet appareil.

## 11.3. Cycle de vie des KeyPackages

Les états applicatifs suivants doivent être pris en charge :

| État | Description |
|---|---|
| `available` | KeyPackage disponible. |
| `reserved` | KeyPackage réservé pour une opération. |
| `consumed` | KeyPackage utilisé ou distribué de manière irréversible. |
| `expired` | Durée de validité dépassée. |
| `revoked` | KeyPackage invalidé. |

La réservation doit être atomique.

Un KeyPackage destiné à un usage unique ne doit pas être redistribué après avoir été exposé à un demandeur susceptible de l'utiliser.

Une réservation expirée ne doit donc pas automatiquement entraîner sa remise à disposition.

## 11.4. Gestion des réserves

Chaque appareil doit maintenir une réserve configurable de KeyPackages.

Configuration initiale proposée :

| Paramètre | Valeur indicative |
|---|---|
| Taille de la réserve | 20 |
| Seuil de renouvellement | 5 |
| Durée de validité | Configurable |
| Usage | Unique par défaut |

Ces valeurs sont des paramètres opérationnels et non des exigences imposées par MLS.

Le client doit pouvoir connaître le nombre de KeyPackages disponibles et générer de nouveaux KeyPackages lorsque cela est nécessaire.

Les clés privées des KeyPackages déjà utilisés doivent être conservées jusqu'au traitement valide du Welcome correspondant, puis supprimées conformément au protocole.

## 11.5. Épuisement des KeyPackages

Lorsque la réserve de KeyPackages valides d'un appareil est épuisée :

- La création de nouveaux groupes impliquant cet appareil peut être bloquée.
- Son ajout à de nouveaux groupes peut être bloqué.
- Les conversations déjà établies doivent continuer à fonctionner.

Le package doit retourner une erreur explicite.

Il ne doit pas générer de clés privées à la place de l'appareil ni réutiliser silencieusement des KeyPackages consommés.

---

# 12. Gestion des groupes cryptographiques

## 12.1. Modèle unique

Toutes les conversations doivent utiliser le même modèle cryptographique.

Une conversation individuelle et une conversation collective sont toutes les deux représentées par un groupe MLS.

La bibliothèque ne doit pas distinguer les conversations selon leur signification métier.

## 12.2. Composition des groupes

Un groupe contient des appareils cryptographiques et non directement des utilisateurs métier.

Exemple :

    Group
      ├── Alice / Smartphone
      ├── Alice / Computer
      ├── Bob / Smartphone
      └── Bob / Computer

Un message chiffré pour ce groupe doit pouvoir être déchiffré par les appareils autorisés disposant de l'état MLS correspondant.

## 12.3. Création d'un groupe

Le client doit pouvoir :

1. Générer un identifiant de groupe conforme aux contraintes MLS.
2. Initialiser son état cryptographique.
3. Récupérer les KeyPackages des appareils destinataires.
4. Vérifier les KeyPackages et les identités associées.
5. Préparer les opérations d'ajout.
6. Générer un Commit.
7. Générer les Welcomes nécessaires.
8. Faire accepter le Commit par le mécanisme de coordination.
9. Appliquer et persister le nouvel état.
10. Chiffrer les données destinées au groupe.

Les destinataires peuvent être hors ligne.

## 12.4. Ajout d'un membre

L'ajout doit respecter les mécanismes MLS :

- Add Proposal.
- Commit.
- Welcome.
- Mise à jour du Ratchet Tree.
- Évolution de l'epoch.
- Dérivation des nouveaux secrets.

Un nouveau membre ne doit pas automatiquement recevoir les secrets des epochs antérieures.

L'accès à l'historique doit être géré séparément.

## 12.5. Retrait d'un membre

Le retrait doit respecter les mécanismes MLS :

- Remove Proposal.
- Commit.
- Mise à jour du Ratchet Tree.
- Évolution de l'epoch.
- Dérivation de nouveaux secrets.

Le membre retiré ne doit plus pouvoir déchiffrer les données protégées par les nouveaux secrets, sous réserve que le protocole soit correctement exécuté.

## 12.6. Renouvellement des secrets

Les membres doivent pouvoir renouveler leurs secrets même lorsque d'autres membres sont déconnectés.

Le renouvellement doit utiliser les mécanismes Update et Commit prévus par MLS.

La politique de renouvellement doit être configurable.

Le renouvellement doit notamment intervenir lors :

- Des changements de membres.
- Des révocations d'appareils.
- Des mises à jour cryptographiques périodiques.
- Des opérations de rétablissement de sécurité après compromission.

---

# 13. Chiffrement et déchiffrement des données

## 13.1. Format des données

Le moteur cryptographique doit manipuler des données binaires.

Le type principal utilisé dans l'API JavaScript doit être `Uint8Array`.

La sérialisation des objets métier appartient à l'application.

Les bibliothèques ne doivent pas supposer que les données représentent des messages textuels.

## 13.2. Chiffrement

Le client doit utiliser l'état MLS du groupe pour protéger les données.

Chaque opération doit respecter :

- La suite cryptographique du groupe.
- L'epoch courant.
- La dérivation des clés de message.
- Les règles de génération des nonces.
- Les mécanismes d'authentification.
- Les contraintes de sérialisation du protocole.

Les clés et nonces doivent être gérés automatiquement par le moteur.

## 13.3. Déchiffrement

Le client doit vérifier les éléments cryptographiques du message avant de restituer les données en clair.

Les données doivent être rejetées en cas :

- D'échec d'authentification.
- De format invalide.
- De groupe incompatible.
- D'état cryptographique incompatible.
- De rejeu détecté.
- De signature invalide.
- De dépassement des limites de sécurité.

Aucune donnée partiellement authentifiée ne doit être retournée à l'application.

---

# 14. Gestion des communications asynchrones

## 14.1. Déconnexion des membres

Un membre peut rester hors ligne pendant que les autres membres :

- Envoient des données.
- Ajoutent des membres.
- Retirent des membres.
- Renouvellent les secrets.
- Font évoluer les epochs.

La présence simultanée de tous les membres ne doit pas être requise.

## 14.2. Reconnexion

Lorsqu'un appareil se reconnecte, il doit pouvoir récupérer les informations cryptographiques nécessaires à la mise à jour de son état.

Il doit traiter les changements MLS dans l'ordre approprié.

Exemple :

    État local : Epoch 4

    Changements reçus :
      Commit 4 → 5
      Commit 5 → 6
      Commit 6 → 7

    État final : Epoch 7

Les données applicatives doivent être traitées avec les états et secrets appropriés.

## 14.3. Messages reçus dans le désordre

Le moteur doit prendre en charge les mécanismes MLS permettant de traiter des messages applicatifs reçus dans le désordre.

Les clés intermédiaires éventuellement conservées doivent être soumises à des limites :

- Nombre maximal de générations ignorées.
- Durée maximale de conservation.
- Nombre maximal de messages en attente.
- Taille maximale des données en attente.

Les valeurs doivent être configurables et documentées.

## 14.4. Perte de synchronisation

Si un appareil ne dispose plus des informations nécessaires pour reconstruire son état, le moteur doit retourner une erreur de resynchronisation.

La récupération peut nécessiter une réintégration dans le groupe à l'aide d'un nouveau KeyPackage.

Le moteur ne doit pas contourner les vérifications cryptographiques pour rétablir une session.

---

# 15. Coordination des epochs et concurrence

## 15.1. Problématique

Plusieurs membres peuvent proposer simultanément des changements à partir du même epoch.

Ces opérations peuvent produire des commits concurrents.

Le système doit empêcher les divergences silencieuses d'état.

## 15.2. Responsabilités du serveur

Le serveur doit fournir un mécanisme de coordination permettant :

- D'identifier l'epoch attendu.
- De réserver ou d'accepter atomiquement une transition.
- De rejeter les transitions devenues obsolètes.
- De fournir les informations nécessaires au rattrapage.
- De détecter les conflits opérationnels.

Cette coordination ne remplace pas la validation cryptographique MLS.

## 15.3. Responsabilités du client

Le client doit :

- Vérifier les commits reçus.
- Conserver les états nécessaires aux opérations en attente.
- Appliquer uniquement les transitions acceptées et valides.
- Abandonner les changements concurrents devenus obsolètes.
- Recalculer les opérations lorsque cela est nécessaire.
- Persister les nouveaux états de manière atomique.

## 15.4. Serveur malveillant

Un serveur malveillant peut tenter de présenter des historiques de groupe différents à plusieurs participants.

La bibliothèque doit documenter les garanties réelles de détection de ces divergences.

Des mécanismes de vérification de cohérence, de comparaison d'états ou de transparence doivent être étudiés.

Une simple vérification de numéro d'epoch côté serveur ne constitue pas une protection cryptographique complète contre ces attaques.

---

# 16. Chiffrement des fichiers

## 16.1. Principe

Les fichiers volumineux ne doivent pas nécessairement être intégrés directement dans les messages MLS.

Le projet doit utiliser une approche de chiffrement par enveloppe.

Chaque fichier doit disposer d'une clé de chiffrement aléatoire indépendante.

## 16.2. Processus de chiffrement

1. Générer une clé de fichier sécurisée.
2. Chiffrer le contenu avec un mécanisme AEAD.
3. Produire les informations nécessaires au déchiffrement.
4. Protéger la clé et les métadonnées confidentielles via MLS.
5. Retourner le fichier chiffré et son descripteur.

Le stockage du fichier chiffré appartient à l'application.

## 16.3. Processus de déchiffrement

1. Récupérer le descripteur protégé via MLS.
2. Déchiffrer et vérifier le descripteur.
3. Récupérer le fichier chiffré.
4. Vérifier son association avec le descripteur.
5. Déchiffrer et authentifier le contenu.

## 16.4. Données volumineuses

Les fichiers volumineux doivent pouvoir être traités par flux ou segments.

Le mécanisme retenu doit garantir :

- L'unicité des nonces.
- L'authentification de chaque segment.
- L'intégrité de l'ordre des segments.
- La détection des segments manquants.
- La détection des troncatures.
- La protection contre la substitution de segments entre fichiers.
- L'authentification des métadonnées nécessaires.

Un format de chiffrement segmenté éprouvé doit être privilégié.

La simple application indépendante d'AES-GCM à plusieurs segments ne suffit pas à définir un format sécurisé.

## 16.5. API attendue

Le client doit fournir des opérations équivalentes à :

```typescript
const encryptedFile = await client.encryptFile(file);

const encryptedDescriptor = await group.encrypt(
  encryptedFile.descriptor,
);

const descriptor = await group.decrypt(
  encryptedDescriptor,
);

const decryptedFile = await client.decryptFile({
  ciphertext: receivedFile,
  descriptor,
});
```

L'API définitive devra permettre le traitement en flux sans imposer le chargement intégral des fichiers en mémoire.

---

# 17. Synchronisation de l'historique

## 17.1. Séparation des responsabilités

La synchronisation de l'historique doit être indépendante du renouvellement des secrets MLS.

Les anciennes clés de session MLS ne doivent pas être conservées indéfiniment dans le seul objectif de permettre la consultation de l'historique.

Le projet doit distinguer :

- Les secrets de communication.
- Les clés de stockage local.
- Les clés d'archives.
- Les clés de récupération.

## 17.2. Transfert entre appareils

Un appareil approuvé doit pouvoir transférer des données historiques à un nouvel appareil autorisé.

Le transfert doit être protégé par un canal cryptographique authentifié.

Le processus doit permettre de vérifier :

- L'identité de l'appareil source.
- L'identité de l'appareil destinataire.
- L'autorisation du transfert.
- L'intégrité des données transférées.
- Le périmètre des données autorisées.

## 17.3. Archives chiffrées

Le client doit pouvoir produire des archives chiffrées indépendantes des états MLS.

Une archive doit disposer de secrets dédiés.

Elle doit pouvoir être stockée sur un serveur sans que celui-ci puisse accéder à son contenu.

Les archives doivent être authentifiées et versionnées.

La compromission d'une clé d'archive peut exposer les données protégées par cette clé. Cette limite doit être explicitement documentée.

## 17.4. Politique d'accès à l'historique

L'application doit pouvoir déterminer quelles données historiques peuvent être transmises à un nouvel appareil.

Les comportements suivants doivent être possibles :

- Aucun accès à l'historique.
- Accès à une période déterminée.
- Accès à une sélection de données.
- Accès à l'intégralité de l'historique autorisé.

Un nouveau participant à une conversation ne doit pas automatiquement bénéficier des mêmes droits historiques qu'un nouvel appareil appartenant à un participant existant.

---

# 18. Sauvegarde et récupération

## 18.1. Objectif

Permettre la récupération des données autorisées lorsqu'un utilisateur perd ses appareils.

La récupération ne doit pas introduire un accès implicite du serveur aux données en clair.

## 18.2. Clés de récupération

Le mécanisme doit privilégier une clé de récupération générée aléatoirement avec une entropie suffisante.

Une protection par mot de passe peut être proposée en complément.

Dans ce cas, une fonction de dérivation adaptée aux mots de passe, telle qu'Argon2id, doit être utilisée avec des paramètres documentés et adaptés aux capacités des appareils.

## 18.3. Récupération des états MLS

Les états MLS actifs ne doivent pas être restaurés naïvement depuis une ancienne sauvegarde.

La restauration d'un ancien état peut provoquer :

- La réutilisation de clés.
- La réutilisation de nonces.
- Des divergences d'epochs.
- La réintroduction de secrets précédemment supprimés.

La récupération doit privilégier la création ou la réautorisation d'un appareil et sa réintégration cryptographique dans les groupes.

Les archives historiques doivent être restaurées séparément.

## 18.4. Récupération d'entreprise

La première architecture ne doit pas introduire de clé maîtresse permettant à l'entreprise de déchiffrer toutes les communications.

Une éventuelle récupération administrateur devra faire l'objet d'une spécification distincte et d'une modification explicite du modèle de confiance.

---

# 19. Gestion et persistance des secrets

## 19.1. KeyStore

Le package client doit définir un contrat permettant de stocker, récupérer et supprimer les clés cryptographiques.

Il doit prendre en charge, lorsque l'environnement le permet, les clés non exportables.

Les adaptateurs doivent pouvoir exploiter :

- IndexedDB.
- Les mécanismes de stockage sécurisé du système.
- Les fournisseurs cryptographiques natifs.
- Les mécanismes matériels de protection des clés.
- Les stockages injectés par l'application.

Les garanties de sécurité propres à chaque adaptateur doivent être documentées.

IndexedDB ne constitue pas à lui seul un coffre-fort matériel sécurisé.

## 19.2. StateStore

Le StateStore doit conserver les états cryptographiques nécessaires au fonctionnement de MLS.

Il doit fournir des garanties adaptées concernant :

- La persistance atomique.
- La gestion de la concurrence.
- Le contrôle des versions.
- La suppression des anciens secrets.
- La détection des conflits.
- La récupération après interruption.
- La prévention ou la détection des restaurations obsolètes.

## 19.3. Atomicité des opérations

Une opération de chiffrement ne doit pas exposer un message produit à l'application avant que l'évolution correspondante de l'état cryptographique ait été persistée de manière sûre.

Le traitement des messages reçus doit également respecter les contraintes de persistance et de protection contre le rejeu.

Une interruption de l'application ne doit pas entraîner la réutilisation silencieuse d'un état cryptographique déjà consommé.

## 19.4. Effacement des secrets

Les secrets devenus inutiles doivent être supprimés conformément aux exigences du protocole.

Les limites de l'effacement sécurisé en JavaScript, notamment celles liées au garbage collector et aux copies mémoire, doivent être documentées.

Le projet ne doit pas promettre un effacement physique garanti de toutes les copies mémoire lorsque l'environnement ne le permet pas.

---

# 20. Vérification des identités et Key Transparency

## 20.1. Problématique

Le chiffrement des données ne suffit pas si un serveur peut remplacer silencieusement les clés publiques des destinataires.

L'infrastructure doit fournir un mécanisme permettant de vérifier l'association entre :

- Un utilisateur.
- Ses appareils autorisés.
- Leurs identités cryptographiques.
- Leurs clés publiques.
- Leurs KeyPackages.

## 20.2. Vérification des Credentials

Le package client doit exposer un contrat de vérification des Credentials.

L'application doit pouvoir intégrer son propre système d'identité, à condition de respecter les exigences de sécurité documentées.

Une signature valide ne doit pas être considérée comme une preuve suffisante de l'identité métier du signataire.

## 20.3. Transparence des clés

Le projet doit prévoir un mécanisme de Key Transparency permettant de vérifier la cohérence des informations publiques.

Ce mécanisme doit notamment permettre :

- La vérification des associations entre identités et clés.
- La détection des modifications non autorisées.
- La vérification de la cohérence des listes d'appareils.
- La détection de certaines présentations contradictoires du registre.

Une implémentation complète devra s'appuyer sur un protocole éprouvé et préciser ses mécanismes de preuves, de cohérence, de vérification et d'audit.

Une simple base de données contenant les clés publiques ne constitue pas un système de Key Transparency.

## 20.4. Exigence de livraison

Une première preuve de concept peut utiliser un fournisseur de confiance explicite et une vérification manuelle des identités.

En revanche, une version revendiquant une protection contre la substitution silencieuse des clés par un serveur malveillant doit fournir et valider les mécanismes correspondants.

---

# 21. Compatibilité JavaScript

## 21.1. Environnements cibles

| Environnement | Priorité |
|---|---|
| Navigateurs modernes | Principale |
| Node.js | Principale |
| Bun | Secondaire |
| Deno | Secondaire |
| Electron | Secondaire |
| Cloudflare Workers | Secondaire |
| React Native | Via adaptateur spécifique |

La compatibilité doit être démontrée par des tests.

Elle ne doit pas être déclarée uniquement sur la base de la présence théorique d'une API cryptographique.

## 21.2. Fournisseurs cryptographiques

Web Crypto API doit être privilégiée lorsque les primitives nécessaires sont disponibles.

Le projet peut intégrer des fournisseurs complémentaires :

- WebAssembly.
- Bibliothèques cryptographiques auditées.
- Fournisseurs natifs.
- Adaptateurs spécifiques à certains runtimes.

Le fournisseur doit exposer ses capacités.

Le moteur doit refuser son initialisation lorsqu'une primitive indispensable est indisponible.

## 21.3. Contraintes techniques

Le noyau client ne doit pas dépendre directement :

- Du DOM.
- De `window`.
- De `document`.
- De `localStorage`.
- De `node:fs`.
- De `Buffer`.
- D'un framework front-end.

Les particularités d'un runtime doivent être isolées dans des adaptateurs.

Les types binaires standards JavaScript doivent être privilégiés.

---

# 22. Contrats d'intégration

Les bibliothèques doivent définir des interfaces TypeScript explicites pour les dépendances externes.

## 22.1. Ports client

| Port | Responsabilité |
|---|---|
| `CryptoProvider` | Fourniture des opérations cryptographiques. |
| `KeyStore` | Persistance et protection des clés. |
| `StateStore` | Persistance transactionnelle des états MLS. |
| `CredentialVerifier` | Vérification des identités cryptographiques. |
| `DeviceAuthorizationVerifier` | Vérification des autorisations d'appareils. |
| `TransparencyVerifier` | Vérification des preuves de transparence. |
| `Clock` | Fourniture du temps pour les vérifications de validité. |

## 22.2. Ports serveur

| Port | Responsabilité |
|---|---|
| `IdentityStore` | Persistance des identités publiques. |
| `DeviceStore` | Persistance des appareils. |
| `KeyPackageStore` | Persistance et réservation atomique des KeyPackages. |
| `GroupStore` | Persistance des informations de coordination. |
| `CommitCoordinator` | Coordination atomique des transitions d'epoch. |
| `TransparencyStore` | Persistance des informations de transparence. |
| `Clock` | Gestion du temps et des expirations. |

## 22.3. Adaptateurs de référence

Le projet doit fournir au minimum :

- Un fournisseur cryptographique de référence.
- Un KeyStore en mémoire pour les tests.
- Un StateStore en mémoire pour les tests.
- Des stores serveur en mémoire pour les tests.
- Un exemple de persistance cliente durable.
- Un exemple de persistance serveur transactionnelle.

Les adaptateurs en mémoire ne doivent pas être présentés comme des solutions de persistance de production.

---

# 23. Gestion des erreurs

Les bibliothèques doivent exposer des erreurs typées et documentées.

| Erreur | Signification |
|---|---|
| `UnsupportedCipherSuiteError` | Suite cryptographique non prise en charge. |
| `CryptoProviderUnavailableError` | Fournisseur cryptographique incompatible. |
| `InvalidCredentialError` | Credential invalide. |
| `UntrustedIdentityError` | Identité non vérifiée ou non approuvée. |
| `InvalidKeyPackageError` | KeyPackage invalide. |
| `ExpiredKeyPackageError` | KeyPackage expiré. |
| `KeyPackageUnavailableError` | Aucun KeyPackage disponible. |
| `RevokedDeviceError` | Appareil révoqué. |
| `InvalidCommitError` | Commit invalide. |
| `EpochConflictError` | Conflit de transition d'epoch. |
| `InvalidWelcomeError` | Welcome invalide. |
| `DecryptionError` | Échec du déchiffrement authentifié. |
| `ReplayDetectedError` | Rejeu détecté. |
| `StateConflictError` | Conflit de persistance. |
| `ResynchronizationRequiredError` | Resynchronisation nécessaire. |
| `RecoveryError` | Échec de récupération. |

Les erreurs et journaux ne doivent jamais exposer de clés privées, de secrets cryptographiques ou de données applicatives en clair.

Les erreurs accessibles à des participants non fiables ne doivent pas constituer des oracles cryptographiques.

---

# 24. Organisation du code source

Le projet doit être organisé sous forme de monorepo TypeScript.

Structure indicative :

```text
e2ee/
├── packages/
│   ├── client/
│   │   ├── src/
│   │   │   ├── core/
│   │   │   │   ├── identity/
│   │   │   │   ├── credential/
│   │   │   │   ├── device/
│   │   │   │   ├── key-package/
│   │   │   │   ├── mls/
│   │   │   │   ├── group/
│   │   │   │   ├── envelope/
│   │   │   │   └── archive/
│   │   │   ├── crypto/
│   │   │   ├── ports/
│   │   │   ├── adapters/
│   │   │   ├── state/
│   │   │   ├── errors/
│   │   │   └── index.ts
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── server/
│   │   ├── src/
│   │   │   ├── core/
│   │   │   │   ├── identity/
│   │   │   │   ├── device/
│   │   │   │   ├── key-package/
│   │   │   │   ├── group/
│   │   │   │   ├── epoch/
│   │   │   │   ├── delivery/
│   │   │   │   └── transparency/
│   │   │   ├── ports/
│   │   │   ├── adapters/
│   │   │   ├── errors/
│   │   │   └── index.ts
│   │   ├── tests/
│   │   └── package.json
│   │
│   └── shared/
│       ├── src/
│       │   ├── types/
│       │   ├── encoding/
│       │   ├── protocol/
│       │   └── errors/
│       └── package.json
│
├── test-vectors/
│   ├── mls/
│   └── hpke/
├── integration-tests/
├── interoperability-tests/
├── security-tests/
├── benchmarks/
├── examples/
├── docs/
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.json
├── LICENSE
├── SECURITY.md
└── README.md
```

Le package `shared` doit rester interne au monorepo.

Son contenu nécessaire doit être intégré dans les distributions des deux packages publics afin de ne pas introduire une dépendance npm privée inaccessible.

---

# 25. Exigences de qualité logicielle

## 25.1. Langage

- TypeScript.
- Typage strict.
- Noms de variables, fonctions, classes et fichiers en anglais.
- Interfaces publiques documentées.
- Absence de `any` non justifié.
- Validation des données externes à l'exécution.

## 25.2. Architecture

Le code doit respecter :

- Les principes SOLID.
- La séparation des responsabilités.
- L'inversion des dépendances.
- La composition.
- L'encapsulation des secrets.
- La limitation des surfaces publiques.
- L'indépendance des modules métier et des adaptateurs.

Les états cryptographiques internes ne doivent pas pouvoir être modifiés arbitrairement par l'application intégratrice.

## 25.3. Distribution

Les packages doivent fournir :

- Des modules ESM.
- Des déclarations TypeScript.
- Des exports publics explicites.
- Une documentation d'installation.
- Une politique de versionnement sémantique.
- Une documentation des changements incompatibles.

La distribution CommonJS peut être proposée si elle est compatible avec les dépendances et les exigences du projet.

## 25.4. Dépendances

Les dépendances doivent être sélectionnées selon :

- Leur conformité aux standards.
- Leur historique de maintenance.
- Leur qualité d'implémentation.
- Leur audit de sécurité.
- Leur compatibilité multi-runtime.
- Leur licence.
- Leur capacité d'interopérabilité.

Le projet doit limiter les dépendances inutiles.

## 25.5. Documentation

Le code doit être lisible et maintenable.

Les commentaires doivent expliquer les décisions importantes, les contraintes cryptographiques et les invariants de sécurité.

Ils ne doivent pas se limiter à reformuler le code.

---

# 26. Stratégie de tests

## 26.1. Tests unitaires

Chaque module doit disposer de tests couvrant :

- Les opérations valides.
- Les paramètres invalides.
- Les erreurs attendues.
- Les cas limites.
- Les invariants de sécurité.

## 26.2. Vecteurs de test

Les implémentations doivent être vérifiées avec les vecteurs de test officiels ou reconnus des standards utilisés.

Cela concerne notamment :

- MLS.
- HPKE.
- HKDF.
- X25519.
- Ed25519.
- AES-GCM.

## 26.3. Tests d'intégration

Les deux packages doivent être testés ensemble à travers des scénarios représentatifs.

| Scénario | Résultat attendu |
|---|---|
| Deux appareils connectés | Communication sécurisée. |
| Destinataire hors ligne | Création asynchrone du groupe. |
| Expéditeur déconnecté après envoi | Déchiffrement possible à la reconnexion du destinataire. |
| Groupe de plusieurs membres | Déchiffrement par les membres autorisés. |
| Plusieurs appareils par utilisateur | Déchiffrement sur chaque appareil autorisé. |
| Ajout d'un appareil | Intégration cryptographique valide. |
| Révocation d'un appareil | Exclusion des futurs secrets après commit valide. |
| Membre hors ligne pendant plusieurs epochs | Rattrapage cryptographique. |
| Commits concurrents | Gestion explicite du conflit. |
| KeyPackages épuisés | Erreur explicite sans dégradation de sécurité. |
| Fichier volumineux | Chiffrement et déchiffrement par flux. |
| Transfert d'historique | Accès limité aux données autorisées. |
| Récupération après perte d'appareil | Réintégration et restauration sécurisées. |

## 26.4. Tests de sécurité

Les tests doivent couvrir notamment :

- La modification d'un ciphertext.
- La modification des métadonnées authentifiées.
- La substitution d'une identité.
- La substitution d'un KeyPackage.
- La réutilisation d'un KeyPackage.
- Le rejeu d'un message.
- Les messages malformés.
- Les signatures invalides.
- Les commits invalides.
- Les Welcomes invalides.
- Les conflits d'état.
- Les restaurations obsolètes.
- Les interruptions pendant une opération de persistance.
- Les accès après révocation.
- Les tentatives de déchiffrement par un serveur ne disposant que des données publiques et chiffrées.

## 26.5. Interopérabilité

Le moteur MLS doit être testé contre au moins une implémentation indépendante et compatible avec la RFC 9420.

Une communication réussie entre deux instances de notre propre bibliothèque ne constitue pas une preuve suffisante de conformité au standard.

## 26.6. Tests multi-runtime

Les environnements déclarés compatibles doivent exécuter une suite commune de tests.

## 26.7. Fuzzing

Les composants qui traitent des données externes doivent être soumis à des tests de fuzzing.

Cela concerne particulièrement :

- La désérialisation.
- Les messages MLS.
- Les KeyPackages.
- Les enveloppes de fichiers.
- Les archives.
- Les preuves de transparence.

---

# 27. Exigences de performance

Le projet doit mesurer :

- Le temps de génération des KeyPackages.
- Le temps de création d'un groupe.
- Le temps d'ajout d'un membre.
- Le temps de retrait d'un membre.
- Le temps de chiffrement.
- Le temps de déchiffrement.
- Le coût du renouvellement des secrets.
- La consommation mémoire.
- La taille des états cryptographiques.
- La taille des messages de contrôle.
- Le débit de chiffrement des fichiers.

Les benchmarks doivent couvrir plusieurs tailles de groupes, notamment :

- 2 appareils.
- 10 appareils.
- 100 appareils.
- 1 000 appareils.

Les objectifs chiffrés de performance devront être définis après les premiers benchmarks sur des environnements représentatifs.

Aucune optimisation ne doit compromettre les garanties cryptographiques.

---

# 28. Feuille de route d'implémentation

## Phase 1 — Validation technique

Objectifs :

- Étudier la RFC 9420.
- Étudier HPKE et la RFC 9180.
- Définir précisément le modèle de menace.
- Identifier les implémentations MLS existantes.
- Évaluer les fournisseurs cryptographiques.
- Vérifier les licences et la compatibilité des runtimes.
- Choisir entre intégration d'un moteur existant et développement d'une implémentation conforme.

Livrable : document de décision architecturale.

La réutilisation d'un moteur MLS éprouvé doit être privilégiée lorsqu'elle répond aux contraintes du projet.

## Phase 2 — Fondations techniques

Objectifs :

- Initialiser le monorepo.
- Configurer TypeScript.
- Configurer les tests.
- Configurer le lint et le formatage.
- Définir les ports.
- Définir les erreurs.
- Intégrer les fournisseurs cryptographiques.
- Définir les formats publics et leur versionnement.

Livrable : fondations techniques testées.

## Phase 3 — Identités et KeyPackages

Objectifs :

- Générer les identités cryptographiques.
- Gérer les Credentials.
- Générer les KeyPackages.
- Vérifier les KeyPackages.
- Implémenter les registres publics.
- Implémenter la réservation atomique.
- Implémenter les expirations.

Livrable : établissement asynchrone des informations cryptographiques.

## Phase 4 — Moteur MLS

Objectifs :

- Intégrer ou implémenter le moteur MLS.
- Créer les groupes.
- Traiter les Proposals.
- Traiter les Commits.
- Traiter les Welcomes.
- Gérer les epochs.
- Chiffrer et déchiffrer les données.
- Renouveler les secrets.

Livrable : communication E2EE individuelle et collective.

## Phase 5 — Persistance et communications asynchrones

Objectifs :

- Implémenter la persistance transactionnelle.
- Gérer les conflits d'epochs.
- Gérer les interruptions.
- Gérer les messages reçus dans le désordre.
- Gérer les reconnexions.
- Gérer la resynchronisation.

Livrable : moteur cryptographique utilisable dans des communications asynchrones.

## Phase 6 — Multi-appareils

Objectifs :

- Autoriser de nouveaux appareils.
- Vérifier les associations entre utilisateurs et appareils.
- Ajouter les appareils aux groupes.
- Révoquer les appareils.
- Renouveler les secrets concernés.

Livrable : gestion cryptographique multi-appareils.

## Phase 7 — Fichiers et données volumineuses

Objectifs :

- Implémenter le chiffrement par enveloppe.
- Intégrer un format de chiffrement segmenté éprouvé.
- Gérer les descripteurs chiffrés.
- Tester les flux de données volumineuses.

Livrable : chiffrement sécurisé des fichiers.

## Phase 8 — Historique et récupération

Objectifs :

- Définir les formats d'archives.
- Chiffrer les archives.
- Transférer l'historique entre appareils.
- Implémenter les clés de récupération.
- Implémenter la restauration des données autorisées.

Livrable : synchronisation et récupération sécurisées.

## Phase 9 — Transparence et vérification des identités

Objectifs :

- Sélectionner un mécanisme de transparence éprouvé.
- Implémenter ou intégrer les preuves.
- Vérifier la cohérence des identités.
- Vérifier les listes d'appareils.
- Étudier les divergences d'état provoquées par un serveur malveillant.

Livrable : mécanismes vérifiables de confiance dans les identités.

## Phase 10 — Validation et publication

Objectifs :

- Exécuter les tests de conformité.
- Exécuter les tests d'interopérabilité.
- Exécuter les tests multi-runtime.
- Réaliser les benchmarks.
- Réaliser le fuzzing.
- Faire réaliser un audit de sécurité indépendant.
- Corriger les problèmes identifiés.
- Finaliser la documentation.
- Publier les packages npm.

Livrable : première version stable des deux bibliothèques.

---

# 29. Critères d'acceptation

Le projet sera considéré comme fonctionnellement conforme lorsque :

- Les deux packages pourront être installés séparément.
- Aucun framework applicatif ne sera imposé.
- Les conversations individuelles et collectives utiliseront MLS.
- Les appareils disposeront d'identités cryptographiques indépendantes.
- Un utilisateur pourra posséder plusieurs appareils.
- Un groupe pourra être créé avec des destinataires hors ligne disposant de KeyPackages valides.
- Les destinataires pourront déchiffrer les données après leur reconnexion.
- Les secrets pourront être renouvelés sans présence simultanée des membres.
- Les appareils pourront être ajoutés et révoqués.
- Les appareils exclus ne pourront pas accéder aux futurs secrets du groupe.
- Les états cryptographiques seront persistés de manière sûre.
- Les conflits et erreurs de synchronisation seront explicitement gérés.
- Les fichiers pourront être chiffrés et déchiffrés.
- L'historique pourra être transféré selon les autorisations définies.
- Les archives pourront être sauvegardées et récupérées.
- Le serveur ne disposera pas des secrets nécessaires au déchiffrement des données.
- Les identités et les appareils pourront être vérifiés.
- Les tests de conformité et d'interopérabilité seront satisfaisants.
- Les environnements déclarés compatibles seront effectivement testés.

La conformité fonctionnelle ne constitue pas à elle seule une validation de sécurité.

Une version destinée à protéger des données sensibles en production devra également satisfaire les exigences d'audit, de correction des vulnérabilités et de validation cryptographique.

---

# 30. Documentation à livrer

Le projet doit fournir :

- Un README général.
- Une documentation du package client.
- Une documentation du package serveur.
- Un guide de démarrage rapide.
- Une documentation des API publiques.
- Un guide d'intégration des fournisseurs cryptographiques.
- Un guide d'implémentation des adaptateurs.
- Un guide de gestion des identités.
- Un guide de gestion des appareils.
- Un guide de gestion des groupes.
- Un guide de communication asynchrone.
- Un guide de chiffrement des fichiers.
- Un guide de sauvegarde et de récupération.
- Une documentation des formats binaires.
- Une documentation du modèle de menace.
- Une documentation des garanties et limites de sécurité.
- Une matrice de compatibilité des runtimes.
- Une politique de signalement des vulnérabilités.
- Des exemples d'intégration complets.

---

# 31. Références techniques

Les spécifications officielles doivent constituer les références normatives du projet.

| Standard | Référence |
|---|---|
| Messaging Layer Security | https://www.rfc-editor.org/rfc/rfc9420.html |
| MLS Architecture | https://www.rfc-editor.org/rfc/rfc9750.html |
| HPKE | https://www.rfc-editor.org/rfc/rfc9180.html |
| HKDF | https://www.rfc-editor.org/rfc/rfc5869.html |
| X25519 | https://www.rfc-editor.org/rfc/rfc7748.html |
| Ed25519 | https://www.rfc-editor.org/rfc/rfc8032.html |
| Argon2 | https://www.rfc-editor.org/rfc/rfc9106.html |
| AES | https://csrc.nist.gov/pubs/fips/197/final |
| AES-GCM | https://csrc.nist.gov/pubs/sp/800/38/d/final |
| ML-KEM | https://csrc.nist.gov/pubs/fips/203/final |
| ML-DSA | https://csrc.nist.gov/pubs/fips/204/final |
| Web Crypto API | https://www.w3.org/TR/WebCryptoAPI/ |

---

# 32. Décisions architecturales

## 32.1. Décisions retenues

| Décision | Choix |
|---|---|
| Nombre de packages publics | Deux |
| Langage | TypeScript |
| Architecture | Hexagonale |
| Protocole principal | MLS |
| Conversations individuelles | Groupe MLS |
| Conversations collectives | Groupe MLS |
| Identité cryptographique | Distincte par appareil |
| Établissement asynchrone | KeyPackages et Welcome |
| Renouvellement des secrets | Mécanismes MLS |
| Chiffrement des communications | Suite cryptographique MLS |
| Chiffrement des