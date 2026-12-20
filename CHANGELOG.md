# Registro delle versioni

## 5.0 — Revisione 1

- Aggiornata la localizzazione alla LIVE `5.0.0` (*Alpha 5.0: New Horizons*), build `5.0.205.33738`, branch `sc-alpha-5.0.0`, change `13468618` (aggiornamento del 20/12/2026).
- Portata la copertura a **94.907 chiavi**: 93.981 approvate manualmente, 636 integrazioni manuali prive di sorgente inglese, 114 non traducibili e 176 intenzionalmente vuote (**100,00% di copertura manuale**).
- Rispetto alla 4.10.3-13220821: **3.703 chiavi aggiunte, 154 rimosse, 174 modificate e 91.030 invariate**. Tutte le **3.877 chiavi aggiunte o modificate** sono state revisionate in 6 lotti dedicati.
- Principali contenuti tradotti e aggiornati:
  - Nuovi toponimi procedurali Starchitect (1.417 chiavi mantenute in originale per compatibilità con mappe, coordinate e guide).
  - Missioni e contratti di Nyx e del nuovo sistema di bacheche (`Local`, `Hockrow`, `EckhartSecurity`, `Adagio`, `Covalex`, `BitZeros`, `CB_URWG`, `Northrock`, `Vaughn`, `LingFamily`, `Shubin`, `FTL`, `Cornerstone`, `Headhunters`, `RedWind`, `BHG`, `MWCH01`, `MWPrologue`, `TheCollector`/Wikelo).
  - Dialoghi di Tessa Banister (ICC), terminali Starchitect, bacheche contratti (`MB_*`), montacarichi, opzioni Telemetria di gioco e modalità cinema VR.
  - Nuovi veicoli, moduli, livree, componenti, armi, fabbricatori e progetti (`BP_*`), più armature, tute, abbigliamento e merci (`Gatala Fungi`, `Lumborb Pod`, `Pouchweed`).
  - Ripristinata e mantenuta la coerenza dei nomi canonici inglesi di luoghi, navi, livree, edizioni e fazioni secondo la guida stilistica.
- Allineato l'installer al branch `sc-alpha-5.0.0` e change `13468618` (inclusi i fix della 4.10-R6 per il menu interattivo).
- SHA-256 sorgente inglese: `2F95FAD1BAD4E2607015D470A1AEBD1A8F724D815CAB890E3A93BE056D914424`.
- SHA-256 payload italiano: `62D2C20E84FEBBEA4992A54DDEAFC337169D3BF8EAD90CB507FCE6C4A0E625B4`.
- SHA-256 installer: `9EAB428B3EAB3E478FB41FA54772848CCCAB3D7684F48BF6FF830BA5F9443F43`.

## 4.10 — Revisione 6

- Corretto l'errore `'WindowsPath' object has no attribute 'strip'` quando si avvia l'installazione dal menu con `1` o con `Invio`.
- Collaudati installazione e ripristino dal menu con un percorso contenente spazi e una traduzione precedente già presente.
- Il catalogo italiano è identico alla R5 e include le denominazioni inglesi ripristinate per mappe e guide.

## 4.10 — Revisione 5

- Ripristinate le denominazioni inglesi in 989 voci. Interventi su stazioni, destinazioni, modelli, livree, oggetti, organizzazioni, eventi e incarichi unici per facilitarne la ricerca nelle guide.
- Secondo passaggio sui collegamenti tra mappa e missioni, incluse le piattaforme di Orison e i nomi dei siti ASD.
- Confrontate tutte le 91.358 chiavi con la LIVE 4.10.3, build `13220821`. Verificati tag, variabili, installazione e ripristino.

## 4.10 — Revisione 4

- Aggiornata la localizzazione a Star Citizen LIVE 4.10.3, change `13220821`, versione interna `4.10.201.48085`.
- Revisionate 513 chiavi tra nuove e modificate, con aggiornamenti per IAE 2956, incarichi InterSec, navi, equipaggiamenti e terminali veicoli.
- Allineato l'installer al catalogo verificato della nuova LIVE. Verificati installazione, backup e ripristino su una LIVE di prova.

## 4.10 — Revisione 3

- Aggiornata la localizzazione alla LIVE `4.10.2`, build `4.10.197.2878`, branch
  `sc-alpha-4.10.2`, change `12913470` (aggiornamento del 18/10/2026).
- Portata la copertura a **90.946 chiavi**: 90.020 approvate manualmente, 636
  integrazioni manuali prive di sorgente inglese, 114 non traducibili e 176
  intenzionalmente vuote (**100,00% di copertura manuale umana**).
