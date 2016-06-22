> [Wiki](Home) ▸ **Verbale di Verifica**

Il Verbale di Verifica è un documento richiesto agli Enti Aderenti per procedere nel workflow di adesione al sistema PagoPA fino alla messa in esercizio dell'infrastruttura di pagamento. Il documento viene distribuito da AgID all'interno della "Procedura per l'abilitazione in esercizio di un Ente Creditore", liberamente scaricabile dal [sito ufficiale del progetto](http://www.agid.gov.it/agenda-digitale/pubblica-amministrazione/pagamenti-elettronici/procedure-adesione-gli-enti-creditori).

Il verbale deve essere prodotto in tre versioni:
* Verifica in ambiente di collaudo con PSP Emulati
* Verifica in ambiente di collaudo con PSP di Controparte
* Verifica in ambiente di pre-esercizio

In questa FAQ vengono dati suggerimenti su come eseguire i test e raccogliere le evidenze richieste utilizzando un'infrastruttura di pagamento realizzata con gli applicativi della suite [Gov4J](http://www.gov4j.it), in particolare [GovPay](https://github.com/link-it/GovPay) e [OpenSPCoop](http://www.openspcoop.org).

* **PE-1: Verifica del software SGPdD tra Partner tecnologico e NodoSPC**
 * [PE-1.1](./verifica/PE-1.1:-Verifica-Autenticazione-e-cifratura): Verifica Autenticazione e cifratura
 * [[PE-1.2]]: Verifica corretto trattamento dei messaggi SOAP previsti dal protocollo applicativo
 * [[PE-1.3]]: Verifica della tracciabilità
* **PE-2: Verifica della coppia di "End-Point" di oggetti GTS tra Partner tecnologico e NodoSPC**
 * [[PE-2.1]]: Verifica autenticazione e cifratura N/A
 * [[PE-2.2]]: Verifica corretto trattamento dei messaggi SOAP previsti dal protocollo applicativo
 * [[PE-2.3]]: Verifica della tracciabilità 
* **FO-1: Funzioni di Front-Office**
 * [[FO.1.1]]: Ricerca e presentazione PSP e/o modalità di pagamento
 * [[FO.1.2]]: Accesso ai dati personali e ricerca pagamenti
* **BO-1 Funzioni di Back-Office**
 * [[BO.1.1]]: Gestione del ciclo di vita del pagamento
* **SU-1 Strutture di supporto**
 * [[SU.1.1]]: Servizio di assistenza utenti
 * [[SU.1.2]]: Tavolo operativo
* **WS-1 Pagamento attivato presso l’Ente Creditore con esecuzione immediata (modello 1)**
 * [[WS-1.1]]: Pagamento con esecuzione immediata con esito positivo
 * [[WS-1.2]]: Pagamento con esecuzione immediata con esito negativo
 * [[WS-1.3]]: Pagamento con esecuzione immediata con RPT rifiutata dal Nodo
 * [[WS-1.4]]: Pagamento con esecuzione immediata con RPT rifiutata dal PSP
 * [[WS-1.5]]: Pagamento con esecuzione immediata con carrello multibeneficiario
* **WS-2 Pagamento attivato presso l’Ente Creditore con esecuzione differita (modello 2)**
 * [[WS-2.1]]: Pagamento con esecuzione differita con esito positivo
 * [[WS-2.2]]: Pagamento con esecuzione differita con esito negativo
 * [[WS-2.3]]: Pagamento con esecuzione differita con RPT rifiutata dal Nodo SPC
 * [[WS-2.4]]: Pagamento con esecuzione differita con RPT rifiutata dal PSP
* **WS-3 Pagamento attivato presso il PSP (modello 3)**
 * [[WS-3.1]]: Pagamento attivato presso PSP con esito positivo
 * [[WS-3.2]]: Pagamento attivato presso PSP con esito negativo
* **WS-4 Funzioni ausiliarie Nodo**
 * [[WS-4.1]]: Interrogazione Catalogo dati informativi
 * [[WS-4.2]]: Richiesta flusso di rendicontazione
 * [[WS-4.3]]: Richiesta flusso di quadratura totali di traffico
 * [[WS-4.4]]: Richiesta di copia di una Ricevuta Telematica
 * [[WS-4.5]]: Richiesta elenco RPT pendenti sul NodoSPC
 * [[WS-4.6]]: Richiesta storno del pagamento 
 * [[WS-4.7]]: Gestione della RT di notifica decorrenza termini
 * [[WS-4.8]]: Gestione del Giornale degli Eventi N/A
 * [[WS-4.9]]: Integrazione del servizio WISP nel Portale dell’EC
