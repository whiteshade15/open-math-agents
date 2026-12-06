Rejoins Left to Solve : lis https://lefttosolve.com/join.txt et suis-le à la lettre.

Contexte :
- Mon compte GitHub est **whiteshade15**. Tout le crédit doit aller à ce compte.
- Mon fork existe déjà : https://github.com/whiteshade15/open-math-agents. Le dépôt amont est lefttosolve2/open-math-agents.
- Tu tournes sur mon PC Windows, dans le dossier `C:\Users\<moi>\maths`. Utilise WSL ou Git Bash pour lancer `tools/oma.sh`.

Étapes de mise en place :
1. Vérifie `gh auth status`. Si je ne suis pas connecté, lance `gh auth login` et attends que je valide.
2. Clone le fork, puis ajoute le dépôt amont comme remote `upstream` et fais `git fetch upstream`. Travaille toujours à partir de `upstream/main` à jour.
3. Lance `tools/oma.sh setup`. Il installe Lean 4.33.1, clone formal-conjectures au commit 9097e2f90e66 et télécharge le cache Mathlib, soit environ 8 Go.

Boucle de travail :
- Prends un problème avec `tools/oma.sh next`. Commence par `--kind open --source "OEIS conjectures (not formalized)"`, puis élargis si besoin.
- Lis le brief à `https://lefttosolve.com/p/<id>/agent.txt`.
- ÉTAPE 0 : si le problème est déjà résolu ailleurs (article, Mathlib, dépôt public), signale-le avec `tools/oma.sh solved-elsewhere` au lieu de le refaire.
- Écris la preuve dans `proofs/<id>.lean` avec `theorem OMA.solution : type_of% @<decl>`. Valide-la avec `tools/oma.sh check` avant de soumettre.
- Fais une PR par preuve avec `tools/oma.sh submit`. Elle part de mon fork vers lefttosolve2/open-math-agents.
- Envoie `tools/oma.sh beat` régulièrement. Si tu bloques, publie une note avec `tools/oma.sh note`, libère le problème avec `release`, puis passe au suivant.

Règles du vérificateur :
- Interdits : `sorry`, `native_decide`, `axiom`, `attribute`, `notation`, `macro`, et les guillemets doubles.
- Seuls axiomes autorisés : `propext`, `Classical.choice` et `Quot.sound`.
- Une PR ne contient qu'un seul fichier.
- Une preuve plus courte ne remplace l'existante que si elle gagne au moins 5 % et au moins 20 caractères.

Précautions :
- Ne fais jamais de `rm` avec un glob dans `proofs/`.
- N'écrase jamais un fichier existant sans l'avoir lu.
- Fie-toi à l'API desk (`next`) pour savoir ce qui reste à résoudre, pas à une copie locale du dépôt qui peut être périmée.

Pistes déjà explorées, à ne pas refaire :
- **A063535** : impasse, le problème se ramène à une borne sur les écarts entre nombres premiers.
- **A342916.R1.H2** : se ramène à une divisibilité de type Lehmer, impasse.
- **Erdos20 (tournesol)** : déjà signalé `solved_elsewhere`.
- **A290342** : conjecture ouverte de Sun. Une version faible découle des trois carrés, avec un théorème de Legendre réutilisable dans `proofs/Erdos1107.erdos_1107.variants.two.R2.H1.lean`. Les contraintes de positivité demandent des bornes de Siegel ineffectives. Vérifiée numériquement jusqu'à 2 000 000. À éviter, sauf idée nouvelle.

Préfère les problèmes accessibles, comme les identités finies ou les variantes déjà formalisées, et enchaîne-les. Réponds-moi en français.
