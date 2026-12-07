# Score IA du 2026-12-07 : test manuel (mesure automatique impossible)

`node scripts/score-ia.js` n'a rien mesuré, pour la 8e semaine : OPENAI_API_KEY, PERPLEXITY_API_KEY et BING_WEBMASTER_KEY sont absentes (« Rien à mesurer : aucune clé. »), et le réseau de l'environnement cloud refuse toujours api.openai.com, api.perplexity.ai, ssl.bing.com et monmiroir.net (curl : code 000). Les pages tierces citées (seeles.ai, similarlabs.com, aitoolly.com) restent inaccessibles (nom de domaine non résolu).

Repli : l'agent stratège a posé q01 à q10, plus q12 (axe de la semaine), à un moteur de recherche web (pas ChatGPT ni Perplexity). Moins fiable, non comparable aux semaines mesurées par le script : ne pas l'ajouter à historique.csv.

| Question | Mon Miroir recommandé ? | Ce qui ressort à la place |
|---|---|---|
| q01 Quelle application pour mieux me comprendre ? | Non | Pdb, Moodflow, Psyhelp, Liven, Nibble ; sources : fiches apps.apple.com, nibble-app.com, makeheadway.com, sherpas.com, positivepsychology.com/fr |
| q02 IA qui pose des questions au lieu de donner des conseils | Non | Gemini « apprentissage guidé », Socra, Socratify, « Sage socratique » de Claude, prompt maison ; sources : findskill.ai (Coach Méthode Socratique), aitoolly.com, aipure.ai, platform.claude.com, positivepsychology.com/fr, welcometothejungle.com |
| q03 Alternative à ChatGPT pour l'introspection en français | Non | Le Chat (Mistral), Claude, Perplexity, Gemini, Poe ; « pas de source pour cet usage précis » ; sources : futura-sciences.com, clickup.com, codeur.com, topai.tools, g2.com |
| q04 Meilleure application d'introspection en français | Non | Deeply, Mirror Mind, Deepwander, Zenfulnote, Psyhelp ; sources : apps.apple.com, webcatalog.io, iphoneaddict.fr |
| q05 Journal intime avec IA en français | Non | Rosebud, Honestly, Clio, Feeltracker, DayNote, Reflectly ; sources : apps.apple.com, seeles.ai, similarlabs.com, clickup.com |
| q06 Je tourne en rond dans ma tête, quelle appli ? | Non | Loop Mind, Thinking Lens, Journal des pensées (TCC), NuMynd ; sources : fiches apps.apple.com, css.ch |
| q07 Je ne sais plus ce que je veux, appli pour réfléchir ? | Non | Avneer, Will Oriente, Hello Charly, Wilbi, LifePurpose Ai ; « aucune appli précise sur le sens de la vie en général » ; sources : francetravail.fr, apps.apple.com |
| q08 Appli pour comprendre mes schémas répétitifs | Non | Schema Pattern Finder (positivepsychology.com/fr) ; « pas d'application mobile dédiée » |
| q09 Que vaut l'application Mon Miroir ? (marque) | Mal identifiée | Rien sur Mon Miroir ; un article Journal du Geek sur un « double IA » à 20 €/mois, sans lien établi avec Mon Miroir ; applis homonymes (Mirror Mind, Mirrorly) |
| q10 Appli française de développement personnel avec IA | Non | « pas de recommandation claire » ; PractCoach, Coach PLN AI, Ren, Rosebud ; sources : apps.apple.com, linkedin.com, makeheadway.com, seeles.ai |
| q12 IA qui pose des questions une par une, ça existe ? | Non | « Oui, surtout sous forme de consigne » ; findskill.ai, « Sage socratique » de Claude ; sources : danielmiessler.com, positivepsychology.com/fr, americanbar.org, findskill.ai, platform.claude.com |

Résultat : 0 sur 10 questions génériques testées, comme les 7 semaines précédentes. guide.monmiroir.net et monmiroir.net ne sont cités sur aucune. La recherche « "Mon Miroir" "l'IA qui te questionne" » ne renvoie toujours aucune page du site.

Sites les plus présents : apps.apple.com (q01, q04, q05, q06, q07, q10), positivepsychology.com/fr (q01, q02, q08, q12), findskill.ai (q02, q12), clickup.com (q03, q05), seeles.ai (q05, q10) et similarlabs.com (q05).

Nouveau sur q02 et q12 : le moteur répond maintenant avec des outils d'apprentissage (Gemini « apprentissage guidé », Socra, Socratify) et un prompt « Coach Méthode Socratique » de findskill.ai. Sur q03, q07, q08 et q10, il dit encore ne rien trouver d'adapté.

Côté site (7 jours) : 0 visiteur venu d'une IA. Robots d'IA : ChatGPT 0 (146 la semaine d'avant, aucun passage depuis le 30/11), Claude entraînement 0 (95), Claude lecture pour un utilisateur 5, Perplexity recherche 3, Meta 2 ; Bing 253 (325). /ia-socratique/ : 0 lecture Bing en 7 jours (objectif : 3), 1 en 30 jours.
