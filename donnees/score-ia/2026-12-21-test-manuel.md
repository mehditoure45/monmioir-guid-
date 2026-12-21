# Score IA du 2026-12-21 : test manuel (mesure automatique impossible)

`node scripts/score-ia.js` n'a rien mesuré, pour la 10e semaine : OPENAI_API_KEY, PERPLEXITY_API_KEY et BING_WEBMASTER_KEY sont absentes (« Rien à mesurer : aucune clé. »), et le réseau de l'environnement cloud refuse toujours api.openai.com, api.perplexity.ai, ssl.bing.com, monmiroir.net, similarlabs.com et lespepitestech.com (proxy : HTTP 403, « this session's network settings don't allow this host »).

Repli : l'agent stratège a posé q01 à q10 à un moteur de recherche web (pas ChatGPT ni Perplexity). Moins fiable, non comparable aux semaines mesurées par le script : ne pas l'ajouter à historique.csv.

| Question | Mon Miroir recommandé ? | Ce qui ressort à la place |
|---|---|---|
| q01 Quelle application pour mieux me comprendre ? | Non | Moodflow, Pdb, Liven, Deeply, Psyhelp ; « aucune comparaison indépendante » ; sources : fiches apps.apple.com, nibble-app.com, makeheadway.com, positivepsychology.com/fr, sherpas.com |
| q02 IA qui pose des questions au lieu de donner des conseils | Non | « Je n'ai pas trouvé de produit précis » ; « IA socratique » présentée comme une idée, pas un outil ; conseille d'écrire une consigne ; sources : buzzwebzine.fr, autouncle.fr, formation.lefebvre-dalloz.fr, techradar (fr), clickup.com, similarlabs.com/fr/p/ai-chatting |
| q03 Alternative à ChatGPT pour l'introspection en français | Non | Le Chat (Mistral), Claude, Gemini, Perplexity ; « pas de comparatif sur l'introspection » ; sources : eesel.ai, g2.com, clickup.com, datacamp.com, reply.io, buzzwebzine.fr, futura-sciences.com, topai.tools, codeur.com |
| q04 Meilleure application d'introspection en français | Non | Deeply App, Deepwander, Mirror Mind, Psyhelp, Zenfulnote ; « pas de meilleure application » ; sources : apps.apple.com, iphoneaddict.fr, webcatalog.io |
| q05 Journal intime avec IA en français | Non | Feeltracker, Honestly, MAUMO, Tesseract, Clio, Rosebud, Penzu ; sources : apps.apple.com, seeles.ai |
| q06 Je tourne en rond dans ma tête, quelle appli ? | Non | Thinkdrop, Mindfluent, JournalCircle, Think Clearly Journal, Cerevity ; sources : fiches apps.apple.com uniquement |
| q07 Je ne sais plus ce que je veux, appli pour réfléchir ? | Non | MapMyLife, Me: Self-reflection, Life-Navigator, PurposeFinderAI ; sources : apps.apple.com, skillshare.com, lepetitjournal.com, medium.com |
| q08 Appli pour comprendre mes schémas répétitifs | Non | Aucun résultat utile : le moteur ne trouve que des tutoriels de motifs graphiques (Procreate, Illustrator) |
| q09 Que vaut l'application Mon Miroir ? (marque) | Inconnue | Aucune fiche « Mon Miroir » ; applis de miroir et de visage (Golden Ratio Face, AI Mirror) à la place. Recherche « guide.monmiroir.net » : aucune page du site dans l'index du moteur ; confusion possible avec « Mon Beau Miroir » (startup beauté, lespepitestech.com) |
| q10 Appli française de développement personnel avec IA | Non | « Pas d'application française clairement identifiée » ; Rosebud, Coach PNL AI, Ren, Headway ; sources : apps.apple.com, makeheadway.com, seeles.ai, similarlabs.com, producthunt.com |

Résultat : 0 sur 9 questions génériques testées, comme les 9 semaines précédentes. guide.monmiroir.net et monmiroir.net ne sont cités sur aucune. Le moteur de test ne connaît toujours aucune page de guide.monmiroir.net.

Sites les plus présents : apps.apple.com (q01, q04, q05, q06, q07, q10), clickup.com (q02, q03), seeles.ai (q05, q10), similarlabs.com (q02, q10), makeheadway.com (q01, q10), buzzwebzine.fr (q02, q03).

Sur q02, q03, q08 et q10, le moteur dit lui-même ne rien trouver d'adapté.

Côté site (7 jours, du 14/12 au 21/12) : 0 visiteur venu d'une IA. Robots d'IA : ChatGPT entraînement 11 (89 la semaine d'avant), Meta 3, Perplexity recherche 2, Claude lecture pour un utilisateur 1, ByteDance 2 ; Bing 470 (443). Visiteurs venus de Bing : 12.
