Both the Skriv-til-oss dataset and the toppoppgaver-dataset has relatively short texts. Whereas toppoppgaver typically is less than 10 words for each instance, sto-data (3 months, mars, may and june for ARBEID-henvendelser) has the following distribution (x-axis is length of texts, y-axis is number of occurrences)


![Distribution of sto-texts](https://raw.githubusercontent.com/navikt/DistilBert-NLP/master/img/Skjermbilde%202020-08-27%20kl.%2015.51.27.png?token=ALKB2IGUV4VDDVP7CVJUMQS7KD2X4)


Hence, an input width of 256 should be enough to fulfill many of the tasks that are applicable. Furthermore, if texts are longer, it is possible to just split the texts into MAX_LEN segments and infer each subpart of the text.