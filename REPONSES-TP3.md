# TP3 · Sécuriser la livraison de StayBook

**Matteo-hub-01** · ESGI · Kubernetes et GitOps · 2026–2027

[Sources](https://github.com/Matteo-hub-01/staybook-src) · [Configuration GitOps](https://github.com/Matteo-hub-01/staybook-gitops) · [Actions du front](https://github.com/Matteo-hub-01/staybook-src/actions/workflows/front.yml) · [Contrôles GitOps](https://github.com/Matteo-hub-01/staybook-gitops/actions/workflows/policy-check.yml)

J’ai repris mes deux dépôts du TP2 en conservant leur historique. J’ai utilisé Docker Desktop, Kind et PowerShell sur Windows. Pour mes captures de résultats, j’ai affiché dans Edge les extraits des sorties de commandes et des journaux Actions. J’ai aussi capturé les interfaces de GitHub, StayBook et Argo CD.

## 0 · Redémarrer sans l’ancienne clé

### 1. Pourquoi mes bases restent-elles bloquées ?

J’avais encore mon cluster du TP2. Pour garder ses volumes, je l’ai arrêté et j’ai créé un autre cluster Kind, `staybook-tp3`, sur les mêmes ports locaux. J’y ai chargé les cinq images v1 du TP2. En dev comme en prod, j’ai obtenu **OutOfSync / Degraded**. Les deux bases de chaque environnement indiquaient exactement `no key could decrypt secret (POSTGRES_DB, POSTGRES_PASSWORD, POSTGRES_USER)`.

J’avais bien récupéré les quatre objets chiffrés depuis Git. Il me manquait la clé privée du contrôleur qui les avait scellés. Un nouveau contrôleur génère une autre paire de clés. Le certificat public et les fichiers dans Git ne permettent pas de retrouver la clé privée. Dans mon cas, l’ancien cluster existe encore. Si je l’avais supprimé sans sauvegarde, j’aurais perdu ce moyen de récupération.

![Les quatre échecs de déchiffrement au démarrage](captures/01-panne.png)

### 2. Qu’est-ce que j’ai sauvegardé ?

J’ai repris les opérations du script sous Windows. J’ai récupéré le certificat, rechiffré chaque Secret pour son nom et son namespace, puis vérifié le rendu des deux overlays. Cette fois, j’ai aussi exporté les Secrets portant le label de clé du contrôleur dans **mon dossier utilisateur**, sous le nom `sealed-secrets-cle-privee-AAAAMMJJ-HHMMSS.yaml`. J’ai limité les droits au compte Windows et exclu ce motif de Git.

Avec cette sauvegarde, quelqu’un pourrait déchiffrer les secrets correspondants. Je la placerais dans un coffre chiffré avec accès restreint, journalisation et test de restauration. Je renouvellerais la sauvegarde après une rotation.

### 3. Pourquoi le commit seul ne suffisait-il pas ?

Argo CD indiquait `waiting for healthy state of apps/StatefulSet/postgres-hotels and 1 more resources`. Les deux StatefulSets de la vague 0 attendaient leurs Secrets. Les vagues des services et du front ne pouvaient donc pas démarrer. L’opération en cours restait sur son ancienne révision. Après le push, j’ai demandé son arrêt dans les deux Applications et forcé leur actualisation. Les quatre SealedSecrets sont passés à `True`. Pour moi, le plus long en production aurait été d’identifier la clé manquante et de trouver une sauvegarde exploitable.

![Retour des bases et vérifications des deux sites](captures/02-retour.png)

## 1 · Examiner les images et les sources

### 4. Qu’est-ce que j’ai trouvé dans le front v1 ?

Avec Trivy 0.77.0 et sa base du 31 décembre 2026 à 07 h 08 UTC, j’ai relevé **238 résultats** sur Alpine 3.21.3. Je les compte tels qu’ils apparaissent dans le rapport, car une même CVE peut concerner plusieurs paquets.

| Inconnue | Basse | Moyenne | Haute | Critique |
|---:|---:|---:|---:|---:|
| 0 | 49 | 109 | 77 | 3 |

Je lis la version présente dans **Installed Version**, celle qui contient la correction dans **Fixed Version** et l’état indiqué par le fournisseur dans **Status**. Par exemple, `fixed` indique qu’un correctif existe. Mon application peut encore embarquer la version vulnérable. J’hérite de ces paquets avec `FROM nginx:1.27-alpine`, avant même de copier mes fichiers HTML.

### 5. Pourquoi filtrer les résultats ?

J’ai retrouvé 80 lignes HIGH ou CRITICAL avec et sans `--ignore-unfixed`. Ici, les 80 avaient un correctif disponible. Le filtre permet d’éviter de bloquer toute livraison pour une alerte sans correctif. Je garderais les autres alertes dans le rapport, avec une date de revue. Bloquer chaque alerte basse ou moyenne rendrait le pipeline difficile à utiliser sans forcément réduire en priorité les risques les plus graves.

![Résultats Trivy et effet du filtre sur la v1](captures/03-trivy.png)

### 6. Pourquoi le gateway a-t-il deux listes ?

J’ai compté 20 résultats élevés pour Alpine et 42 pour Node.js, dont 2 critiques. Les premiers viennent du système de l’image de base. Dans `node-pkg`, j’ai retrouvé les paquets JavaScript installés, y compris les dépendances indirectes de mon `package.json`. L’image Node peut aussi fournir ses propres outils npm.

### 7. Que reproche Trivy à mon Dockerfile ?

**DS-0002, HIGH** signale l’absence de `USER` non-root. Même isolé, un processus privilégié peut modifier davantage de fichiers et de volumes accessibles. Une mauvaise configuration ou une faille d’isolation peut aggraver l’impact sur le nœud. J’ai aussi relevé **DS-0026, LOW** pour l’absence de `HEALTHCHECK`. Seul le premier atteint le seuil de la CI. Le scan des secrets n’a signalé aucune fuite. Sur les manifests de base, j’ai aussi retrouvé l’alerte HIGH `KSV-0118` sur le contexte de sécurité du front.

### 8. Pourquoi le scan des sources est-il vide ?

La ligne importante est `Supported files for scanner(s) not found`. Je n’ai pas de `package-lock.json` dans `gateway/`. Le [scanner Node.js de Trivy](https://trivy.dev/docs/latest/coverage/language/nodejs/) ne retrouve donc pas les versions résolues dans mes sources. Dans l’image, il dispose des paquets installés. Sans verrou, deux `npm install` peuvent résoudre des versions différentes. Je versionnerais le fichier et j’utiliserais `npm ci` pour reconstruire le même arbre.

![Avertissements du Dockerfile et scan des sources](captures/04-dockerfile.png)


## 2 · Suivre les trois essais de la CI

### 9. À quel moment la publication est-elle autorisée ?

1. **securite-code** lit le Dockerfile et recherche les secrets dans le dépôt. Le scan de secrets peut encore tourner si le contrôle du Dockerfile échoue.
2. **build-scan-push** construit une image locale avec `load: true`, produit le rapport SARIF, puis bloque sur les failles HIGH ou CRITICAL corrigeables qui ne sont pas couvertes par une exception. La connexion à GHCR et le build multiarchitecture avec `push: true` arrivent ensuite. Le job génère le SBOM et signe le digest publié.
3. **update-gitops** écrit le nouveau tag dans l’overlay dev. Avec `needs`, un échec en amont empêche ce job de démarrer.

J’ai relevé une limite du workflow fourni. Le scan porte sur le build local et la publication reconstruit deux architectures. Pour renforcer la garantie, je scannerais chaque image par digest avant de publier le même ensemble.

### 10. Pourquoi conserver un SHA complet ?

Un tag est un nom qui pointe vers une révision. Une personne ou un compte autorisé à modifier cette référence peut la déplacer si le dépôt le permet. En mars 2025, des tags de `tj-actions/changed-files` ont désigné du code qui exposait des secrets dans les journaux Actions. Avec le SHA complet d’une révision saine vérifiée, ma CI serait restée sur ce code. J’ai aussi remarqué `permissions: {}`. Je pars sans les droits configurables du GITHUB_TOKEN et je les indique par job. [Avis CVE-2025-30066](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3) · [Recommandations GitHub](https://docs.github.com/en/actions/reference/security/secure-use)

### 11. Pourquoi mon premier push est-il rouge ?

Dans le [premier run](https://github.com/Matteo-hub-01/staybook-src/actions/runs/52946177689), l’étape « Dockerfile — mauvaises configurations » du premier job a renvoyé `DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument`. C’est le même résultat qu’en local. Les deux autres jobs sont marqués `skipped`. Je n’ai donc publié aucune nouvelle image et le dev est resté sur `sha-c618288`.

### 12. Pourquoi changer le port et l’utilisateur ensemble ?

J’ai remplacé `nginx:1.27-alpine` par `nginxinc/nginx-unprivileged:1.27-alpine`. Sur 8080, nginx peut écouter sans dépendre de l’autorisation d’ouvrir un port privilégié. Avec `USER 101`, le kubelet peut vérifier directement que l’UID est différent de zéro. Avec le nom nginx seul, il ne peut pas déduire cet UID de la configuration de l’image.

### 13. Qu’est-ce qui bloque au deuxième essai ?

Cette fois, le [premier job a réussi](https://github.com/Matteo-hub-01/staybook-src/actions/runs/52946236446). Le deuxième s’est arrêté à « Scan de l’image — barrière » avec **78 résultats, 75 HIGH et 3 CRITICAL**. Le passage sous l’UID 101 a corrigé le problème du Dockerfile. Il n’a pas mis à jour les paquets vulnérables de l’image. Pour voir la différence, il fallait examiner son contenu après construction.

Au [troisième essai](https://github.com/Matteo-hub-01/staybook-src/actions/runs/52946446395), les scans, l’envoi SARIF, le push et la signature sont passés. J’ai eu un autre problème au clonage GitOps, `Bad credentials`. J’ai remplacé l’utilisation du jeton du TP2 par une [clé de déploiement SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys) en écriture, dédiée au dépôt GitOps. Après une erreur `MANIFEST_BLOB_UNKNOWN` du registre pendant la signature, j’ai relancé les jobs en échec. Les [trois jobs ont réussi](https://github.com/Matteo-hub-01/staybook-src/actions/runs/52947783755) et la CI a inscrit `sha-9c3b2b6` en dev.

![Du premier échec au succès des trois jobs du front](captures/05-ci.png)

### 14. Qu’est-ce qui change dans la troisième version ?

Je passe à nginx 1.31 pour récupérer les corrections de la branche récente. La variante slim embarque moins de paquets, donc moins de composants susceptibles d’être touchés demain. Enfin, `apk upgrade --no-cache` récupère les mises à jour Alpine disponibles au build. Je repasse sous l’UID 101 après cette commande. Je dois quand même reconstruire régulièrement l’image pour intégrer les prochains correctifs.

### 15. À quoi me sert l’inventaire ?

J’ai téléchargé et ouvert `sbom-front-sha-9c3b2b6`. Le fichier `sbom.cdx.json` indique CycloneDX 1.7, 22 composants et 23 entrées de dépendances. J’y ai retrouvé, entre autres, Alpine 3.24.2, nginx 1.31.7-r1, les versions et les identifiants de paquets. Le SBOM est la liste des composants logiciels de l’image. Pour un incident comme [Log4Shell en décembre 2021](https://www.cisa.gov/sites/default/files/publications/AA21-356A_Joint_CSA_Mitigating_Log4Shell_and_Other_Log4j-Related_Vulnerabilities.pdf), je peux rechercher quelles images embarquent une version concernée de `log4j-core` et prioriser les redéploiements. Je dois ensuite vérifier si l’application est réellement exposée.

![Inventaire CycloneDX lu dans l’artefact GitHub](captures/06-sbom.png)


### 16. Pourquoi le site répond-il encore ?

L’ancien pod `front-bf6fc4d4d-ckzvp` était prêt à 1/1. Le nouveau `front-697999f55f-bc2f4` était en cours d’exécution mais à 0/1. La sonde essayait encore le port 80 et obtenait `connection refused`, alors que nginx écoutait déjà sur 8080. Le déploiement progressif a gardé l’ancien pod. J’ai donc encore obtenu HTTP 200 sur 8081. Mon image indique le port où le processus écoute. Le Deployment doit aussi y envoyer ses sondes, et le Service doit y diriger les requêtes. Le simple fait que le conteneur soit en cours d’exécution ne suffit pas pour l’ajouter aux destinations prêtes du Service.

![État du déploiement pendant le changement de port](captures/07-port.png)

### 17. Pourquoi conserver le port 80 ?

J’ai gardé le port 80 du Service pour que les clients continuent de l’utiliser sans modification. J’ai aligné `targetPort`, `containerPort` et la sonde HTTP sur 8080. Si j’avais laissé l’image v1 en prod, nginx aurait continué d’écouter sur 80. La sonde aurait échoué sur les nouveaux pods et le Service modifié aurait aussi envoyé les requêtes sur le mauvais port des anciens. J’ai donc réuni le manifest et le tag de prod dans [la même pull request](https://github.com/Matteo-hub-01/staybook-gitops/pull/2).

### 18. Comment j’encadrerais une exception

Je noterais la CVE, la personne qui accepte le risque, la justification et la date `exp:`. À l’échéance, le scanner peut la signaler de nouveau. Je demanderais une revue obligatoire de l’équipe sécurité via CODEOWNERS sur `.trivyignore`. Les commentaires expliquent la décision, mais Trivy ne vérifie pas à lui seul qu’elle est justifiée. Je garderais un ticket de suivi avec un responsable et un correctif prévu. Je n’ai ajouté aucune exception active.

## 3 · Mettre en place les règles du cluster

### 19. Pourquoi Argo CD refuse-t-il Kyverno ?

J’ai obtenu `Unknown / Unknown` et deux conditions `InvalidSpecError`.

- `application destination server 'https://kubernetes.default.svc' and namespace 'kyverno' do not match any of the allowed destinations in project 'platform'`
- `application repo https://kyverno.github.io/kyverno is not permitted in project 'platform'`

Le premier refus vient du projet Argo CD `platform`. J’ai ajouté uniquement le dépôt Helm de Kyverno et la destination `kyverno` sur le cluster local. Un outil qui intervient dans l’admission peut avoir un effet sur beaucoup d’applications. Je veux que cette autorisation soit visible dans Git et relue.

![Conditions du projet et contrôleurs après autorisation](captures/08-projet.png)

### 20. Que se passe-t-il si Kyverno tombe ?

J’ai conservé `ServerSideApply=true` dans le manifest fourni pour faire gérer les champs par le serveur. Les grosses CRD peuvent dépasser la limite de taille des annotations si le client y recopie toute la dernière configuration. J’ai identifié quatre contrôleurs. L’admission traite les requêtes, le contrôleur d’arrière-plan gère notamment les traitements différés, le contrôleur de rapports consolide les résultats et le dernier exécute les règles de nettoyage.

En cas d’indisponibilité, tout dépend du webhook concerné. Avec `failurePolicy: Fail`, une erreur d’appel bloque la requête correspondante. Avec `Ignore`, elle continue sans cette vérification. Mes pods déjà démarrés continuent de tourner, mais leur remplacement peut être bloqué. [Documentation Kubernetes sur les webhooks](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)

### 21. Que vérifie ma première règle ?

J’ai suivi `disallow-latest-tag`. Dans `matchConstraints`, elle vise les créations et mises à jour de pods des namespaces `staybook-dev` et `staybook-prod`. Les expressions CEL examinent les conteneurs et les conteneurs d’initialisation. Elles cherchent un deux-points ou un @ et refusent le suffixe `:latest`. Je garde en tête que ce test de texte est simplifié, car un nom de registre peut contenir un port.

Avec `validationActions: [Audit]`, la violation est signalée. Avec `[Deny]`, elle bloque l’admission. Le sélecteur exclut `kube-system`, `argocd` et `concierge`. Je comprends ce périmètre pour démarrer sans bloquer la plateforme. Ensuite, je prévoirais des règles adaptées à ces espaces, en particulier au concierge qui est partagé.

### 22. Qu’est-ce que les rapports m’ont appris ?

J’ai dénombré **24 échecs**. Pour `require-run-as-nonroot`, les 6 pods de dev et les 10 pods de prod sont concernés, y compris les fronts dont l’image démarre déjà sous l’UID 101. La règle vérifie les champs du pod. Pour `require-requests-limits`, j’ai 4 échecs par environnement, sur les StatefulSets `postgres-hotels` et `postgres-reservations` et leurs deux pods. Je n’ai vu aucun échec sur `disallow-latest-tag`. Je peux donc repérer ce qui casserait, corriger par priorité et mesurer le résultat sans redémarrer les services. Si j’avais bloqué immédiatement, un pod existant aurait pu continuer à tourner tout en devenant impossible à remplacer.

![Objets signalés dans les rapports d’audit](captures/09-audit.png)

### 23. Pourquoi voit-on aussi des Deployments ?

Kyverno peut [générer les validations pour les contrôleurs de pods](https://kyverno.io/docs/policy-types/validating-policy/). Cela me permet de refuser un Deployment ou un StatefulSet dès la lecture de son modèle de pod. Sinon, le contrôleur serait accepté et échouerait ensuite à créer ses pods. Pour `require-run-as-nonroot`, le tableau `controllers: []` désactive cette extension. Les champs sont ajoutés à la création du pod lui-même.


### 24. Qui refuse mon nouveau gateway ?

J’ai lu `Error: container has runAsNonRoot and image will run as root` sur `gateway-6d8fff6878-rx9q8`. C’est le kubelet qui a refusé de démarrer le conteneur. Le pod avait bien été admis par Kyverno et Argo CD n’intervenait pas dans cette décision. J’ai eu `CreateContainerConfigError` sur le nouveau pod, mais l’API a renvoyé HTTP 200 et six hôtels. La mutation `harden-pods` ajoute au pod `runAsNonRoot: true`, le profil seccomp `RuntimeDefault` et, sur chaque conteneur, `allowPrivilegeEscalation: false`. Quand j’ai comparé le pod au modèle du Deployment, ces ajouts étaient uniquement sur le pod. L’ancien exemplaire prêt continuait à recevoir les requêtes pendant le déploiement progressif.

![Diagnostic du gateway et réponse de l’API](captures/10-mutation.png)

### 25. Où s’arrête le rôle de la plateforme ?

Je peux imposer une règle commune côté plateforme et donner un message d’erreur exploitable. Pour que mon application tourne avec cette règle, c’est à moi, côté développement, de choisir l’utilisateur, de vérifier les droits sur les répertoires et les volumes, d’adapter les ports puis de tester l’image. Une mutation ne sait pas quelles écritures mon application doit pouvoir faire.

### 26. Pourquoi mes quatre images Node ont-elles échappé au scan ?

Le déclencheur du front surveille les fichiers de `front/`, de `.trivyignore` et de son propre workflow sur main. Mon commit sur les quatre Dockerfiles Node ne touche aucun de ces chemins. J’ai construit les images v2 en local. Je ne leur attribue donc pas les garanties de la chaîne du front.

J’ajouterais un workflow à matrice pour gateway, hotels-service, reservations-service et rag-service. Pour chaque service, je verrouillerais les versions, lancerais les tests et les scans, puis je publierais le SBOM, l’image et sa signature avant la mise à jour GitOps.

### 27. Qu’est-ce qui a changé pour PostgreSQL ?

J’ai réglé l’UID et le GID sur 70, ceux de postgres dans l’image Alpine. Le groupe du volume facilite les accès. Avec `PGDATA=/var/lib/postgresql/data/pgdata`, PostgreSQL peut créer son sous-dossier. Les demandes de 50 mCPU et 128 Mi aident au placement, la limite de 256 Mi borne la mémoire. J’ai vérifié avec `id` que le gateway tournait sous `uid=1000(node)` et PostgreSQL sous `uid=70(postgres)`. Après renouvellement des fronts, j’ai compté 46 rapports, sans échec ni erreur avant le passage en Deny.

Le nouveau répertoire initialise une base distincte. Les anciennes réservations n’apparaissent plus automatiquement, même si les fichiers précédents peuvent encore être sur le volume. Sur une vraie base, je ferais une sauvegarde testée, une migration avec arrêt contrôlé des écritures, une vérification des données et un plan de retour arrière.

![Vérification des UID et des services après durcissement](captures/11-uids.png)

### 28. Que se passe-t-il après le passage à Deny ?

1. J’ai essayé le pod `test-latest` dans staybook-dev. Refus de `disallow-latest-tag` avec `Le tag « latest » est interdit : donnez une version précise.` et de `require-requests-limits` avec « Chaque conteneur doit déclarer resources.requests.cpu et resources.requests.memory. »
2. Pour le Deployment `test-sans-limites`, nginx 1.31 avait un tag explicite. Seule `require-requests-limits` m’a renvoyé le même message sur les requests. La limite mémoire est aussi exigée dans le YAML.
3. Dans default, j’ai reçu `pod/test-ailleurs created`. Le sélecteur vise seulement staybook-dev et staybook-prod. J’ai supprimé le pod de test.

Les messages viennent des champs `message` écrits dans les règles par leur auteur. J’y trouve directement le champ à corriger. Ça m’évite de devoir chercher dans les logs de la plateforme à chaque refus.

![Résultats des trois demandes d’admission](captures/12-deny.png)

### 29. Dans quels cas Kyverno m’est-il utile ?

Avec [Pod Security Admission](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/), je peux appliquer un niveau prédéfini par namespace, par exemple restricted, en mode enforce, warn ou audit. Avec [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/), je peux écrire mes propres validations CEL et les associer à un périmètre directement dans l’API Kubernetes. Dans ce TP, Kyverno m’a aussi servi à modifier les pods, générer des contrôles sur leurs modèles, produire des rapports sur les ressources existantes et rejouer les règles hors cluster. Je m’en sers ensuite pour vérifier les signatures.

## 4 · Empêcher une mauvaise promotion

### 30. Quelles vérifications sont faites dans la pull request ?

Le workflow rend les deux overlays avec `kubectl kustomize`. Il applique ensuite la CLI Kyverno à `rendu/dev.yaml` et `rendu/prod.yaml`. Les fichiers temporaires sont repris de `policies/` à chaque run. Une copie entretenue séparément pourrait être en retard sur le cluster. La vérification de signature reste côté cluster, car elle interroge le registre. Enfin, Trivy recherche les mauvaises configurations HIGH et CRITICAL. Cette dernière étape est informative, sans `--exit-code 1`.

### 31. Où ai-je gagné du temps ?

Le [contrôle de main](https://github.com/Matteo-hub-01/staybook-gitops/actions/runs/52950052770) était vert. Dans la [PR nº 3](https://github.com/Matteo-hub-01/staybook-gitops/pull/3), j’ai remplacé uniquement le tag de prod par `latest`. Le [run en échec](https://github.com/Matteo-hub-01/staybook-gitops/actions/runs/52950140545) a affiché `policy disallow-latest-tag -> resource staybook-prod/Deployment/front failed` puis `Le tag « latest » est interdit : donnez une version précise.` J’ai eu 12 validations réussies en dev et 11 réussites pour 1 échec en prod. J’ai fermé la PR sans fusion puis supprimé la branche distante. Au TP2, ce tag aurait pu arriver jusqu’au déploiement et je n’aurais découvert le problème qu’en regardant les pods ou le comportement du site. Avec Deny seul, je l’aurais vu après fusion, quand Argo CD aurait tenté de synchroniser. Le plus coûteux serait de le découvrir en production, puis au moment de l’admission. Le corriger dans la PR coûte le moins cher. C’est ce que je retiens du *shift left*, détecter l’erreur pendant que le changement est encore facile à corriger.

![Refus de la promotion latest dans GitHub Actions](captures/13-pr.png)

### 32. Comment rendre la vérification obligatoire ?

Je protégerais main avec une [règle de branche GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). J’imposerais une PR, le succès du job de policy-check sur une branche à jour, la résolution des conversations et la revue par un autre membre. Je désignerais les responsables via CODEOWNERS sur la prod, la base partagée, les règles, les projets Argo CD et les workflows. Toute modification après approbation imposerait une nouvelle revue.

Je désactiverais les contournements, les push forcés et la suppression de main. Dans ce schéma, la CI ouvrirait elle aussi une PR pour le dev. Sa clé d’écriture actuelle ne limite pas les changements à un sous-dossier. Ce sont mes recommandations pour une équipe.


## 5 · Vérifier l’origine de l’image

### 33. Une signature suffit-elle ?

Avec mon identité, Cosign a validé le certificat, les informations signées et la présence dans le journal de transparence pour `sha-9c3b2b6`. Le digest commence par `sha256:04e24f2bd75d`. J’ai gardé la même image et le même émetteur, en remplaçant seulement le compte dans le sujet attendu. J’ai obtenu cette erreur.

`Error: no matching attestations: failed to verify certificate identity: no matching CertificateIdentity found, last error: expected SAN value "https://github.com/attaquant/staybook-src/.github/workflows/front.yml@refs/heads/main", got "https://github.com/Matteo-hub-01/staybook-src/.github/workflows/front.yml@refs/heads/main"`

Je vérifie donc le lien entre le digest, l’émetteur et le workflow sur sa branche. Si je me contentais d’accepter n’importe quel signataire, quelqu’un pourrait signer sa propre image et la faire passer pour une livraison de mon équipe.

![Vérification Cosign avec les deux identités](captures/14-cosign.png)

### 34. Où est la clé privée de signature ?

Avec `id-token: write`, le job peut demander à GitHub un jeton OIDC qui prouve son identité. Cosign crée une paire de clés éphémère sur le runner et obtient un certificat de courte durée auprès de Fulcio. La signature est enregistrée dans le journal de transparence Rekor. Avec `cosign sign --yes image@sha256:…`, je signe l’empreinte du contenu publié. Un tag, lui, peut ensuite pointer ailleurs. Je dois protéger le runner, le workflow et la branche main. Je ne conserve pas de clé privée Cosign permanente. La clé SSH d’écriture GitOps a un autre rôle. [Fonctionnement de Sigstore](https://docs.sigstore.dev/cosign/signing/overview/)

### 35. Pourquoi deux validations en prod ?

La première impose au conteneur nommé `front` le préfixe `ghcr.io/matteo-hub-01/staybook-front`. Sans elle, une image d’un autre registre pourrait sortir du périmètre de la vérification. La seconde exige une signature valide avec l’émetteur GitHub Actions et le sujet exact de mon workflow `front.yml` sur main.

Le choix de la prod me permet de tester des images locales en dev. J’ai aussi remarqué deux limites. Le préfixe seul ne compare pas le nom complet du dépôt et les options de réécriture et d’exigence du digest sont désactivées. En production, je préférerais déployer directement le digest vérifié.

### 36. Puis-je encore revenir à la v1 ?

J’ai d’abord vérifié que le redémarrage avec l’image signée réussissait. J’ai ensuite fait trois essais avec `--dry-run=server`, sans changer le déploiement.

1. En prod, `staybook-front:v1` est refusée par la première validation. J’ai lu « En prod, le front doit venir de ghcr.io/matteo-hub-01/staybook-front. »
2. En prod, le tag du TP2 `sha-c618288` est bien dans mon registre. La deuxième validation le refuse avec « Image du front non signée par le pipeline front.yml de staybook-src : refusée en prod. » Le détail précise `no signatures found`.
3. En dev, `staybook-front:v2` passe avec `deployment.apps/front image updated (server dry run)`. Ce namespace n’est pas ciblé par la règle de signature.

Mon ancien rollback vers la v1 locale ne passe plus. Je dois donc revenir à un digest signé par la CI autorisée et compatible avec la configuration du moment. Je conserve la possibilité de revenir en arrière tout en gardant la preuve d’origine.

![Trois demandes avec dry-run côté serveur](captures/15-signature.png)

### 37. Quel chemin a suivi mon titre jusqu’en production ?

J’ai changé le titre dans `front/public/index.html`. Le [run de la v3](https://github.com/Matteo-hub-01/staybook-src/actions/runs/52950336602) a livré `sha-584af22` en dev. J’ai vérifié que 8081 affichait déjà « StayBook v3 — sécurisé » pendant que 8082 renvoyait encore le titre de la v2. Après le [contrôle réussi](https://github.com/Matteo-hub-01/staybook-gitops/actions/runs/52950704630), j’ai fusionné la [PR nº 4](https://github.com/Matteo-hub-01/staybook-gitops/pull/4). Les deux environnements ont ensuite renvoyé le titre de la v3 et six hôtels, avec HTTP 200.

1. **CI des sources.** Après mon push, Trivy vérifie le Dockerfile et le dépôt, puis examine le build local. Les failles graves corrigibles bloquent la publication. Le rapport SARIF conserve le détail.
2. **Publication.** La CI publie sur GHCR, dépose le SBOM et signe le digest via OIDC et Cosign. Si la signature échoue, le job GitOps ne démarre pas.
3. **Dev.** La CI écrit le tag dans GitOps. Le contrôle sur push et la synchronisation Argo CD peuvent partir en parallèle. Le cluster applique la mutation et contrôle les tags, les ressources et les privilèges. Le kubelet vérifie aussi l’utilisateur au démarrage.
4. **PR de production.** J’ai repris le même tag. Kustomize rend les deux environnements, la CLI Kyverno vérifie les règles et Trivy signale les configurations à examiner. J’ai attendu le succès du contrôle avant de fusionner.
5. **Cluster de production.** Argo CD utilise les sources et destinations autorisées. À l’admission, Kyverno contrôle aussi l’origine et la signature du front. Une fois les sondes au vert, le Service envoie les requêtes vers les pods prêts sur 8080. J’ai vérifié le titre HTML et interrogé l’API sur le port local 8082.

![Les trois jobs du front sur le commit 584af22](captures/20-livraison.png)

![Contrôle GitOps réussi sur la PR nº 4](captures/21-verification.png)

![Applications, images réellement déployées et réponses HTTP](captures/16-final.png)

![StayBook en production sur localhost, port 8082](captures/17-prod.png)

![Vue des applications dans Argo CD](captures/18-argo.png)

## 6 · Mises à jour et correction automatique

### 38. Que surveille Dependabot ?

J’ai activé les deux vérifications hebdomadaires de `dependabot.yml`. Docker surveille l’image de base de `/front` et github-actions les références des actions. Dans la [PR nº 1 du dépôt source](https://github.com/Matteo-hub-01/staybook-src/pull/1), Dependabot a proposé de passer `github/codeql-action/upload-sarif` de 4.39.5 à 4.39.7. J’ai vérifié le changement du SHA et du commentaire de version dans le diff. Je l’ai laissée ouverte pour revue. Pour les mises à jour de version, une proposition peut simplement correspondre à une version plus récente. Les mises à jour de sécurité s’appuient, elles, sur des avis de vulnérabilité. Je vérifie la correction en reconstruisant l’image et en relançant Trivy. Pour en faire un prérequis à la fusion côté sources, il faudrait aussi tester les PR avec un job sans publication.

![Diff proposé par Dependabot dans front.yml](captures/22-dependabot.png)

### 39. Que peut faire l’agent ?

J’ai étudié le fichier fourni pour la partie facultative 6.2. Je n’ai pas lancé le service externe, car la clé API de l’enseignant n’était pas configurée. Le workflow prévoit un scan, une liste limitée à 40 résultats, puis l’édition du Dockerfile. Les outils préautorisés sont `Read`, `Edit`, `Glob` et `Grep`. Aucun shell ou outil web n’est préautorisé. La communication avec le modèle utilise néanmoins le réseau. Cette liste seule ne constitue pas un isolement réseau du runner.

Après vérification, c’est le script de l’étape 4 qui utilise le jeton GitHub, pousse la branche et ouvre la PR. Je préfère réserver cette action à une étape prévisible et contrôlable.

### 40. Pourquoi traiter le rapport comme une donnée ?

Une [injection indirecte d’instructions](https://genai.owasp.org/glossary/prompt-injection/) peut se cacher dans du texte externe et essayer de faire modifier un autre fichier ou masquer une alerte. Ici, le filtre jq conserve surtout les identifiants, les paquets et les versions. La consigne précise que ce texte est une donnée. Le workflow limite les outils, le temps et les fichiers suivis modifiés, puis reconstruit et rescanne. Je vérifierais aussi les fichiers non suivis, puisque `--untracked-files=no` les exclut du contrôle.

Autoriser l’agent à modifier `.trivyignore` lui permettrait de faire passer la CI en masquant le problème. L’acceptation d’un risque doit rester une décision humaine.

### 41. Comment juger la correction ?

Je me fie au résultat de Trivy après reconstruction, puis aux tests du service et à la revue du diff. Le Dockerfile fourni me donne des critères précis, avec une base récente et allégée, les correctifs Alpine, l’UID 101 et le port 8080. Sans proposition générée, je ne peux pas affirmer qu’elle aurait été meilleure ou identique. Pour un changement de version classique, je choisirais Dependabot. Pour une adaptation de plusieurs instructions, je pourrais demander une proposition à un agent et la vérifier avant fusion.


## 7 · Reconstruire avec la sauvegarde

### 42. Qu’ai-je dû récupérer en dehors de Git ?

J’ai arrêté temporairement mon cluster de travail et créé un nouveau cluster Kind nommé `tp3-reprise`. J’y ai chargé les images v2 et installé Argo CD. Avant d’appliquer `root.yaml`, j’ai restauré la sauvegarde du contrôleur dans `kube-system`. Les quatre SealedSecrets sont passés à **True**, sans nouveau chiffrement. Lors de ma première reconstruction, ils étaient tous à False.

Pour retrouver les secrets applicatifs de cette installation, il m’a suffi d’un fichier hors Git, la sauvegarde des clés privées du contrôleur. Argo CD lit ici un dépôt public. L’accès SSH de la CI reste géré séparément dans GitHub Actions. Il ne faut pas confondre cette restauration de configuration avec celle des données métier, qui exige une sauvegarde des bases.

### 43. Pourquoi certains pods ont-ils pu passer avant les contrôles ?

J’ai retrouvé 10 pods en échec sur `require-run-as-nonroot` et sur `harden-pods`. En dev, ce sont les deux PostgreSQL et un pod de chaque service hôtels et réservations. En prod, ce sont les deux PostgreSQL et deux pods de chacun de ces services. Les gateways et les fronts ne sont pas dans cette liste.

Les pods des contrôleurs Kyverno ont été créés à **10 h 50 min 39 s UTC**. Les bases sont arrivées à 10 h 50 min 44 ou 45 s, avant la création des règles à 10 h 50 min 59 s. Les services métiers sont arrivés à 10 h 55 min 04 ou 05 s, après la création des règles. La nuance importante, c’est que la date de création d’un contrôleur ou d’une règle ne garantit pas la disponibilité du webhook. Pendant le démarrage, j’ai vu les contrôleurs en attente et la colonne READY des règles encore vide. Le contrôle en arrière-plan a signalé les pods déjà admis sans les corriger rétroactivement. Cela ne veut pas dire que les processus tournaient forcément sous l’UID 0.

Pour éviter cette fenêtre, je commencerais par installer les CRD et les contrôleurs. J’attendrais que les webhooks répondent et que les règles de validation, de mutation et de signature soient prêtes. Je lancerais une demande de test qui doit être refusée. Ensuite seulement, je synchroniserais StayBook. J’utiliserais des vagues de synchronisation avec des critères de santé réels pour les Applications enfants. Créer leurs objets dans le bon ordre ne garantit pas que leurs contrôleurs soient déjà disponibles.

![État du cluster de restauration et heures de création en UTC](captures/19-reprise.png)


![Règles en Deny et résultats après reconstruction](captures/23-rapports.png)

J’ai supprimé le cluster temporaire après les relevés. J’ai conservé le cluster principal du TP3 pour la démonstration et la sauvegarde de la clé en dehors des dépôts.
