# Score IA du 2026-12-14 : test manuel (mesure automatique impossible)

`node scripts/score-ia.js` n'a rien mesuré, pour la 9e semaine : OPENAI_API_KEY, PERPLEXITY_API_KEY et BING_WEBMASTER_KEY sont absentes (« Rien à mesurer : aucune clé. »), et le réseau de l'environnement cloud refuse toujours api.openai.com, api.perplexity.ai, ssl.bing.com et monmiroir.net (proxy : HTTP 403, « this session's network settings don't allow this host »). Les pages tierces citées (similarlabs.com, seeles.ai) restent inaccessibles (nom de domaine non résolu).

Repli : l'agent stratège a posé q01 à q10 à un moteur de recherche web (pas ChatGPT ni Perplexity). Moins fiable, non comparable aux semaines mesurées par le script : ne pas l'ajouter à historique.csv.

| Question | Mon Miroir recommandé ? | Ce qui ressort à la place |
|---|---|---|
| q01 Quelle application pour mieux me comprendre ? | Non | Deeply App, Liven, Psyhelp, Pdb, Nibble ; sources : fiches apps.apple.com, nibble-app.com, makeheadway.com, positivepsychology.com/fr |
| q02 IA qui pose des questions au lieu de donner des conseils | Non | « Je n'ai pas trouvé d'outil précis » ; conseille d'écrire une consigne ou d'utiliser un mode étude ; sources : autouncle.fr (« demandez-lui de vous interroger »), buzzwebzine.fr, techradar (fr), similarlabs.com/fr/p/ai-chatting, clickup.com, undp.org |
| q03 Alternative à ChatGPT pour l'introspection en français | Non | Le Chat (Mistral), Perplexity, Gemini, Poe, Claude ; « la recherche ne parle pas directement d'introspection » ; sources : g2.com, topai.tools, tool-advisor.fr, blog.hubspot.fr, clickup.com, datacamp.com |
| q04 Meilleure application d'introspection en français | Non | Deeply App, Mirror Mind, Mindpiece, Psyhelp, Zenfulnote ; « pas de classement fiable » ; sources : apps.apple.com, iphoneaddict.fr, webcatalog.io |
| q05 Journal intime avec IA en français | Non | Feeltracker, Honestly, Clio, Rosebud, Reflectly, Dottie ; sources : apps.apple.com, seeles.ai, similarlabs.com/fr/p/rosebud-app, clickup.com, aipure.ai |
| q06 Je tourne en rond dans ma tête, quelle appli ? | Non | Clarity, Think Clearly Journal, Thinkdrop, JournalCircle, Mindfluent (applis de « vidage de tête ») ; sources : fiches apps.apple.com, clickup.com |
| q07 Je ne sais plus ce que je veux, appli pour réfléchir ? | Non | « Aucune application largement reconnue » ; Live Aware, MapMyLife, PurposeFinderAI ; exercices sur les valeurs ; sources : apps.apple.com, tally.so, skillshare.com, substack |
| q08 Appli pour comprendre mes schémas répétitifs | Non | Schema Pattern Finder (positivepsychology.com/fr) ; « aucune application mobile précise » |
| q09 Que vaut l'application Mon Miroir ? (marque) | Inconnue | Aucune fiche « Mon Miroir » trouvée ; applis de miroir de maquillage à la place. Recherche « guide.monmiroir.net » : aucune page du site dans l'index du moteur |
| q10 Appli française de développement personnel avec IA | Non | PractCoach, Coach PLN AI, Ren, Rosebud ; « pas de classement fiable » ; sources : apps.apple.com, makeheadway.com, linkedin.com, seeles.ai |

Résultat : 0 sur 9 questions génériques testées, comme les 8 semaines précédentes. guide.monmiroir.net et monmiroir.net ne sont cités sur aucune. Le moteur de test ne connaît aucune page de guide.monmiroir.net, ni la fiche App Store de Mon Miroir.

Sites les plus présents : apps.apple.com (q01, q04, q05, q06, q07, q10), clickup.com (q02, q03, q05, q06, q07), positivepsychology.com/fr (q01, q08), similarlabs.com (q02, q05), seeles.ai (q05, q10), makeheadway.com (q01, q10).

Sur q02, q03, q07, q08 et q10, le moteur dit lui-même ne rien trouver d'adapté ou de fiable.

Côté site (7 jours, du 07/12 au 14/12) : 0 visiteur venu d'une IA. Robots d'IA : ChatGPT entraînement 89 (0 la semaine d'avant : le blocage du 30/11 est levé), ChatGPT recherche 1, Perplexity recherche 1, Claude entraînement 2, Meta 3 ; Bing 443 (253). /ia-socratique/ : 5 lectures Bing en 7 jours (objectif : 2).
