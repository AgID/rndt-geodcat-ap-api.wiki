L&#39;API di RNDT per l&#39;implementazione di GeoDCAT-AP consente di trasformare i metadati dei dati documentati secondo il profilo italiano, dallo standard ISO TS 19139 allo standard DCAT-AP/DCAT-AP_IT (estensione italiana di DCAT-AP) utilizzato per i dati aperti.

L&#39;API accetta sia richieste CSW (GET e POST) che richieste REST e restituisce i metadati in formato RDF/XML o JSON-LD.

## Istruzioni per l'utilizzo

Di seguito alcune istruzioni su come utilizzare l&#39;API.

### Sezione superiore: richieste GET

<p align="center">
  <img width="533" height="650" alt="geodcat-ap-homepage" src="https://github.com/AgID/rndt-geodcat-ap-api/blob/master/images/geodcat-ap-it_homepage.png">
</p>

La sezione consente di inserire una richiesta nell&#39;area di testo e di impostare i parametri riportati nella seguente tabella (tra parentesi il valore da utilizzare nell&#39;URL dell&#39;API che appare nell&#39;area di testo inferiore).

| **Parametro** | **Descrizione** | **Valori possibili** | *Note** |
| --- | --- | --- | --- |
| Trasformazione di output (_outputTranformation_) | Il profilo da utilizzare per la trasformazione. | GeoDCAT-AP\_IT (_geodcatap\_it_) | comprende la codifica per **tutti** i metadati. |
||| DCAT-AP\_IT (_dcatap\_it_) | comprende la codifica dei **soli** metadati che hanno una corrispondenza con le proprietà di DCAT-AP\_IT |
||| GeoDCAT-AP (_extended_) | comprende la codifica per **tutti** i metadati con riferimento a INSPIRE e il core ISO 19115 (non include quindi le estensioni italiane) |
||| DCAT-AP (_core_) | comprende la codifica dei **soli** metadati che hanno una corrispondenza con le proprietà di DCAT-AP (non include quindi le estensioni italiane). |
| Formato di input (_inputFormat_) | Tipo di richiesta con riferimento all&#39;interfaccia. | CSW |
||| REST |
| Formato di output (_outputFormat_) | Formato dei dati restituiti dall&#39;API | RDF/XML (xml) |
||| JSON-LD (json) |

#### Richiesta CSW GET

1. Inserire nell&#39;area di testo l&#39;URL di una richiesta CSW che restituisce record di tipo ISO 19139 e impostare i parametri come indicato innanzi.
2. Premere, quindi, il tasto **Trasforma**.

**NOTE**

La tipologia di richiesta CSW supportata è solo GetRecords.

È necessario che nella richiesta CSW sia indicato il seguente schema di output (parametro _outputSchema_) http://www.isotc211.org/2005/gmd

#### Richiesta REST

Le richieste REST ammesse sono quelle coerenti con le API del RNDT. Informazioni utili per la composizione delle richieste REST sono disponibili nella [pagina dedicata alle API REST](https://geodati.gov.it/geoportale/strumenti/api-rest).

I passi da seguire per l'utilizzo dell'API GeoDCAT-AP con le richieste REST sono i seguenti:

1. Inserire nell&#39;area di testo la richiesta REST senza includere il server (es. _http://geodati.gov.it/RNDT/rest/find/document_) e impostare i parametri come indicato innanzi. In questo caso, i valori ammissibili per il parametro &quot;_Trasformazione di output_&quot; sono solo &quot;_GeoDCAT-AP\_IT_&quot; o &quot;_DCAT-AP\_IT_&quot;.
2. Premere, quindi, il tasto **Trasforma**.

In alternativa, è possibile ottenere l&#39;URL della richiesta REST dalla pagina della [ricerca dettagliata](https://geodati.gov.it/geoportale/ricerca-dettagliata) seguendo i seguenti passi:

1. Impostare i criteri di ricerca di interesse;
2. Cliccare sul tasto &quot;Anteprima&quot;;
3. Nell&#39;elenco dei risultati, cliccare sull&#39;icona <img width="17" height="16" alt="rest-link" src="https://github.com/AgID/rndt-geodcat-ap-api/blob/master/images/link.png"> che appare in alto a destra;
4. Copiare l&#39;URL della richiesta;
5. Decodificare l&#39;URL utilizzando appositi tool (per es. l&#39;_URL encoder/decoder_ disponibile qui: [https://meyerweb.com/eric/tools/dencoder/](https://meyerweb.com/eric/tools/dencoder/));
6. Copiare la richiesta decodificata e incollare solo la parte dell&#39;URL dopo il simbolo &quot;?&quot; nell&#39;area di testo.

#### URL della richiesta GeoDCAT-AP

A prescindere dal tipo di richiesta (CSW o REST), nell&#39;area di testo inferiore, viene reso disponibile l&#39;URL della richiesta all&#39;API GeoDCAT-AP avente il formato riportato nell'esempio seguente:

```html
https://geodati.gov.it/geodcat-ap_it/index.php?outputTransformation=dcatap_it&amp;inputFormat=CSW&amp;outputFormat=JSON&amp;src=...
```

Nell&#39;URL è presente un altro parametro, _src_, non riportato nella tabella di cui sopra. Esso contiene la richiesta (CSW o REST), inserita nell&#39;area di testo.

### Sezione inferiore: richieste POST

<p align="center">
  <img width="529" height="236" alt="geodcat-ap-homepage-post" src="https://github.com/AgID/rndt-geodcat-ap-api/blob/master/images/geodcat-ap-it_homepage-post.png">
</p>

1. Inserire nell&#39;area di testo la richiesta CSW POST e impostare i parametri come indicato per la sezione superiore. Anche in questo caso, i valori ammissibili per il parametro &quot;_Trasformazione di output_&quot; sono solo &quot;_GeoDCAT-AP\_IT_&quot; o &quot;_DCAT-AP\_IT_&quot;. Non compare, inoltre, il parametro &quot;_Formato di input_&quot; in quanto l&#39;unico valore possibile sarebbe &quot;_CSW_&quot;.
2. Premere il tasto **Trasforma**.

**NOTA**

Come per il metodo GET, la tipologia di richiesta CSW supportata è solo GetRecords.

Anche in questo caso, è necessario che nella richiesta CSW sia indicato il seguente schema di output (parametro _outputSchema_) http://www.isotc211.org/2005/gmd


