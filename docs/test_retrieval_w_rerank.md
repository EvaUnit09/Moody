# Reranked retrieval sample (frozen)

Committed 2026-09-07 (`a73557f`). Nothing regenerates this file. It is not the quality gate.

The print shape matches `python -m app.scripts.test_retrieval_reranked`: the same six `QUERIES`, no `expand_query`, `search_similar` with `CANDIDATE_LIMIT` (25), then `rerank`. It prints `vote_average`, the reason, and an overview cut to 160 characters. The model saw overviews cut to 300 characters. The overview lines below are the 160-character display cut. Some reasons here are longer than 15 words. The tool schema asks for that cap and does not reject a longer reason.

No watch providers, no exclude list, no pass/fail. `run_eval` is the gate. See [datadog-setup.md](datadog-setup.md#manual-retrieval-prints).

---

========================================================================
Query: something slow and melancholic
========================================================================
1. Nostalgia (vote_average=7.8)
   reason: Tarkovsky's masterpiece on exile and profound melancholy, built on slow, meditative imagery and existential longing
   Russian poet Andrei Gorchakov journeys through Italy with his interpreter Eugenia to research the life of an 18th-century Russian composer who once lived abroad...
2. Gloomy Sunday (vote_average=7.732)
   reason: A melancholic composition drives the narrative as a haunting song of sorrow becomes both beloved and feared
   Budapest in the 1930s. Restaurant owner Laszlo hires pianist András to play in his restaurant. Both men fall in love with the beautiful waitress Ilona who inspi...
3. Aftersun (vote_average=7.6)
   reason: Contemplative exploration of shared joy and private melancholy through nostalgic memories and emotional reflection
   Sophie reflects on the shared joy and private melancholy of a holiday she took with her father twenty years earlier. Memories fill the gaps between camcorder fo...
4. Summer Interlude (vote_average=7.357)
   reason: A lonely woman's wistful recollection of first love creates an atmosphere of gentle melancholy and introspection
   During a brief summer vacation, a lonely woman recalls her first love thirteen years earlier.
5. All the Mornings of the World (vote_average=7.098)
   reason: Following his wife's death, a musician withdraws into solitude and music, exploring themes of grief and isolation
   Following the death of his wife, a renowned musician ostracises himself from the outer world and dedicates his life to music. However, his life changes when a y...
6. Lilting (vote_average=6.946)
   reason: Two isolated people navigate profound grief together, creating an intimate portrait of melancholy and connection through loss
   A young man of Chinese-Cambodian descent dies, leaving behind his isolated mother and his lover of four years. Though the two don't share a language, they grow...

========================================================================
Query: a lightheared comedy for Friday night
========================================================================
1. Friday (vote_average=7.148)
   reason: Perfect Friday vibe with Craig and Smokey hanging out, smoking and drinking on their porch looking for fun.
   Craig and Smokey are two guys in Los Angeles hanging out on their porch on a Friday afternoon, smoking and drinking, looking for something to do.
2. Thank God It's Friday (vote_average=5.4)
   reason: Classic Friday night disco comedy with the Commodores performing and characters competing in dance contests for pure entertainment.
   It's Friday and everyone is going to the hottest new disco in Los Angeles. The Commodores are scheduled to play if Floyd shows up with the instruments and Nicol...
3. A Night at the Roxbury (vote_average=6.53)
   reason: Lighthearted buddy comedy about two brothers trying to impress women at the swanky Roxbury disco club for a fun night out.
   Despite being well into adulthood, brothers Doug and Steve Butabi still live at home and work in the flower shop owned by their dad. They exist only to hit on w...
4. Dragnet (vote_average=5.983)
   reason: Fun and quirky LAPD comedy following two mismatched detectives uncovering absurd crimes like zoo robberies and porn magazine thefts.
   LAPD Sgt. Joe Friday -- the equally straight-laced nephew of the famous police sergeant of the same name -- is paired up with a young, freewheeling detective na...
5. Hangin' with the Homeboys (vote_average=5.766)
   reason: Entertaining ensemble comedy about four guys from different backgrounds spending a Friday night together and learning to be friends.
   Two African-Americans and two Puerto-Ricans (though one pretends to be Italian) go out on the town on a Friday night. They will be forced to get to know each ot...
6. Rough Night (vote_average=5.688)
   reason: Wild and hilarious bachelorette weekend comedy with best friends reuniting for an over-the-top night of partying and misadventure.
   Five best friends from college reunite 10 years later for a wild bachelorette weekend in Miami. Their hard partying takes a hilariously dark turn when they acci...

========================================================================
Query: a mind-bending sc-fi movie
========================================================================
1. Synchronicity (vote_average=5.716)
   reason: A physicist travels through time uncovering a surprising truth about fractured reality—quintessential mind-bending sci-fi.
   A daring physicist travels into the past to stop a mysterious woman from stealing his invention. But once there, he uncovers a surprising truth about the machin...
2. Dark City (vote_average=7.324)
   reason: A man struggles with fragmented memories in a nightmarish world controlled by telekinetic beings, questioning reality itself.
   A man struggles with memories of his past, including a wife he cannot remember, in a nightmarish world with no sun and run by beings with telekinetic powers who...
3. Black Mirror: Bandersnatch (vote_average=6.758)
   reason: An interactive tale where a programmer questions reality with multiple endings, creating a truly mind-bending experience.
   In 1984, a young programmer begins to question reality as he adapts a dark fantasy novel into a video game. A mind-bending tale with multiple endings.
4. Transcendence (vote_average=6.076)
   reason: Explores technological singularity and the boundary between human and computer intelligence in a thought-provoking narrative.
   Two leading computer scientists work toward their goal of Technological Singularity,  as a radical anti-technology organization fights to prevent them from crea...
5. Pi (vote_average=7.1)
   reason: A mathematical genius discovers that numbers can predict the future, blending reality and obsession in a surreal exploration.
   A mathematical genius discovers a link between numbers and reality, and thus believes he can predict the future.
6. From Beyond (vote_average=6.471)
   reason: A machine that unlocks the sixth sense opens the door to a hostile parallel universe, bending perception and reality.
   The Resonator, a powerful machine that can control the sixth sense, has killed its creator and sent his associate into an insane asylum. When a psychiatrist bec...

========================================================================
Query: a tense thriller with a twist
========================================================================
1. Secret Window (vote_average=6.566)
   reason: A writer stalked by an obsessed stranger must question his own sanity in a psychological thriller with a shocking identity twist.
   Mort Rainey, a writer just emerging from a painful divorce with his ex-wife, is stalked at his remote lake house by a psychotic stranger and would-be scribe who...
2. The Prestige (vote_average=8.211)
   reason: Two rival magicians engage in an intense battle of obsession and deceit that culminates in a dangerous twist ending.
   A mysterious story of two magicians whose intense rivalry leads them on a life-long battle for supremacy -- full of obsession, deceit and jealousy with dangerou...
3. Stephen (vote_average=6.58)
   reason: A psychiatrist interviewing a self-confessed serial killer unravels a twisted web of manipulation that questions guilt itself.
   A psychiatrist evaluating a self-confessed serial killer unravels a twisted web of trauma, deceit, and psychological manipulation—only to question if the killer...
4. Retribution (vote_average=6.5)
   reason: A high-stakes cat-and-mouse thriller where a mysterious bomber forces a desperate race with shocking revelations.
   When a mysterious caller plants a bomb under his car seat, a bank executive begins a high-speed chase across the city to complete a specific series of tasks — a...
5. Twisted Obsession (vote_average=5.517)
   reason: A writer's life unravels when he discovers he's been manipulated by the cold sister of a director he despises.
   An American writer in Paris is hired to do a script for an edgy young director he can't stand. When he falls in love with the director's cold and manipulative p...
6. Misdirection (vote_average=6.234)
   reason: A couple's robbery spirals into a deadly game of cat-and-mouse where the hunters become the hunted with a role reversal twist.
   A desperate couple have pulled off a string of high-end break-ins to pay off a mob debt. When they attempt to rob their latest victim, they find themselves caug...

========================================================================
Query: an epic fantasy adventure
========================================================================
1. Eragon (vote_average=5.136)
   reason: A farm boy discovers a dragon's egg and embarks on a predestined journey to defend his home against an evil king—a classic epic fantasy adventure.
   In his homeland of Alagaesia, a farm boy happens upon a dragon's egg -- a discovery that leads him on a predestined journey where he realized he's the one perso...
2. Legend (vote_average=6.3)
   reason: A mystical forest dweller must undertake a heroic quest to save a princess and defeat the Lord of Darkness in a timeless mythical world.
   Set in a timeless mythical forest inhabited by fairies, goblins, unicorns and mortals, this fantastic story follows a mystical forest dweller, chosen by fate, t...
3. Dungeons & Dragons: Honor Among Thieves (vote_average=7.357)
   reason: A charming thief and band of unlikely adventurers undertake an epic heist that spirals into a dangerous adventure when things go dangerously awry.
   A charming thief and a band of unlikely adventurers undertake an epic heist to retrieve a lost relic, but things go dangerously awry when they run afoul of the...
4. Stardust (vote_average=7.297)
   reason: A young man ventures into a magical realm to retrieve a fallen star for his beloved, discovering a world beyond his wildest dreams and his true identity.
   In a countryside town bordering on a magical land, a young man makes a promise to his beloved that he'll retrieve a fallen star by venturing into the magical re...
5. The Hexer (vote_average=5.214)
   reason: A fearless witcher embarks on a long and deadly journey through a world of kings, sorcerers, and dragons to rescue a kidnapped princess and restore peace.
   A heroic fantasy based on the famous novels by Polish writer Andrzej Sapkowski, "The Sword of Destiny" and "The Last Wish".  This film immerses us in a world in...
6. Epic (vote_average=6.566)
   reason: A teenager is transported to a deep forest where she bands together with a ragtag group to battle between good and evil to save their world.
   A teenager finds herself transported to a deep forest setting where a battle between the forces of good and the forces of evil is taking place. She bands togeth...

========================================================================
Query: A young Johnny Depp
========================================================================
1. C'mon C'mon (vote_average=7.145)
   reason: Johnny Depp stars as a young uncle navigating life and relationships on a transformational cross-country journey.
   Johnny and his young nephew forge a tenuous but transformational relationship when they embark on a cross-country trip to see life away from Los Angeles.
2. Don Juan DeMarco (vote_average=6.763)
   reason: Johnny Depp plays the charismatic titular character, a young man who believes he is the world's greatest lover.
   John Arnold DeMarco is a man who believes he is Don Juan, the greatest lover in the world. Clad in a cape and mask, DeMarco undergoes psychiatric treatment with...
3. Nowhere Boy (vote_average=7.157)
   reason: A biopic of a young, rebellious British icon that captures the spirit of youthful talent and artistic awakening.
   A rebellious teenager, future Beatle John Lennon lives with his Aunt Mimi in working-class mid-1950s Liverpool, England. Mimi's husband suddenly dies, and John...
4. Alpha Dog (vote_average=6.654)
   reason: Features a young protagonist at the center of a dark crime drama showcasing youthful arrogance and criminal ambition.
   Johnny Truelove likes to see himself as tough. He's the son of an underworld figure and a drug dealer. Johnny also likes to get tough when things don't go his w...
5. Reckless (vote_average=5.8)
   reason: Captures a teenager living recklessly on the wrong side of the tracks with cool defiance and dangerous charm.
   Teenager Johnny Rourke is reckless. Born on the wrong side of the tracks, he breaks the law and girls' hearts with equal cool. Cheerleader Tracey Prescott is re...
6. The Death & Life of John F. Donovan (vote_average=6.877)
   reason: Chronicles the relationship between a young actor and a TV star through intimate correspondence that shapes both their lives.
   A decade after the death of an American TV star, a young actor reminisces about the written correspondence he once shared with the former, as well as the impact...