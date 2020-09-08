Litt om multilingual BERT:

1. Trent på CASED - dvs. både store og små bokstaver.
2. Trent på WordPieceTokenizer, dvs. må den benyttes (prøv å gjør mest mulig gjennom huggingface), med vocab size 119547 tokens. 
3. Hidden size = 768, input size = 512. Sjekk muligheten for å gjøre nettet mindre.
4. En del unused tokens, og tokens som burde vært der men som ikke er der (f.eks. deles "hei" opp i "h" og "##ei". Se på muligheten for å endre dette/benytte seg av unused tokens. Dette kan gjøres ved å endre [UnusedX] tokens :) 


#### PASTED:
Welcome to the DistilBert-NLP wiki!

Check the pages to the right :) 

To simplify, BERT is just a massive black box with thousands upon thousands of parameters, where the box is fed massive amounts of texts to create context-sensitive word embeddings (i.e. each word (within a given context)) is assigned a vector of dimension X (often 768). 

When the human brain sees a word it has never seen before, it uses the context and the surrounding words to get a better understanding of the meaning of that word. BERT can be seen as doing the same - it learns the type of words that belong together, grammar, and more, just by being fed tons of texts!