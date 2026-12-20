# Star Citizen — Traduzione Italiana Non Ufficiale

Localizzazione italiana per **Star Citizen LIVE 5.0.0**, build **13468618**.

Include un installer Windows standalone in un unico file con backup automatico, ripristino e gestione intelligente degli aggiornamenti.

> [!NOTE]
> **Traduzione fan non ufficiale e non commerciale.** Il progetto non è approvato, sponsorizzato o affiliato a Cloud Imperium Games o Roberts Space Industries.

---

## 🚀 Guida Rapida all'Installazione

### 1. Scarica l'installer
Scarica l'eseguibile verificato più recente:  
👉 [**Download Diretto (GitHub Releases)**](https://github.com/Sici29/SC-Italian-Translation/releases/latest)

File: `StarCitizen_Traduzione_Italiana_5.0_R1.exe`

### 2. Chiudi gioco e launcher
Assicurati che **Star Citizen** e **RSI Launcher** siano completamente chiusi.

### 3. Avvia e installa
Fai doppio clic su `StarCitizen_Traduzione_Italiana_5.0_R1.exe` e premi **Invio**.

L'installer si occuperà di tutto:
- Rileva automaticamente la cartella `LIVE` del gioco;
- Crea un backup di sicurezza dei file originali;
- Installa il testo in italiano mantenendo l'audio originale in inglese;
- Preserva le tue impostazioni grafiche e comandi in `user.cfg`.

Avvia normalmente il gioco da **RSI Launcher**!

---

## ✨ Caratteristiche Principali

- **Catalogo completo:** 94.907 chiavi nella LIVE verificata, con dialoghi, missioni, interfaccia e descrizioni in italiano.
- **Glossario Vincolante:** Oltre 4.800 voci codificate per garantire coerenza terminologica assoluta tra veicoli, armi, equipaggiamento e interfacce.
- **Nomi riconoscibili nelle guide:** Le denominazioni inglesi di stazioni, luoghi, modelli, livree, equipaggiamenti ed eventi facilitano la ricerca nelle mappe e nelle guide.
- **Verifica della build:** La 5.0-R1 è verificata sulla LIVE `5.0.0` (change `13468618`). Per altre build l'installer confronta l'impronta del catalogo inglese. Se il catalogo differisce, il menu può proporre una modalità provvisoria con le chiavi note in italiano e quelle nuove in inglese.
- **Ripristino Sicuro (Rollback Atomico):** Puoi tornare alla lingua originale in qualsiasi momento tramite il menu dell'installer (opzione `2`), ripristinando fedelmente i file precedenti.
- **Aggiornamento Automatico Integrato:** All'avvio, l'installer verifica su GitHub se esiste una nuova revisione e può aggiornarsi in un clic con convalida SHA-256 integrata.

---

## ❓ Risoluzione Problemi e Domande Frequenti

<details>
<summary><strong>L'installer non trova automaticamente la cartella del gioco</strong></summary>

Se Star Citizen è installato su un'unità secondaria o un percorso personalizzato, scegli l'opzione `4` nel menu dell'installer oppure seleziona la cartella `LIVE` contenente `Data.p4k` e `Bin64`.

Percorso standard di riferimento:
```text
C:\Program Files\Roberts Space Industries\StarCitizen\LIVE
```
Il percorso verificato viene memorizzato per gli aggiornamenti futuri.
</details>

<details>
<summary><strong>Avviso di Microsoft Defender SmartScreen</strong></summary>

Essendo un software fan non commerciale distribuito gratuitamente, l'eseguibile non dispone di un certificato a pagamento.  
Se Windows visualizza l'avviso SmartScreen:
1. Clicca su **Ulteriori informazioni**;
2. Verifica che l'impronta SHA-256 corrisponda a quella pubblicata nella release;
3. Clicca su **Esegui comunque**.
</details>

<details>
<summary><strong>Come ripristinare i file di gioco originali</strong></summary>

1. Chiudi Star Citizen e RSI Launcher;
2. Riapri l'installer;
3. Digita `2` e premi **Invio**.  
L'installer rimuoverà la traduzione ripristinando il backup originale attivo. I tuoi parametri grafici e di sistema in `user.cfg` rimarranno intatti.
</details>

<details>
<summary><strong>Cosa rimane intenzionalmente in inglese?</strong></summary>

Per preservare l'immersione, la compatibilità con le guide online e il corretto funzionamento del motore di gioco:
- Nomi propri di corpi celesti, città, stazioni spaziali e cosmoporti (es. *August Dunlow Spaceport*, *Area18*, *Orison*);
- Nomi canonici di aziende, fazioni e organizzazioni (*Crusader Industries*, *Drake Interplanetary*, *Nine Tails*);
- Modelli di navi, livree ed edizioni (*Cutlass Black*, *Sabre Raven EX*);
- Comandi della console di gioco e comandi chat preceduti da barra (es. `/partyinvite`, `r_displayinfo`).
</details>

---

## 🔍 Dettagli Tecnici e Stato Release

<details>
<summary><strong>Stato e Impronte SHA-256 (Release 5.0-R1)</strong></summary>

- **Versione Client LIVE verificata:** `5.0.205.33738` (branch `sc-alpha-5.0.0`, change `13468618`)
- **Copertura del catalogo:** `94.907 / 94.907` chiavi
- **Delta dalla 4.10.3-13220821:** 3.703 aggiunte, 154 rimosse, 174 modificate, 91.030 invariate (3.877 / 3.877 revisionate)
- **Stato editoriale:** 93.981 approvate, 636 integrazioni, 114 tecniche e 176 vuote
- **Verifiche e QA:** 7/7 test editoriali/tecnici, 15/15 controlli dell'installer e prova end-to-end dell'EXE su LIVE simulata (incluse scelte `1`, `Invio` e ripristino dal menu).

| File | Dimensione | SHA-256 |
| :--- | :--- | :--- |
| **Sorgente LIVE inglese** | 11.304.293 B | `2F95FAD1BAD4E2607015D470A1AEBD1A8F724D815CAB890E3A93BE056D914424` |
| **Payload italiano** | 12.063.281 B | `62D2C20E84FEBBEA4992A54DDEAFC337169D3BF8EAD90CB507FCE6C4A0E625B4` |
| **Installer EXE (5.0-R1)** | 17.363.254 B | `9EAB428B3EAB3E478FB41FA54772848CCCAB3D7684F48BF6FF830BA5F9443F43` |

</details>

<details>
<summary><strong>Informazioni per Traduttori e Sviluppatori</strong></summary>

La struttura pubblica del repository comprende:
- `translation/`: payload italiano installabile e configurazione `user.cfg`;
- `glossary/`: database terminologico vincolante (`glossario.csv`);
- `docs/`: linee guida editoriali e convenzioni stilistiche;
- `tools/`: codice sorgente Python dell'installer e modulo [StarBreaker 0.3.2](https://github.com/diogotr7/StarBreaker) (licenza MIT);
- `tests/`: test automatici di installazione, regressione e integrità.

Per compilare autonomamente l'eseguibile:
```powershell
python -m pip install -r requirements-build.txt
.\tools\build_installer.ps1
```
</details>

---

## 🤝 Contribuire e Segnalare Errori

Hai notato un refuso, una frase poco naturale o un testo fuori posto?
- Apri una [**Issue su GitHub**](https://github.com/Sici29/SC-Italian-Translation/issues) includendo uno screenshot e il luogo in cui compare il testo.
- Consulta [CONTRIBUTING.md](CONTRIBUTING.md) per i criteri di segnalazione.
- Metti una **stella ⭐ al repository** per supportare il progetto e condividerlo con la community italiana!

---

## ⚖️ Note Legali

Questo è un progetto fan non ufficiale, gratuito e non commerciale.  
Star Citizen, Squadron 42 e tutti i relativi loghi, marchi, personaggi, navi e contenuti appartengono a Cloud Imperium Games e Roberts Space Industries.  
Per l'utilizzo è richiesta una copia legittima di Star Citizen. Visita il sito ufficiale: [robertsspaceindustries.com](https://robertsspaceindustries.com/).