- Rispetto alla 4.10-R2: **521 chiavi aggiunte, 12 rimosse, 56 modificate e 90.369
  invariate**. Tutte le **577 chiavi aggiunte o modificate** sono state tradotte
  e revisionate professionalmente in 4 lotti dedicati.
- Nuovi contenuti tradotti:
  - Evento IASI (Intergalactic Aerospace Science Institute), missioni scientifiche,
    incarichi di rifornimento, ricompense e distintivi.
  - Nuove armi, strumenti ed equipaggiamenti (fucile S71 Infrared, mitra P8-SC Echo,
    fucile a pompa R97 Runic e Ravager-212 Infrared, cecchino Atzkav Starwalker,
    mitragliatrice F55 Shadowflux, modulo Cambio-II Glacier SRT, raggio traente MaxLift-II Keelback).
  - Nuove armature e tute (serie Zeus Exploration Keelback/Echo/Glacier,
    completi Venture Starwalker/Infrared, elmo BUL-H4 Stronghold Nine Tails,
    corazze e zaini Morozov-SH-I / Morozov-CH Kalahari/Galvanic/Headstone,
    linea completa Monolith Heavy Armor Liquidator/Tsunami/Sandhawk/Serpentine/Runic/Blackheart/Shadowflux/Silver Strike/Oubliette).
  - Flight Blade Broad & Rabiee per Aurora Mk II, Mantis, Meteor, Zeus Mk II CL ed ES.
  - Nuovi veicoli RSI Skylark e rinnovata serie Constellation Mk5 (Andromeda, Aquila, Taurus) con relative livree e descrizioni.
  - Nuove ricette di fabbricazione Banu del Collezionista Wikelo e decorazioni per hangar.
- Architettura installer e compatibilità:
  - Riconoscimento nativo del branch `sc-alpha-4.10.2` e change `12913470`.
  - Piena retrocompatibilità con tutte le build del ciclo 4.10 (12519617, 12572603, 12660092).
  - Preservazione differenziale avanzata del file `user.cfg` e backup automatico.
- SHA-256 sorgente inglese:
  `80D0DF503C47CC0E31FE5F841880C03D0FC0A261912169E3482988412FF7E9B1`.
- SHA-256 payload italiano:
  `525833E0DA46E7D279867F211C84CD74862D5C658547DDFFC1C268E6FFC62450`.
- SHA-256 installer:
  `CB5DBF05B2D0A241824FDEAB43D805F279A82CF3A4A491FDBCC011903194F596`.

## 4.10 — Revisione 2

- Aggiornata la localizzazione alla LIVE `4.10`, build `4.10.193.11644`, branch
  `sc-alpha-4.10.0`, change `12660092` (aggiornamento del 17/09/2026).
- Portata la copertura a **90.437 chiavi**: 89.511 approvate manualmente, 636
  integrazioni manuali prive di sorgente inglese, 114 non traducibili e 176
  intenzionalmente vuote (**100,00% di copertura manuale umana**).
- Rispetto alla 4.10-R1: **83 chiavi aggiunte, 9 rimosse, 4 modificate e 90.350
  invariate**. Tutte le **87 chiavi aggiunte o modificate** sono state tradotte
  e revisionate professionalmente in 4 lotti dedicati.
- Nuovi contenuti tradotti: ricompense e distintivi Orison Relief (Tier 1-6),
  processi di raffinazione dettagliati (confronti resa/tempo/costo), nuovi veicoli
  ed equipaggiamenti (Sabre Raven EX, ATLS IKTI Akuma, verniciature esclusive, armi
  e armature), revisione missioni di costruzione e ascensori Orison.
- Architettura installer potenziata:
  - Confronto automatico delle patch supportate vs versione client rilevata.
  - Fallback dinamico all'inglese: in caso di futuri aggiornamenti CIG non ancora
    convalidati, l'installer genera un payload ibrido al volo senza bloccare il gioco.
  - Preservazione differenziale avanzata del file `user.cfg`.
- SHA-256 sorgente inglese:
  `037071E9FC8F402FEE87E76B5CA175F4AE7BEF5CF443A3A89727DB9B139AE2F3`.
- SHA-256 payload italiano:
  `CE0FBEA65B404B7E17293E76F1F1DD28344753239EAA7FDA37B9E2A1F58B492F`.
- SHA-256 installer:
  `282F1ADA8BE89631C81018C5C155F8CADF4406308F6CFB3D3840C6E9EA30B521`.

## 4.10 — Revisione 1

- Aggiornata la localizzazione alla LIVE `4.10`, build `4.10.191.2241`, branch
  `sc-alpha-4.10.0`, change `12519617`, tramite estrazione diretta del
  `global.ini` inglese dal `Data.p4k`.
