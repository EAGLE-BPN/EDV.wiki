[struttura della scheda](https://github.com/EAGLE-BPN/EDV/blob/master/documentazione/Modello%20Scheda%20EDV01.docx) (riferimento per output di base e per codifica delle informazioni)

## Lingua dell'iscrizione
[pagina con le istruzioni dettagliate su come fare](http://www.stoa.org/epidoc/gl/latest/supp-language.html) 
per ora alfabeto e lingua sono segnalati nella lista delle lingue e distinti con un attributo @rend
`                <language ident="la" rend="alphabet">Latino</language>
                <language ident="it-abru" rend="used">Area mediana - abruzzese</language>`

## Vocabolari controllati
* sono presenti vocabolari controllati per
 * lingua
 * materiale
 * funzioni
 * stato di conservazione
* gli ultimi tre possono essere allineati a vocabolari di EAGLE
* ulteriori link a vocabolari controllati possono essere aggiunti per la tecnica di esecuzione e il tipo di supporto

## Bibliografia
La bibliografia nei file di esempio è fornita abbreviata e prevede dunque una bibliografia master unica. Questa può essere convertita in modo automatico a TEI o Zotero e aggiornata online

## Immagini
Al momento non sono disponibili immagini da caricare online e linkare o da archiviare e collegare
Immagini note vengono segnalate con un commento per futuri sviluppi

## Apparato Critico
è possibile compilare un apparato critico composito da annotazioni interne al testo e note

## Commento
attualmente il commento prevede una serie di div con un subtype:
* Analisi Linguistica
 * Grafia
 * morfologia
 * lessico
* Commento

## Nomi di persone
nella descrizione
* `@type="autore"` per l'autore dell'iscrizione
* `@type="committente"` per il committente dell'opera

## Nomi di luogo

* dove il luogo di provenienza originale è identico al luogo di ritrovamento, duplichiamo l'informazione sia in `origPlace `che in `provenance[@type="found"]`
* in `provenance[@type="found"]` il luogo esatto di conservazione o ritrovamento viene marcato con un semplice `placeName `senza `@type` o `@ref` per ora.
* niente `placeName` per la provincia


## Note sulla costituzione del testo
Note relative alla costituzione del testo, per esempio se è stato trascritto solo dalle foto e come, vengono messe in `creation`

## riferimenti interni al file 
`ref`

## Lemmi

## Titolo dell'opera
*`title[@type="workofart"]` e.g. : Storie della vita di San Francesco
*titoli di parti dell'opera, come dei pannelli nella basilica di San Francesco vengono inseriti come `head` nei div[@subtype='xxxx']

## Bibliografia
* Zotero Master biblio da fare
* alcuni identificatori sono già stati inseriti 

## Punti separativi
`g[@type='punto']`