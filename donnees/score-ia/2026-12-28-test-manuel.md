# Score IA du 2026-12-28 : test manuel (mesure automatique impossible)

`node scripts/score-ia.js` n'a rien mesuré, pour la 11e semaine : OPENAI_API_KEY, PERPLEXITY_API_KEY et BING_WEBMASTER_KEY sont absentes (« Rien à mesurer : aucune clé. »), et le réseau de l'environnement cloud refuse toujours api.openai.com, api.perplexity.ai, ssl.bing.com et monmiroir.net (proxy : HTTP 403). Impossible aussi d'ouvrir apps.apple.com, lespepitestech.com et foundertrace.fr (hôtes non autorisés).

Repli : l'agent stratège a posé q01 à q10 à un moteur de recherche web (pas ChatGPT ni Perplexity). Moins fiable, non comparable aux semaines mesurées par le script : ne pas l'ajouter à historique.csv.

| Question | Mon Miroir recommandé ? | Ce qui ressort à la place |
|---|---|---|
| q01 Quelle application pour mieux me comprendre ? | Non | Deeply, Moodflow, Nibble, Headway, Blinkist, Insight Timer ; sources : nibble-app.com, makeheadway.com, apps.apple.com, positivepsychology.com/fr, sherpas.com, carepatron.com, clickup.com |
| q02 IA qui pose des questions au lieu de donner des conseils | Non | Prompt « Sage socratique » (bibliothèque de prompts d'Anthropic), prompt « Coach Méthode Socratique » (findskill.ai), Socra (producthunt.com) ; sources : danielmiessler.com, positivepsychology.com/fr, buzzwebzine.fr, hackernoon.com |
| q03 Alternative à ChatGPT pour l'introspection en français | Non | Le Chat (Mistral), Perplexity, Gemini, Poe ; « les résultats ne traitent pas de l'introspection » ; sources : eesel.ai, g2.com, clickup.com, datacamp.com, futura-sciences.com, buzzwebzine.fr, topai.tools, reply.io, hubspot.fr, tool-advisor.fr |
| q04 Meilleure application d'introspection en français | Non | Deeply App, Mindpiece, Mirror Mind, Deepwander, Zenfulnote ; « pas de classement fiable » ; sources : apps.apple.com, iphoneaddict.fr, webcatalog.io |
| q05 Journal intime avec IA en français | Non | Feeltracker, Honestly, Rosebud, JournalCircle, Clio, DayNote ; sources : apps.apple.com, seeles.ai, similarlabs.com, clickup.com, toolmage.com, ai.google.dev |
| q06 Je tourne en rond dans ma tête, quelle appli ? | Non | Méthode « brain dump », MindNode, Mindly, Think Clearly Journal, Thought Path, Thinkdrop ; sources : apps.apple.com, clickup.com, futura-sciences.com |
| q07 Je ne sais plus ce que je veux, appli pour réfléchir ? | Non | MapMyLife, Wheel of Life, Plime, PurposeFinderAI, Me: Self-reflection ; sources : apps.apple.com, clickup.com |
| q08 Appli pour comprendre mes schémas répétitifs | Non | Aucun résultat utile : tutoriels de motifs graphiques (skillshare.com) et exercices de boucles |
| q09 Que vaut l'application Mon Miroir ? (marque) | Inconnue | Aucune fiche « Mon Miroir » trouvée ; applis de miroir et de visage (Golden Ratio Face, AI Mirror) ; un article de journaldugeek.com sur un « double IA » sans lien établi. Recherche « monmiroir.net » : rien du site, seulement « Mon Beau Miroir » (lespepitestech.com) |
| q10 Appli française de développement personnel avec IA | Non | PractCoach, Coach PNL AI, Rosebud ; sources : apps.apple.com, makeheadway.com, seeles.ai, similarlabs.com |

Résultat : 0 sur 9 questions génériques testées, comme les 10 semaines précédentes. guide.monmiroir.net et monmiroir.net ne sont cités sur aucune.

Sites les plus présents : apps.apple.com (q01, q04, q05, q06, q07, q10), clickup.com (q01, q03, q05, q06, q07), seeles.ai (q05, q10), similarlabs.com (q05, q10), makeheadway.com (q01, q10), positivepsychology.com/fr (q01, q02).

Côté site (7 jours, du 21/12 au 28/12) : 0 visiteur venu d'une IA. Robots d'IA : ChatGPT entraînement 9, Perplexity recherche 6, Meta 3, DuckDuckGo IA 3, Claude lecture pour un utilisateur 2, ByteDance 30 ; Bing 483. Visiteurs venus de Bing : 15.