- Portata la copertura a **90.363 chiavi**: 89.437 approvate manualmente, 636
  integrazioni manuali prive di sorgente inglese, 114 non traducibili e 176
  intenzionalmente vuote.
- Rispetto alla 4.9: **287 chiavi aggiunte, 45 rimosse, 156 modificate e 89.920
  invariate**. Tutte le **443 chiavi aggiunte o modificate** sono state
  revisionate.
- Consolidato il glossario vincolante a **4.743 voci**.
- Confermate **2.066 chiavi UI protette**, riesaminate 79 chiavi condivise e
  normalizzati 22 valori con maiuscole accentate.
- Aggiunto il controllo automatico delle nuove release GitHub all'avvio
  dell'installer, con conferma dell'utente, download HTTPS e verifica di nome,
  dimensione e impronta SHA-256 prima dell'avvio.
- I file già scaricati vengono riutilizzati solo se superano nuovamente tutti i
  controlli; download incompleti o alterati vengono rifiutati.
- Il passaggio dalla R4 alla 4.10-R1 richiede un ultimo download manuale;
  l'aggiornamento integrato sarà disponibile dalla 4.10-R1 in avanti.
- SHA-256 sorgente inglese:
  `7DF68893F0EC8564D9E123024CF06C6C731DD7ACC36B528C7CAA06104AD74E11`.
- SHA-256 payload italiano:
  `96CAB8C9053F2B85D2D2AE2F7A8E231EEE8F993392CF680E36A70ED2C9DFCB08`.

## 4.9 — Revisione 4

- Aggiornate 1.212 chiavi del payload rispetto alla R3: 1.190 revisioni
  editoriali e 22 normalizzazioni tecniche confermate visivamente in gioco.
- Rifiniti naturalezza e lessico di testi non dialogici, descrizioni tecniche,
  contratti, equipaggiamento, terminali e interfacce.
- Corretti testi tagliati o sovrapposti in menu, inventario, Gestione flotta,
  mobiGlas, chioschi, Arena Commander e creazione del personaggio.
- Uniformate le scelte `Online`, `Offline`, `Equipaggiamento`, `Multitool`,
  `Hangar`, `Centro Cargo`, `Area di atterraggio` e `Piattaforma di
  atterraggio`.
- Estesa la protezione delle maiuscole accentate a 2.066 chiavi UI, comprese le
  famiglie dinamiche dei suggerimenti comandi, del frontend e dei terminali
  medici.
- Reso sicuro il ripristino: l'installer utilizza soltanto il backup attivo,
  rifiuta stati vecchi o appartenenti a un'altra installazione e richiede una
  conferma esplicita.
- Confermata la compatibilità con la build `4.9.186.58667`, change `12248363`,
  mediante estrazione diretta della sorgente inglese dal `Data.p4k`.

## 4.9 — Revisione 3

- Reso l'installer compatibile con gli aggiornamenti che non modificano la
  localizzazione inglese, senza dipendere dal solo numero di build.
- Aggiunta la verifica SHA-256 del `global.ini` inglese estratto direttamente
  dal `Data.p4k`: contenuto identico significa compatibilità; contenuto diverso
  blocca l'installazione.
- Verificata la nuova build `4.9.186.58667`, change `12248363`, senza variazioni
  rispetto alle 90.121 stringhe della R2.
- Aggiunta un'icona dedicata basata sul simbolo del gioco, con sfondo
  trasparente e badge italiano ad alta visibilità.
- Incorporato StarBreaker 0.3.2, distribuito con licenza MIT, esclusivamente per
  il controllo locale del file inglese.
- Il testo italiano e il relativo hash restano invariati rispetto alla R2.

## 4.9 — Revisione 2

- Aggiornate 546 stringhe rispetto alla R1; 280 appartengono all'audit UI finale.
- Rifinita la creazione del personaggio e corretti i testi del menu principale e delle impostazioni.
- Eliminati troncamenti e sovrapposizioni in inventario, Gestione flotta e mobiGlas.
- Compattate 27 statistiche dei tooltip e 21 categorie tecniche dell'inventario.
- Normalizzate 187 etichette dei comandi con maiuscole accentate corrette.
- Corretto `Cooldown Timer` in `Tempo di attesa` e `Cooler` in `Refrigeratore`.
- Portato il glossario vincolante a 4.733 voci.

## 4.9 — Revisione 1

- Completata la localizzazione manuale della LIVE 4.9.
- Revisionate integralmente 89.193 stringhe traducibili.
- Consolidato il glossario a 4.690 voci.
- Validato il payload sulla change 12232306 estratta dal gioco installato.
- Aggiunto installer Windows in un unico EXE con backup e ripristino.
- Aggiunti test per integrità, compatibilità, configurazione e conservazione
  delle modifiche successive dell'utente.
