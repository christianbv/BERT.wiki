# [KORT VERSJON]: Hva er BERT?

For å forenkle, så er BERT kun en gigantisk sort boks med tusenvis på tusenvis av parametre. Boksen fores med enorme mengder med tekster, for å bygge opp kontekst-sensitive word embeddings (dvs. vil hvert ord, i en gitt kontekst, gis en vektor av dimensjon N (ofte 768)). 
Dette samsvarer litt med hvordan hjernen vår fungerer: Når hjernen ser et ord den aldri har sett før, så bruker den konteksten og de omkringliggende ordene for å danne seg en bedre forståelse av ordet. BERT gjør på en måte litt av det samme; den lærer hvilke typer ord som hører sammen, grammatikk, og mer, kun ved å fores store mengder tekst!

# [LANG VERSJON]: Hva er BERT?

BERT bygger på konseptet om Attention og Transformers arkitekturen. 
Attention, kombinert med encoders og decoders, er det som bygger opp en Transformer-blokk, hvor BERT gjerne har 12 eller 24 av disse (bruker ikke decoders). 

## Attention: 

Gitt setningene: 

_"Nav er et offentlig selskap i Norge med flere arbeidsområder. Dette inkluderer, men er ikke begrenset til, arbeidsområder som skatt, pensjon, sykepenger, sosialhjelp med mer. Selskapet har flere ansatte."_

Hvordan skal en språkmodell skjønne hva som er konteksten i setningene over? Hva er det "Selskapet" i tredje setning peker tilbake på?
Det er mange ord i setningene, men hvor enkelte ord har større betydning enn andre. Viktigheten av å kunne peke tilbake på kontekst i teksten øker jo lengre og mer komplisert tekstene blir. Det er her konseptet med attention kommer inn, hvor man ved å innføre et ekstra "lag med utregninger" kan lære modellen til å luke ut mindre relevante ord (gitt en kontekst). 

For matematikken bak, se: [Attention is all you need](https://arxiv.org/abs/1706.03762)

## Encoders:

En encoder gjør om en tekstlig input, f.eks stringen med lengde 4 ("Hei jeg heter Christian"), til 4 H-dimensjonale vektorer, hvor indeksen til den første vektoren samsvarer med "Hei" osv. I motsetning til tidligere, en-direksjonale metoder, så leser Transformers-encoderen stringen fra "begge" retninger samtidig. Dette gjør at modellen klarer å lære seg konteksten til et ord basert på andre ord beliggende både til venstre og til høyre for ordet. 

For å redusere antall ord, og påfølgende unike vektorer, benytter BERT seg av noe som heter WordPiece:

### WordPiece
Mange ord har samme grunnstamme, men forskjellig endelse. Gjennom lemmatisering kan man fort miste mye av sammenhengen i en tekst, hvilket man unngår med Wordpiece. I stedet for at de fire ordene "Menneske, Mennesker, Menn og Skrutresker" blir til 4 unike vektorer, deler Wordpiece ordene opp i følgende tokens:
* "Menneske" -> "Menn" og "##eske"
* "Mennesker" -> "Menn" og "##esker"
* "Menn" -> "Menn"
* "Skrutresker" -> "Skru", "##tr", "##esker"

Skaleres dette opp til flere enn bare fire ord, blir det tydelig at antall kombinasjoner reduseres, samt at vektoren korresponderende til "Menn" vil være basert på flere treningseksempler å "trene seg opp på", enn dersom det ikke hadde blitt benyttet. For øvrig vil alle endelsesord markeres med ## før ordet.  

For å trene opp en enkoder til å bygge opp vektorer som er så riktige som mulig, så benytter BERT seg av to teknikker: 

### Masked LM
 
For en gitt string, f.eks. "Min arbeidsplass er NAV", vil WordPiece f.eks. tokenisere denne til "Min arbeid ##s ##plass er NAV".
Deretter skjules 15% av ordene i stringen, slik at stringen f.eks. blir "Min arbeid ##s [MASK] er NAV". 
Av disse 15%, så vil igjen 80% av de "maskede" ordene forbli maskert, mens 10% vil bli erstattet av et random ord, mens 10% vil være det originale ordet. 
Teksten fores så gjennom enkoderen, hvor modellen vil prøve å predikere det maskerte ordet basert på de omkringliggende ordene. 
Fordelen med dette er naturligvis at en ikke trenger supervised data; modellen lager sine egne ground-truths ved å skjule et ord for så å vise det for seg selv igjen, for så å tilbake-propagere feilen tilbake (softmax på prikkproduktet mellom embeddings og output vectors). 

![MASKED LM](https://miro.medium.com/max/1400/0*ViwaI3Vvbnd-CJSQ.png)

### Next Sentence Prediction

Modellen trenes også opp ved å prøve å predikere hvorvidt to etterfølgende setninger hører sammen eller ikke. Dette gjør den ved å i 50% av tilfellene hente ut to setninger som etterfølger hverandre, mens den i resterende 50% sampler setning 2 random fra resten av dataen. Ulempen med dette er at alle setninger for en gitt treningsbatch må være like lange. 
For å overkomme alt dette innføres det egne spesielle tokens, som f.eks. sier noe om en token tilhører setning 1 eller setning 2, om det er en padding token (gjøre setningene like lange), egne tokens som sier om det er starten av setningen, separeringstokens osv.  

![Next sentence prediction](https://miro.medium.com/max/1400/0*m_kXt3uqZH9e7H4w.png)

### 

Når modellen så trenes opp, så minimeres tapet både med hensyn på Masked LM og på Next Sentence Prediction oppgavene. 




Litt om multilingual BERT:

1. Trent på CASED - dvs. både store og små bokstaver.
2. Trent på WordPieceTokenizer, dvs. må den benyttes (prøv å gjør mest mulig gjennom huggingface), med vocab size 119547 tokens. 
3. Hidden size = 768, input size = 512. Sjekk muligheten for å gjøre nettet mindre.
4. En del unused tokens, og tokens som burde vært der men som ikke er der (f.eks. deles "hei" opp i "h" og "##ei". Se på muligheten for å endre dette/benytte seg av unused tokens. Dette kan gjøres ved å endre [UnusedX] tokens :) 

