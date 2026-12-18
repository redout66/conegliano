# Geoportale Cartografico Catastale - Agenzia delle Entrate, Comune di Conegliano (C957)

Verifica del 18/12/2026 08:01 (ora di Roma).

## Servizio WMS pubblico

- GetCapabilities: https://wms.cartografia.agenziaentrate.gov.it/inspire/wms/ows01.php?SERVICE=WMS&REQUEST=GetCapabilities -> HTTP 200, 27271 byte (copia salvata in wms_getcapabilities.xml).
- Layer dichiarati: WMS, Cartografia_Catastale, default, province, default, CP.CadastralZoning, default, acque, default, strade, default, CP.CadastralParcel, default, fabbricati, default, vestizioni, default, codice_plla, default, simbolo_graffa, default, copyright, default.
- Condizioni d'uso dichiarate: Fees=CC BY 4.0; AccessConstraints=Dato pubblico.

## Cosa e' scaricabile e cosa no

- Il WMS e' un servizio di visualizzazione: restituisce immagini delle mappe (GetMap) e informazioni puntuali (GetFeatureInfo), non i file vettoriali delle particelle. Si puo' usare da QGIS o da un visualizzatore, indicando il codice comune C957, foglio e particella.
- Esiste pero' un servizio pubblico di **download massivo** (bulk download, open data CC BY 4.0): https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale . Fornisce le particelle in formato vettoriale GML (XML), aggiornate semestralmente, aggregate per comune e compresse in ZIP a livello regionale o nazionale (accesso dal pulsante "Accedi al servizio" della pagina). Per Conegliano (C957) i dati vanno quindi estratti dall'archivio regionale del Veneto. Questo archivio NON e' stato scaricato in questo passaggio: va valutato prima della routine delle 15:30 se serve e quanto pesa.
- Valore probatorio: la cartografia catastale e le visure servono a fini fiscali e di individuazione; NON provano la proprieta'. La titolarita' si accerta con i registri immobiliari (Servizio di pubblicita' immobiliare), gli atti notarili e la continuita' delle trascrizioni.

### Link trovati su https://www.agenziaentrate.gov.it/portale/schede/fabbricatiterreni/consultazione-cartografia-catastale/servizio-consultazione-cartografia (HTTP 200)

- Protezione dati personali -> https://www.agenziaentrate.gov.it/portale/protezione-dati-personali-informativa-trattamento
- Sicurezza dei dati -> https://www.agenziaentrate.gov.it/portale/sicurezza-dei-dati
- Direttiva INSPIRE -> https://www.agenziaentrate.gov.it/portale/schede/fabbricatiterreni/consultazione-cartografia-catastale/inspire-consultazione-cartografia
- Direttiva OPEN DATA -> https://www.agenziaentrate.gov.it/portale/open-data
- Consultazione cartografia catastale - WMS -> https://www.agenziaentrate.gov.it/portale/schede/fabbricatiterreni/consultazione-cartografia-catastale/servizio-consultazione-cartografia
- Download massivo cartografia catastale -> https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale
- Statistiche sull'uso del servizio WMS -> https://geoportale.cartografia.agenziaentrate.gov.it/age-inspire/srv/ita/catalog.search#/statistiche?scrollTo=#statistiche-WMS
- Servizio di Consultazione della cartografia catastale - Web Map Service (WMS) -> https://www.agenziaentrate.gov.it/portale/documents/d/guest/documentazione-descrittiva-del-servizio-di-consultazione-della-cartografia-catastale-20260303
- Portale INSPIRE UE -> http://inspire.ec.europa.eu/
- Geoportale INSPIRE UE -> http://inspire-geoportal.ec.europa.eu/
- Repertorio Nazionale dei Dati Territoriali -> http://www.rndt.gov.it/RNDT/
- Catalogo Nazionale degli Open Data -> https://www.dati.gov.it/
- Correzione dati catastali -> https://www1.agenziaentrate.gov.it/servizi/VariazioniCatasto/

### Link trovati su https://geoportale.cartografia.agenziaentrate.gov.it/ (HTTP 200)

- clicca qui -> https://geoportale.cartografia.agenziaentrate.gov.it/age-inspire/srv/eng/catalog.search.nojs

