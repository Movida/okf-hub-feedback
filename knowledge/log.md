# Journal des mises à jour

Historique des changements du corpus, groupé par date (convention OKF § 9), le
plus récent en premier. Le gestionnaire y ajoute une ligne à chaque intégration.

## 2026-12-09

* **Limitations** : intégration de `prop-2026-12-01-1878` — `kb_search` ne
  rendait aucun extrait le 01/12/2026 (« résultats tronqués », tout omis, même
  avec `max_results` à 1) ; défaut corrigé par les commits `3b1a58c` (01/12) et
  `f8a0523` (02/12) du hub, revérifié le 09/12/2026, décrit dans « `kb_search` :
  un plafond de sortie, même sur plusieurs bases ».

## 2026-11-02

* **Roadmap** et **Limitations** : rattrapage sur le code du hub au 02/11
  (0.3.1, spec rév. 4.7, `prop-2026-11-02-42c1`), sans nouveau retour d'usage.
  « Consultation par un humain » passe d'« À arbitrer » à « Livré — rév. 4.5
  et 4.6 », la divergence du message de `kb_list` y est dite corrigée ;
  « `kb_search` ne voit pas les propositions en attente » passe à « Livré —
  rév. 4.7 », avec le motif de chaque option non retenue ; l'entrée
  `GOVERNANCE.md` passe à « Livré — hors révision » (libellé du `NOT_FOUND`
  corrigé) ; l'entrée ripgrep reçoit son état au 02/11 (`kb_find`). Côté
  limitations : propositions en attente cherchées sur demande, après le corpus ;
  notification de l'observateur corrigée depuis le 23/09 ; version relevée sous
  « Non publié » ; profil et avertissements de `cites` (rév. 4.5) ; corps d'une
  proposition lisible dans `okf-hub web`.

## 2026-10-27

* **Roadmap** : intégration de `prop-2026-10-26-1ee6` — consultation des bases
  par un humain, sans autre accès qu'une session MCP ou les fichiers des dépôts :
  demande d'interface web en lecture seule consignée en « À arbitrer », avec la
  voie inexistante qu'indique le message de troncature de `kb_list` (§ 5.1).
* **Limitations** et **Roadmap** : intégration de `prop-2026-10-27-678b` —
  `kb_search` ne voit pas les propositions en attente : limitation assumée
  (§ 5.2) décrite avec son contournement, trois pistes consignées en
  « À arbitrer ».

## 2026-09-23

* **Roadmap** : intégration de `prop-2026-09-14-be3b` — sa seule part d'ici,
  que `kb_read` serve un fichier source hors `corpus-dir`, consignée en
  « À arbitrer ». Le défaut de rendu des fiches, outillage propre
  de `referentiel-x`, y a été corrigé le 16/09 (commit `f9bb3ed`).
* **Roadmap** et **Limitations** : rattrapage sur le code du hub
  (`prop-2026-09-23-af92`), sans nouveau retour d'usage. `kb_search` multi-bases
  passe de « Reporté » à « Livré — hors révision » (livré le 02/09, 0.2.4) ;
  la version annoncée au handshake n'est plus figée (0.2.6) ; « Recherche
  mono-base » et « Aucune synchronisation avec un remote » réécrites, devenues
  fausses le 02/09 ; « Visibilité des bases » complétée de l'observateur de
  `bases-dir` (02/09) ; l'entrée `GOVERNANCE.md` d'« À arbitrer » complétée
  du diagnostic `NOT_FOUND` de `kb_read` (10/09).

## 2026-09-11

* **Roadmap** : intégration de `prop-2026-09-01-5149` — enregistrement manuel
  des deploy keys, consigné en « Livré — hors révision » (GitHub App, commit
  `8667394`, déjà en place au moment de la revue).
* **Roadmap** : intégration de `prop-2026-09-02-e36e` — `kb_search` sans repli
  quand ripgrep est absent, et chemins de `GOVERNANCE.md` non alignés sur
  `kb_read`, consignés en « À arbitrer ».

## 2026-09-01

* **Roadmap** : intégration de `prop-2026-09-01-d8ed` — `kb_search` échouait
  avec `IO_ERROR` (ripgrep introuvable), sur deux causes distinctes déjà
  corrigées côté hub (0.2.1, 0.2.2) au moment de la revue ; consigné en
  « Livré — hors révision ».

## 2026-08-30

* **Initialisation** : création de la base à partir de `okf-bundle-template`,
  en application de l'amendement rév. 4.1, § B6.
* **Roadmap** : consignation des six évolutions de la rév. 4.1 (livrées,
  reportées, refusées) et des retours d'usage qui les ont motivées.
* **Limitations** : reprise des limitations v0 assumées du README du hub, mises
  à jour de ce que la rév. 4.1 a levé.
