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

## Apparato Critico
è possibile compilare un apparato critico composito da annotazioni interne al testo e note

## Commento
attualmente il commento prevede una serie di div con un subtype:
* Analisi Linguistica
 * Grafia
 * morfologia
 * lessico
* Commento
`<div type="commentary">`
                `<div type="textpart" subtype="linguistica"><head>ANALISI LINGUISTICA</head>`
`<div type="textpart" subtype="grafia">`
        `<head>Grafia e fonologia:</head></div>                        `
                     `<div type="textpart" subtype="morfosintassi">   <head>Morfologia e sintassi</head> `
`</div>    `
                        `<div type="textpart" subtype="lessico"><head>Lessico</head>`
                      `</div>`
                        `</div>`
                        
                        `<div type="textpart" subtype="commentary"><head>COMMENTO</head>`
`</div>`
`</div>`

## Nomi di persone

## Nomi di luogo

## Lemmi