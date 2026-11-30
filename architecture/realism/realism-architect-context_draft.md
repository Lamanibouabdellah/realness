# Points ouverts (realism)

## Bloquants
- **Clé vs corps (Q12/Q13)** — « à discuter ». La crypto ne prouve jamais une présence, seulement la possession d'une clé (prêtée, vendue, volée, dupliquée) ; aucune primitive ne relie clé et corps. Si l'identité n'est pas la personne, elle ne peut être que la relation → Realness serait un réseau d'événements de contact, pas de personnes. Corollaire à démontrer : l'anti-Sybil ne repose pas sur l'unicité de la clé mais sur la nécessité d'être physiquement quelque part, même avec mille clés.
- **Fiabilité vs confidentialité (Q20)** — plus un fait est ancré (témoins nombreux, grain fin), plus il est exposé. L'axiome 3 (réalité = accès réservé) et l'ancrage relationnel tirent en sens inverse. Laquelle cède, selon quelle règle ? Non tranché = toute décision technique ultérieure réversible.
- **Grain / résolution (Q3)** — « même lieu, même instant » exige une résolution ; le sorite s'applique. Doit être unique et canonique (sinon deux nœuds concluent différemment → fork, cf. `compatibility`). Constante du protocole, propriété de la relation, ou conséquence de la physique du canal ? Une grille d'événements n'est pas métrisable seule : sans réponse, « proche » n'a pas de sens.

## Thèse d'ancrage proposée, non encore arbitrée
- **Règle pivot : « une réception ne prouve rien, seule une interaction lie. »** Un signal unidirectionnel reçu est enregistrable et rejouable ailleurs/plus tard → disqualifie GNSS, géoloc IP, cell-ID, EXIF, NTP, horodateur TSA, TEE. Un échange bidirectionnel à latence bornée oblige les deux parties à partager un ici-maintenant.
- **Dissymétrie espace/temps.** Le temps est auto-certifiant sans autorité : « pas après T » par engagement (hash), « pas avant T » par inclusion d'un imprévisible ; un intervalle se referme par encadrement mutuel. L'aléa imprévisible peut être endogène (état récent du graphe) → le réseau est sa propre horloge, pas de beacon externe. L'espace n'est jamais calculable : seule contrainte physique disponible = vitesse de la lumière → l'espace ne se prouve que par co-présence mutuelle, et seulement comme borne supérieure de distance.
- **Mécanismes retenus sans dépendance matérielle** : engagement par hash, aléa endogène du graphe, contact mutuel signé exigeant contiguïté (NFC, QR à l'écran, BLE). **Renforcement optionnel jamais structurant** : ranging temps de vol (UWB 802.15.4z, Wi-Fi FTM). **Rejetés** : VDF/PoW séquentiel (incalculable sur Cortex-M, travail ≠ durée sur matériel hétérogène), et tout mécanisme de la règle pivot ci-dessus.
- **Contradiction au lieu de vérification** : deux présences incompatibles (deux lieux, même instant, `c` violée) ne sont pas « suspectes », elles sont physiquement impossibles. On ne passe pas de faux à vrai par validation, on passe de cohérent à impossible. Corollaire : on peut prouver qu'on était quelque part, jamais qu'on n'y était pas → aucun mécanisme ne doit dépendre d'une preuve négative.
- **Objection non levée (Q1)** : la détection de contradiction suppose un « même instant » que la physique du réseau ne fournit pas (relativité : pas de simultanéité absolue ; Lamport : ordre causal partiel seulement). À reformuler en cône de causalité plutôt qu'en instant partagé. Premier endroit à creuser techniquement.

## Conséquences du point 1 à arbitrer
- **Hypergraphe homogène ?** Si la relation est elle-même un événement, le graphe n'a qu'un seul type de sommet et les « arêtes » ne sont que de la participation (n participants, chacun un événement). Alternative : nœuds et arêtes comme deux primitifs distincts. → à trancher avec `node`.
- **Coordonnées métriques** : énoncé interne à un événement, sans aucune valeur probante (le référentiel restant la grille d'événements) — ou bien autre statut ? C'est ce qui empêche la grille de redevenir une autorité.
- **Persistance (Q16)** : une « personne » est-elle une chaîne d'événements lue par l'application, le cœur n'ayant aucune notion de continuité d'identité ? Si la continuité est relationnelle, une interruption longue est une mort.
- **Ancrage et isolement** : un événement sincère sans aucune co-présence est-il exprimable mais non ancré (deux statuts distincts à assumer) ?

## Autres questions ouvertes
- **Q4** — fiabilité binaire (ancré / non ancré) ou graduée ? Si graduée, le degré entre-t-il dans l'identité (donc le hash) ou reste-t-il une évaluation locale ? (`node` a exclu de l'identité tout ce qui est relatif à l'observateur.)
- **Q6** — Popper : le réseau ne cherche jamais à établir le vrai, seulement à rendre le faux réfutable ? Si oui, quel est l'événement de réfutation minimal ?
- **Q8** — le silence du réseau sur un fait est-il neutre, favorable ou défavorable ? (réalité non réfutée vs réalité corroborée)
- **Q9** — le réseau ne transporte-t-il que des **indices** (liés causalement à leur objet, non fabricables sans lui), jamais des icônes (photo, vidéo) ni des symboles ? Les « mots-clés » de l'axiome 3 sont des symboles : problème à regarder en face.
- **Q11** — l'illisibilité pour qui n'a pas accès au réel est-elle une fonctionnalité assumée, et non un effet de bord de la crypto ?
- **Q17** — une co-présence appartient à plusieurs participants : qui peut la publier, la retirer, la nier ? Un fait réel partagé est-il révocable unilatéralement ? (si oui la réfutabilité devient une arme, si non le consentement est irréversible)
- **Q18** — la fiabilité se périme-t-elle ? Passé non dégradable = archive de surveillance ; passé dégradable = réalité à réentretenir, réseau vivant plutôt que mémoriel.
- **Q19** — amorçage : en régime cohérentiste la première co-présence ne contredit ni ne corrobore rien. Réseau jeune faiblement ancré (émergent, honnête) ou non ancré jusqu'à un seuil ? La fiabilité est-elle une propriété du réseau avant d'être une propriété de la donnée ?
- **Indépendance des témoins** (dépendance du point 4) — qu'est-ce que deux témoins indépendants dans un graphe où tout est relié ? Sujet dédié.
