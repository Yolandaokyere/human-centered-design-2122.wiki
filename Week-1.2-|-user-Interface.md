# User Interface
Marie vindt het niet fijn om naar een Podcast te luisteren omdat zij niet weet of persoon A zin 1 en 2 zegt of, alleen persoon A zin 1 en persoon B zin 2.
Marie gaat goed op de Nederlandse taal. Gebarentaal toevoegen aan de Podcast zou een exta feature kunnen zijn.
* Stap 1 | transcriptie toevoegen aan de podcast 
* Stap 2 | laten zien wie wat zegt in de Podcast -> weergave sprekersidentificatie
Speech-to-text herkent de verschillende sprekers in een audio. Met een parameter kunnen de verschillende sprekers geïdentificeerd worden. 

## Google speech-to-text API
Voor dit project ga ik gebruik maken van de speech-to-text api van Google. De Nederlandse taal wordt door Google ondersteund.  
![2022-04-21 (1)](https://user-images.githubusercontent.com/97689634/164442237-575c87f6-a737-44dd-91ce-1b4d526c3d3c.png)

## Data converteren van een file naar een base64-encoded data
Het audio bestand kan direct worden gelezen mits deze op de Google cloud staan zie -> [asychronisch recognition documentation](https://cloud.google.com/speech-to-text/docs/async-recognize). Omdat dit geld kost gebruik ik een ander methode om de audio files te lezen. Voor deze methode moet ik de data omzetten in base64-formaat.  

## Bronnen
* [speech-to-text-API](https://cloud.google.com/speech-to-text/docs/multiple-voices)
* [cloud storage](https://cloud.google.com/storage/docs/key-terms#buckets)
* [transcribe a audio file with google cloud storage node.js](https://cloud.google.com/speech-to-text/docs/async-recognize#speech_transcribe_async_gcs-nodejs)
* [client libraries npm-google-speech package](https://cloud.google.com/speech-to-text/docs/libraries#client-libraries-install-nodejs)
* [Synchronously transcribe a local file](https://cloud.google.com/speech-to-text/docs/samples/speech-transcribe-sync)
* [base64-format](https://cloud.google.com/speech-to-text/docs/base64-encoding)

