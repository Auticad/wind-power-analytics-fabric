# Wind Power Analytics — Microsoft Fabric

> **English summary.** End-to-end data pipeline on Microsoft Fabric for a wind-farm dataset (3 turbines, 10-minute readings): Medallion architecture (Bronze / Silver / Gold), PySpark and Spark SQL notebooks, a Delta Lake star schema (1 fact + 4 dimensions), a daily orchestrated pipeline and Power BI reports on a Fabric semantic model. It is a portfolio project, run on a Fabric trial capacity; the reports are not publicly reachable, so PDF exports and screenshots are included. Source data: third-party training dataset (MIT licence), see [Fonte dei dati](#fonte-dei-dati).

Pipeline dati end-to-end su **Microsoft Fabric** per l'analisi della produzione di energia eolica: architettura Medallion (Bronze → Silver → Gold), star schema in formato Delta, orchestrazione giornaliera e report Power BI collegati a un modello semantico.

**Pagina del progetto:** <https://auticad.github.io/wind-power-analytics-fabric/>

---

## Indice

- [Contesto e domande analitiche](#contesto-e-domande-analitiche)
- [Architettura](#architettura)
- [Pipeline dati](#pipeline-dati)
- [Modello dati (Gold)](#modello-dati-gold)
- [Report Power BI](#report-power-bi)
- [Come riprodurlo](#come-riprodurlo)
- [Fonte dei dati](#fonte-dei-dati)
- [Stato del progetto e limiti noti](#stato-del-progetto-e-limiti-noti)
- [Struttura del repository](#struttura-del-repository)

---

## Contesto e domande analitiche

Il dataset descrive la produzione di un parco eolico di **3 turbine** (A, B, C; capacità nominale 2.200, 2.000 e 2.500 kW) in 3 siti con coordinate negli Stati Uniti. Le rilevazioni sono ogni 10 minuti e comprendono velocità e direzione del vento, stato operativo ed energia prodotta.

Il modello dati è pensato per rispondere a queste domande:

- Qual è la produzione per turbina, per regione e per fascia oraria?
- Che relazione c'è tra velocità del vento ed energia prodotta?
- Come si distribuisce la direzione del vento per turbina?
- Quali turbine rendono di più rispetto alla capacità installata?
- Quanto tempo trascorre ogni turbina in stati diversi da *Online*?

Con i 16 giorni di dati oggi presenti **non è valutabile la stagionalità**: serve un arco temporale più lungo.

---

## Architettura

```mermaid
flowchart LR
    SRC["Fonte dati<br/>CSV giornalieri su GitHub"]
    subgraph FABRIC["Microsoft Fabric · workspace WindPowerAnalitics"]
        direction LR
        NB1["NB_Get_Daily_Data_Python<br/>ingestione incrementale"]
        BR[("LH_Wind_Power_Bronze<br/>dati grezzi")]
        NB2["NB_Bronze_To_Silver_<br/>Transformations (Python / SQL)"]
        SI[("LH_Wind_Power_Silver<br/>dati puliti")]
        NB3["NB_Silver_To_Gold_<br/>Transformations_Python"]
        GO[("LH_Wind_Power_Gold<br/>star schema")]
        SM["SM_Wind_Turbine_Power<br/>modello semantico"]
        R1["RPT_Wind_Turbine_<br/>Power_Analysis"]
        R2["RPT_Wind_Turbine_<br/>Direction_Analysis"]
        NB1 --> BR --> NB2 --> SI --> NB3 --> GO --> SM
        SM --> R1
        SM --> R2
    end
    SRC --> NB1
```

### Orchestrazione

La pipeline `PL_Orchestration` esegue in sequenza i tre notebook e poi aggiorna il modello semantico. Lo screenshot nella sezione [Report Power BI](#screenshot) mostra la pianificazione giornaliera alle 07:00 (fuso UTC+01:00) a partire dal 30/05/2026.

```mermaid
flowchart LR
    T(["Pianificazione<br/>ogni giorno alle 07:00"]) --> A1["1 · Ingestione giornaliera<br/>(notebook)"]
    A1 --> A2["2 · Bronze → Silver<br/>(notebook)"]
    A2 --> A3["3 · Silver → Gold<br/>(notebook)"]
    A3 --> A4["4 · Aggiornamento<br/>modello semantico"]
```

---

## Pipeline dati

| Passo | Notebook | Linguaggio | Che cosa fa |
|-------|----------|------------|-------------|
| Ingestione | `NB_Get_Daily_Data_Python` | Python / PySpark | Scarica il CSV del giorno successivo all'ultima data presente e lo accoda al Bronze |
| Bronze → Silver | `NB_Bronze_To_Silver_Transformations_Python` | PySpark | Pulizia, arrotondamenti, estrazione di data e ora, fascia oraria (`time_period`) |
| Bronze → Silver | `NB_Bronze_To_Silver_Transformations_SQL` | Spark SQL | Versione SQL delle stesse trasformazioni |
| Silver → Gold | `NB_Silver_To_Gold_Transformations_Python` | PySpark | Crea le 4 dimensioni e la tabella dei fatti in formato Delta |

L'ingestione è **incrementale**:

```mermaid
flowchart TD
    A["Legge la tabella wind_power<br/>nel Bronze Lakehouse"] --> B["Trova la data più recente"]
    B --> C["Calcola il giorno successivo"]
    C --> D["Scarica AAAAMMGG_wind_power_data.csv<br/>dal repository sorgente"]
    D --> E["Accoda i dati al Bronze<br/>(Delta, mode append)"]
```

Il passaggio Bronze → Silver riscrive l'intera tabella Silver (`overwrite`) e anche le tabelle Gold vengono riscritte per intero. Dettagli in [`docs/transformations.md`](docs/transformations.md), [`docs/architecture.md`](docs/architecture.md) e [`docs/power_automate_flows.md`](docs/power_automate_flows.md) (flussi Power Automate per l'avvio dei notebook e gli avvisi).

---

## Modello dati (Gold)

Star schema in `LH_Wind_Power_Gold`: 1 tabella dei fatti e 4 dimensioni, tutte Delta. Nel modello semantico le quattro relazioni sono dalla dimensione (lato 1) alla tabella dei fatti (lato molti).

```mermaid
erDiagram
    dim_date ||--o{ fact_wind_power : "date_id"
    dim_time ||--o{ fact_wind_power : "time_id"
    dim_turbine ||--o{ fact_wind_power : "turbine_id"
    dim_operational_status ||--o{ fact_wind_power : "status_id"

    fact_wind_power {
        int production_id PK
        datetime date_id FK
        string time_id FK
        int turbine_id FK
        int status_id FK
        double wind_speed
        string wind_direction
        double energy_produced
    }
    dim_date {
        datetime date_id PK
        int day
        int month
        int quarter
        int year
    }
    dim_time {
        string time_id PK
        int hour_of_day
        int minute_of_hour
        int second_of_minute
        string time_period
    }
    dim_turbine {
        int turbine_id PK
        string turbine_name
        int capacity
        string location_name
        double latitude
        double longitude
        string region
    }
    dim_operational_status {
        int status_id PK
        string status
        string responsible_department
    }
```

Unità: `wind_speed` in m/s, `energy_produced` in kWh, `capacity` in kW. Dizionario delle colonne: [`data/data_dictionary.md`](data/data_dictionary.md). Documentazione completa del modello: [`docs/data_model.md`](docs/data_model.md).

---

## Report Power BI

| Report | Che cosa mostra | File |
|--------|-----------------|------|
| `RPT_Wind_Turbine_Power_Analysis` | Produzione giornaliera di energia (kWh) per turbina con selettore di periodo (01–16/06/2024) e produzione totale per turbina | [`.pbix`](reports/RPT_Wind_Turbine_Power_Analysis.pbix) · [`.pdf`](reports/RPT_Wind_Turbine_Power_Analysis.pdf) |
| `RPT_Wind_Turbine_Direction_Analysis` | Riepilogo rapido generato da Power BI: velocità del vento ed energia media per direzione e per giorno | [`.pbix`](reports/RPT_Wind_Turbine_Direction_Analysis.pbix) · [`.pdf`](reports/RPT_Wind_Turbine_Direction_Analysis.pdf) |

> I file `.pbix` sono report **collegati** al modello semantico del workspace Fabric (pesano pochi KB e non contengono i dati): fuori dal tenant originale non mostrano dati. Per vederne il contenuto usa i PDF e gli screenshot. Le definizioni dei report e del modello sono versionate in [`fabric/`](fabric/).

### Screenshot

*Produzione giornaliera per turbina (report Power Analysis)*
![Report Power Analysis](screenshots/BRT_Wind_Turbine_Power_Analysis.png)

*Riepilogo per direzione del vento (report Direction Analysis)*
![Report Direction Analysis](screenshots/BRT_Wind_Turbine_Direction_Analysis.png)

*Relazioni del modello semantico*
![Relazioni del modello semantico](screenshots/semantic_model_relationships.png)

*Pianificazione giornaliera della pipeline*
![Pianificazione della pipeline](screenshots/cheduled_refresh.png)

---

## Come riprodurlo

**Requisiti:** una capacità Microsoft Fabric (anche di prova) con Power BI e i permessi per creare un workspace. Non esiste un avvio con un solo comando: il progetto vive dentro Fabric.

1. **Workspace e lakehouse.** Crea un workspace e tre lakehouse: `LH_Wind_Power_Bronze`, `LH_Wind_Power_Silver`, `LH_Wind_Power_Gold`.
2. **Carico iniziale.** Carica [`wind_power_data.csv`](wind_power_data.csv) (6.048 righe, 01–14/06/2024) nel Bronze e crea la tabella `wind_power`: il notebook giornaliero parte dalla data più recente già presente.
3. **Notebook.** Importa i file di [`notebooks/`](notebooks/), oppure collega il workspace a questo repository (integrazione Git di Fabric, cartella `/fabric`). In entrambi i casi vanno **ricollegati il lakehouse predefinito e i percorsi `abfss://`** al tuo workspace: quelli presenti puntano al workspace originale.
4. **Esecuzione in ordine:** ingestione → Bronze → Silver → Gold. Il notebook di ingestione scarica i file da internet, quindi Fabric deve poter raggiungere `raw.githubusercontent.com`.
5. **Modello semantico.** Crealo sul Gold con le 5 tabelle e le 4 relazioni descritte sopra, oppure parti dalla definizione in [`fabric/SM_Wind_Turbine_Power.SemanticModel`](fabric/SM_Wind_Turbine_Power.SemanticModel).
6. **Orchestrazione (facoltativa).** Crea la pipeline con le 4 attività in sequenza e pianificala.
7. **Report.** Ricollega i `.pbix` al tuo modello semantico, oppure ricostruiscili dalle definizioni in `fabric/`.

---

## Fonte dei dati

Il notebook di ingestione scarica i CSV giornalieri dal repository
[`mikailaltundas/datasets-for-training`](https://github.com/mikailaltundas/datasets-for-training) (cartella `wind-power-dataset`), distribuito con **licenza MIT**, © 2024 Mikail Altundas. Il file `wind_power_data.csv` incluso qui è un estratto di esempio dello stesso dataset. Si tratta di dati di formazione e dimostrazione, non di misure di un impianto reale.

---

## Stato del progetto e limiti noti

- **Capacità di prova.** Il progetto è stato eseguito su una capacità Fabric di prova, a fine maggio 2026. Il workspace e i report non sono accessibili pubblicamente e non è garantito che siano ancora attivi.
- **Periodo dei dati.** I report coprono 01–16/06/2024: sono pochi giorni, sufficienti a dimostrare la pipeline ma non per analisi stagionali.
- **Report Direction Analysis.** È un riepilogo rapido generato automaticamente: somma anche `production_id`, che è un identificativo e non una misura. È da riprogettare con misure appropriate (numero di rilevazioni, velocità media).
- **Modello semantico.** Non contiene ancora misure DAX: i report usano aggregazioni implicite.
- **Aggiornamento.** Silver e Gold vengono riscritti per intero a ogni esecuzione; in produzione servirebbe un aggiornamento incrementale.
- **Sviluppi previsti:** misure DAX documentate, due report aggiuntivi (Capacity Factor e Stato operativo), pagina GitHub Pages.

Appunti analitici: [`docs/insights.md`](docs/insights.md).

---

## Struttura del repository

```
wind-power-analytics-fabric/
├── README.md
├── LICENSE
├── wind_power_data.csv              ← estratto di esempio (6.048 righe)
├── data/
│   └── data_dictionary.md           ← dizionario delle colonne
├── notebooks/                       ← 4 notebook (Python e SQL)
├── fabric/                          ← definizioni degli elementi Fabric (Git integration):
│   ├── LH_Wind_Power_*.Lakehouse    ← 3 lakehouse
│   ├── NB_*.Notebook                ← notebook in formato Fabric
│   ├── PL_Orchestration.DataPipeline
│   ├── SM_Wind_Turbine_Power.SemanticModel
│   ├── RPT_*.Report                 ← definizioni dei report
│   └── Others/                      ← dataflow e notebook SQL alternativi
├── reports/                         ← .pbix e export PDF
├── docs/
│   ├── architecture.md
│   ├── data_model.md
│   ├── transformations.md
│   ├── power_automate_flows.md
│   └── insights.md
└── screenshots/
```

---

*Pietro Cammise · Wind Power Analytics · Microsoft Fabric · maggio 2026*

Questo progetto è distribuito con [licenza MIT](LICENSE).
