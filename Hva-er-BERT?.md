BERT (Bidirectional Encoder Representations from Transformers) is a new NLP model that utilizes unsupervised learning on huge amount of texts to build a language model. This pre-trained model can be used on various applications, such as text-classification, question-answering, semantic-analysis, named-entity recognition, multiple-choice and more. The pre-trained model can with just a few epochs be turned into a fine-tuned model capable of performing very well on specific tasks. To show the capability of a pre-trained model, BERT is trained on masked words and whether or not two sequences of texts are logically dependant.

This pre-trained model can for instance predict masked words, e.g:
"Hovedstaden i Norge er [MASK]" -> (("Oslo", 0.42), ("Bergen", 0.03), ("Stavanger", 0.024))

Or it can with some probability predict whether or not two sentences logically belong together:
"Mannen dro på restaurant.", "Han spiste kjøtt." -> 0.9234
"Mannen dro på restaurant.", "Kjøtt er noe mennesker spiser." -> 0.323