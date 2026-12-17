---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Hybridflow — Catalogue des concepts

## hybridflow-store

**`hybridflow-store`** est le nom du service HTTP qui gère les tableaux, les workflows,
les nœuds de flux et le registre des runners. Il enregistre ces données dans PostgreSQL.
Un **`board`** (*tableau*) est un objet du modèle Hybridflow. Dans le code, `BoardStore`
désigne le port d’accès aux tableaux dans worker ou l’adaptateur PostgreSQL dans
hybridflow-store, selon le package.

## Hybridflow link

Un **Hybridflow link** désigne une board ou un nœud, indépendamment de l’origine web
et du point de montage de Dashboard. Le préfixe réservé `/hybridflow/boards` ouvre la liste.
La destination `/hybridflow/boards/<slug>` ouvre **Board**. Le suffixe
`/flow-nodes/<id>` ouvre aussi **Flow node** pour le nœud de cette board.
Le slug est l’identifiant public actuel de la board. Le modifier change ses liens.

Dans Dashboard et les outils MCP, utiliser `hybridflowLinkOf` et `parseHybridflowLink`
de `kiao-worker/utils`. Les résultats de recherche de boards et de nœuds fournissent
le champ `link` à reprendre dans le Markdown. Le skill `hybridflow` décrit les appels.
Le répertoire de pièces jointes `/boards/<slug>/` relève de DCMS.

## Groupes contextuels imbriquables

Un **groupe contextuel imbriquable** (GCI) définit des valeurs nommées, un dossier facultatif
et les fichiers ou répertoires à y copier lors de sa création. Une board est le groupe externe.
Chaque workflow appartient à une board. Une tâche peut lire directement les valeurs de l’un
ou l’autre groupe. Dans le contexte hérité, la première définition d’une clé en remontant
du workflow vers la board l’emporte, y compris si sa valeur est nulle.

## Nœuds, cartes et tâches

- **`flow node`** (*nœud de flux*) désigne un élément d’un tableau Hybridflow. Il peut appartenir
  à un workflow et représente une tâche, une étape de contrôle ou une information affichée.
  Ce terme s’emploie pour son identité, ses données, ses liens et son cycle de vie, y compris
  dans l’interface quand une action crée, exécute ou archive cet élément. Un nœud archivé
  conserve son identité et ses données dans le tableau, sans carte sur le canevas.
- **`card`** (*carte*) désigne la représentation graphique d’un nœud de flux. Ce terme s’emploie
  pour ce qui est dessiné sur le tableau, quelle que soit sa forme, et pour les gestes sur
  cette représentation, comme sa sélection, son déplacement sur le canevas ou son
  redimensionnement.
- **`task`** (*tâche*) désigne le travail confié à un agent ou à une personne, avec ses
  instructions et ses critères de réussite. Dans le modèle Hybridflow, seuls les nœuds de
  type AI ou Human portent une tâche.
- Une tâche peut être liée à plusieurs **conversations**. Sa **conversation principale**, si
  elle en a une, est celle que le runner utilise pour l’exécuter. Les **conversations secondaires**
  permettent de travailler sur la même tâche avec l’agent choisi pour chacune. Une tâche peut
  conserver uniquement des conversations secondaires.



## Passerelles

- Une **passerelle parallèle** (*parallel gateway*) est un nœud de flux qui attend que
  toutes ses branches entrantes aient terminé avec succès, puis lance ses branches sortantes
  en parallèle. Elle permet de joindre des branches, de les lancer ou de combiner les deux.
- Une **passerelle exclusive** (*exclusive gateway*) avance à chaque arrivée. Avec un seul
  successeur et une liste de routes vide, elle lui transmet le résultat du prédécesseur qui
  l’a activée. Avec des routes, elle sélectionne le successeur de la première condition CEL vraie.

Employer **passerelle** (*gateway*) pour la famille et le nom complet pour chaque type
dans le code, la documentation et les libellés. La passerelle parallèle a pour valeur de type
`gateway` dans PostgreSQL, l’API, le presse-papiers et les archives. Ses journaux d’exécution
utilisent `gateway-waiting` et `gateway-forked`.

## Ressources agentiques et exécution

- Une **ressource agentique** (*agentic resource*) est un artefact réutilisable qui contribue
  au travail délégué. Les agents, les skills et les définitions de serveurs MCP en sont des
  exemples.
- Un **agent** est une ressource agentique dédiée à un ensemble cohérent de tâches. Sa définition
  peut fournir des instructions permanentes et assembler d’autres ressources agentiques, comme
  des skills et des définitions de serveurs MCP, en les déclarant comme dépendances. Elle peut
  s’appliquer à plusieurs harnesses. Dans Hybridflow, elle a une identité stable et peut
  préciser des préférences de modèle, d’effort et de profil d’exécution. Une publication fixe
  une révision de la définition et de ses dépendances. Une tâche IA référence l’agent. Les
  conversations libres et les conversations de tâche conservent la publication utilisée. Une
  conversation en mode brouillon conserve un instantané des sources et des dépendances résolues.
- Un **harness** est l’outillage qui exécute les tours et expose ses propres options de modèle
  et modes d’autorisation. Claude Code, Codex, Muse et Pi sont des harnesses. Un harness gère
  ses sessions natives et peut exposer des fonctions de connexion ou de suivi des quotas.
  Le runner Hybridflow coordonne les tours et transmet au harness choisi les instructions et
  les ressources de l’agent. Les profils locaux et les identifiants relèvent de l’installation
  qui exécute le tour.

Cycle de vie des ressources agentiques in `kiao-agentic-resources`

## Répertoire de travail

Le **répertoire de travail** (*working directory*) d’une tâche IA est le répertoire que le
runner désigne au harness par un chemin absolu sur la machine d’exécution. Il délimite le
périmètre de travail de la tâche et sert de base aux chemins relatifs. Le mode d’autorisation
du harness et les droits du compte d’exécution régissent les accès. Les tours d’une
conversation libre reçoivent aussi un répertoire de travail.

Le **dossier de la tâche** (*task folder*) se configure dans `settings.folder` au moyen d’un
DCMS link ou d’une expression comme `{{boardFolder}}` ou `{{workflowFolder}}`. Le runner évalue l’expression au
lancement d’une tâche IA. `/` désigne le DCMS root. Une valeur vide laisse le réglage
indéfini. Une tâche humaine peut aussi désigner un dossier dans Dashboard.
Voir le skill `kiao-dcms`.

Le **dossier de la conversation** (*conversation folder*) est fixé à la création de la
conversation. Les métadonnées et les événements de début de tour utilisent le champ
`folder` sous la forme d’un chemin normalisé relatif au DCMS root. La chaîne vide
représente le DCMS root. Avant chaque tour, le runner résout ce chemin et suit les liens
symboliques pour obtenir le répertoire de travail.

Avec un DCMS root à `/srv/kiao`, un lien de tâche `/docs` peut ainsi donner le chemin de
conversation `docs` et le répertoire de travail `/srv/kiao/docs`.

## Compatibility of working-directory fields

The task setting is `settings.folder`, the stored conversation field is `folder`, and the execution trace field is `workDir`. The runner resolves the folder on its host and gives the harness an absolute working directory.
