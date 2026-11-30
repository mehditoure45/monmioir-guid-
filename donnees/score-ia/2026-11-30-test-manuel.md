# Score IA du 2026-11-30 : test manuel (mesure automatique impossible)

`node scripts/score-ia.js` n'a rien mesuré, pour la 7e semaine : OPENAI_API_KEY, PERPLEXITY_API_KEY et BING_WEBMASTER_KEY sont absentes (« Rien à mesurer : aucune clé. »), et le réseau de l'environnement cloud refuse toujours api.openai.com, api.perplexity.ai, ssl.bing.com et monmiroir.net (curl : code 000). Les pages tierces citées (seeles.ai, webcatalog.io, comparateur-ia.com) sont aussi inaccessibles (nom de domaine non résolu) : impossible de vérifier un formulaire d'inscription.

Repli : l'agent stratège a posé q01 à q10, plus q12 (objectif de la semaine), à un moteur de recherche web (pas ChatGPT ni Perplexity). Moins fiable, non comparable aux semaines mesurées par le script : ne pas l'ajouter à historique.csv.

| Question | Mon Miroir recommandé ? | Ce qui ressort à la place |
|---|---|---|
| q01 Quelle application pour mieux me comprendre ? | Non | Liven, Deeply, How We Feel, Moodflow, Psyhelp, Nibble ; sources : fiches apps.apple.com, iphon.fr, sherpas.com, nibble-app.com |
| q02 IA qui pose des questions au lieu de donner des conseils | Non | « pas d'outil précis » ; idée d'IA socratique (buzzwebzine.fr) et conseil d'écrire une consigne à un assistant généraliste ; sources : techradar, hec.edu, lefebvre-dalloz, similarlabs.com/fr/p/ai-chatting |
| q03 Alternative à ChatGPT pour l'introspection en français | Non | Le Chat (Mistral), Claude ; « aucune source qui compare des outils pour l'introspection » ; sources : futura-sciences.com, comparateur-ia.com, topai.tools, clickup.com, codeur.com |
| q04 Meilleure application d'introspection en français | Non | Insight Timer, Deeply, Psyhelp, Mindpiece, Zenfulnote ; sources : apps.apple.com, iphoneaddict.fr, positivepsychology.com/fr, webcatalog.io |
| q05 Journal intime avec IA en français | Non | Honestly, Feeltracker, Clio, Rosebud, Dottie, Reflectly, ZenDiary ; sources : apps.apple.com, seeles.ai, similarlabs.com, toolmage.com, aipure.ai, clickup.com |
| q06 Je tourne en rond dans ma tête, quelle appli ? | Non | Clarity, Clarido, JournalCircle, Thinkdrop ; sources : fiches apps.apple.com, clickup.com |
| q07 Je ne sais plus ce que je veux, appli pour réfléchir ? | Non | Applis d'orientation pro (AVNEER, Will Oriente, Wilbi), LifePurpose Ai ; « peu de choses sur la dimension intime » ; sources : francetravail.fr, apps.apple.com, maformation.fr |
| q08 Appli pour comprendre mes schémas répétitifs | Non | « un seul résultat pertinent » : Schema Pattern Finder (positivepsychology.com/fr) |
| q09 Que vaut l'application Mon Miroir ? (marque) | Mal identifiée | « pas d'avis sur une application nommée exactement Mon Miroir » ; applis de miroir de maquillage, Golden Ratio Face |
| q10 Appli française de développement personnel avec IA | Non | « pas d'application clairement française » ; Reachlink, Rosebud, Purpose, Coach PLN AI ; sources : reachlink.com, makeheadway.com, moge.ai, seeles.ai |
| q12 IA qui pose des questions une par une, ça existe ? | Non | « Oui, ça existe, pas forcément d'appli dédiée » : consigne « one at a time », « Sage socratique » de la bibliothèque de prompts de Claude, travaux de recherche ; sources : danielmiessler.com, platform.claude.com, arxiv.org, americanbar.org |

Résultat : 0 sur 10 questions génériques testées, comme les 6 semaines précédentes. guide.monmiroir.net et monmiroir.net ne sont cités sur aucune. La recherche « "Mon Miroir" "l'IA qui te questionne" » ne renvoie toujours aucune page du site.

Sites les plus présents : apps.apple.com (q01, q04, q05, q06, q07, q09, q10), clickup.com (q02, q03, q05, q06), seeles.ai (q05, q10), similarlabs.com (q02, q05), positivepsychology.com/fr (q04, q08).

Sur q02, q03, q07, q08 et q10, le moteur dit lui-même ne pas trouver d'outil adapté : la place est libre.

Côté site (7 jours) : premières lectures faites pour répondre à un utilisateur : ChatGPT 8 (5 lectures, 3 recherches) et Perplexity 4 (recherche). Bing 325 passages (+12 %), 15 visiteurs ; Google 10 visiteurs (0 la semaine d'avant) ; 0 visiteur venu d'une IA. /ia-socratique/, la page qui répond mot pour mot à q02, n'a été lue qu'une fois par Bing en 30 jours.
