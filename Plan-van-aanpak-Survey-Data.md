Ik heb eerst naar de dataset gekeken en hieronder op een rijtje gezet wat er allemaal veranderd moet worden om clean data te krijgen.

### Wat moet er allemaal opgeschoond worden?
* vragen inkorten, van hele zinnen naar camelcase woorden.
* Meerdere antwoorden waar maar één gevraagd wordt --> dit moet naar een enkel antwoord
`"hond of hamster"`
* Spelling overal hetzelfde wanneer hetzelfde antwoord gegeven wordt `Front-ender`, `Front-end Developer` of `Frontend Developer`
* overal hoofd- of kleine letters
* waar cijfers gevraagd worden allemaal nummerieke waardes van maken `2e verdieping`, `2e` of `2` moet naar hetzelfde format
* favoriete datum in tekst moet allemaal naar hetzelfde format. Sommigen hebben niet de juiste format gebruikt `Kerst` wordt `vijventwintig december tweeduizend eenentwintig`
* Nutteloze vraag eruit filteren: `Kaas is ook een zoogdier?`
* lege plek vervangen > n.v.t.