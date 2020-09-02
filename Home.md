Litt om multilingual BERT:

1. Trent på CASED - dvs. både store og små bokstaver.
2. Trent på WordPieceTokenizer, dvs. må den benyttes (prøv å gjør mest mulig gjennom huggingface), med vocab size 119547 tokens. 
3. Hidden size = 768, input size = 512. Sjekk muligheten for å gjøre nettet mindre.
4. En del unused tokens, og tokens som burde vært der men som ikke er der (f.eks. deles "hei" opp i "h" og "##ei". Se på muligheten for å endre dette/benytte seg av unused tokens. Dette kan gjøres ved å endre [UnusedX] tokens :) 