Det er flere utfordringer og svakheter med BERT. Ser man først på utfordringer:


1. Stor modellstørrelse -> flere hundretusen parametre. Lang treningstid, lang fine-tuning tid, men kanskje verst av alt; lang inferens-tid, dvs. tiden det tar å predikere en tekst på en ferdigtrent modell (fort 3 sek/tekst i verste fall). Det er flere måter å løse dette på:

* Mindre modell -> Mindre modell, dvs. mindre input size eller færre lag medfører færre parametre, færre utregninger og raskere inferens
* Multiprosessering -> Inferens kan fint gjøres gjennom multiprosessering, reduserer inferenstid lineært.
* Batch size -> Batch size, dvs. antall tekster som predikeres om gangen, kan settes til 1. Da slipper man padding, iom. at BERT stiller som krav at alle tekster i en gitt batch må være like lange. Dette kan testes ut. Kan også i noen tilfeller gå raskere å øke batch size, dog må padding implementeres. (Padding er å extende en gitt tekst med 0-tall for at den skal matche inputstørrelsen til modellen). 
* Vektorisering -> Ofte benyttes 32-bit floatspresisjon, som øker accuracy men også øker inferenstid. Forward-lag i modellen kan endres til 8-bit integer (PyTorch har egen modul for dette), hvilket reduserer accuracy men reduserer også inferens-tiden, betraktelig!
* En ferdigtrent modell kan også naturligvis skaleres opp på flere servere, øker inferenstid lineært


Svakheter:

1. Lik inputstørrelse -> alle tekster som skal inn må enten paddes (øke til MAX_LEN), eller choppes (senke til MAX_LEN), da modellen forventer alle tekster på like langt format. Dog er snittet av STO-tekstene på rundt 100 ord, så med tokenisering bør en modell med MAX_LEN 256 fungere veldig bra.
2. Lang treningstid -> Som sagt, svært mange lag i modellen. 
3. Krever samme tokenizer som modellen er trent opp på. Ved pre-trening trenes opp en tokenizer som benyttes for å tokenisere tekstene. Hvis ikke samme tokenizer benyttes ved fine-tuning/inferens vil modellen være ubrukelig. 



