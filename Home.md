# [KORT VERSJON]: Hva er BERT?

For å forenkle, så er BERT kun en gigantisk sort boks med tusenvis på tusenvis av parametre. Boksen fores med enorme mengder med tekster, for å bygge opp kontekst-sensitive word embeddings (dvs. vil hvert ord, i en gitt kontekst, gis en vektor av dimensjon N (ofte 768)). 
Dette samsvarer litt med hvordan hjernen vår fungerer: Når hjernen ser et ord den aldri har sett før, så bruker den konteksten og de omkringliggende ordene for å danne seg en bedre forståelse av ordet. BERT gjør på en måte litt av det samme; den lærer hvilke typer ord som hører sammen, grammatikk, og mer, kun ved å fores store mengder tekst!

# [LANG VERSJON]: Hva er BERT?

BERT bygger på konseptet om Attention og Transformers arkitekturen. 
Attention, kombinert med encoders og decoders, er det som bygger opp en Transformer-blokk, hvor BERT gjerne har 12 eller 24 av disse. 

## Attention: 

Gitt setningene: 

_"Nav er et offentlig selskap i Norge med flere arbeidsområder. Dette inkluderer, men er ikke begrenset til, arbeidsområder som skatt, pensjon, sykepenger, sosialhjelp med mer. Selskapet har flere ansatte."_

Hvordan skal en språkmodell skjønne hva som er konteksten i setningene over? Hva er det "Selskapet" i tredje setning peker tilbake på?
Det er mange ord i setningene, men hvor enkelte ord har større betydning enn andre. Viktigheten av å kunne peke tilbake på kontekst i teksten øker jo lengre og mer komplisert tekstene blir. Det er her konseptet med attention kommer inn, hvor man ved å innføre et ekstra "lag med utregninger" kan lære modellen til å luke ut mindre relevante ord (gitt en kontekst). 

Rent matematisk skjer følgende:

Vanlig RNN:
    h<sub>t</sub> = f(x, h<sub>t-1</sub>)

RNN med attention: 
   h<sub>t</sub> = f(attention(x, h<sub>t-1</sub>), h<sub>t-1</sub>)

fafaf




## Encoders:

## Decoders:



![Transformers Block](https://jalammar.github.io/images/t/transformer_resideual_layer_norm_3.png)

BERT har gjerne 12 eller 24 sånne oppå hverandre, hvor tekster i hvert lag dekodes og enkodes. Det som i prinsippet skjer i hvert steg er følgende: 

## Transformers blokker:






Litt om multilingual BERT:

1. Trent på CASED - dvs. både store og små bokstaver.
2. Trent på WordPieceTokenizer, dvs. må den benyttes (prøv å gjør mest mulig gjennom huggingface), med vocab size 119547 tokens. 
3. Hidden size = 768, input size = 512. Sjekk muligheten for å gjøre nettet mindre.
4. En del unused tokens, og tokens som burde vært der men som ikke er der (f.eks. deles "hei" opp i "h" og "##ei". Se på muligheten for å endre dette/benytte seg av unused tokens. Dette kan gjøres ved å endre [UnusedX] tokens :) 

