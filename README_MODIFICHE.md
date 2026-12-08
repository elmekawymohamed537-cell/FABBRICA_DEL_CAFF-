# PROTOTIPO_LUPO22_REV.alp — Modifiche, diagnostica e flowchart

File pronto da aprire in **AnyLogic 8.9.10** (stesso formato/AlpVersion dell'originale, package `prototipo_1`, modello `PROTOTIPO_LUPO`, unità: Second).
L'originale è restato intatto in `PROTOTIPO_LUPO22.alp`: per tornare indietro basta riaprire quello.

---

## 1. Diagnosi dei problemi segnalati

### 1.1 "Muletti che girano a caso in cerchio e restano fermi in stazione"
**Causa principale trovata: bug di capacità logica dei magazzini (StorageSystem), non sovrastima progettuale.**

I tre `StorageSystem` usavano `capacityDefinition = CAPACITY_NUMBER` con un `capacityNumber`
che **sovrascriveva** la capacità fisica dei rack:

| Magazzino | capacityNumber (prima) | Capacità reale rack (dopo) |
|---|---|---|
| `storageSystem` (MP) | **78** | **237** (rack mp1–mp20) |
| `storageSystemSL` (WIP S.L.) | **64** | **105** (rack sl1–sl11) |
| `storageSystemPF` (P.F.) | **48** | **288** (rack pf1–pf4) |

Effetti del bug (tutti i sintomi che vedevi):
- `sel_MPGate` (condizione `storageSystem.nFreeCells() > 4`) si chiudeva molto prima del dovuto →
  i pallet si accumulavano nei `wait_*Overflow` e i muletti restavano in stazione senza compiti.
- I monitor mostravano valori incoerenti (es. MP partiva da "159/237" pur essendo vuoto).
- I muletti "giravano in cerchio" cercando celle/destinazioni che la logica credeva piene.

**Fix applicato**: `capacityNumber` allineato alle capacità fisiche reali dei rack (237 / 105 / 288).

### 1.2 Home node insufficiente per i transpallet MP
`transporterFleet` (Transpallet_MP, capacity 2) aveva **una sola** piazzola home `RICARICO_1`:
il secondo transpallet non aveva stazione di riposo → randagio/loop.
**Fix**: aggiunta piazzola `RICARICO_9` + nodo di ricarica `sp_ric_9` con raccordi di rete
(`path_ric9_seg`, `path_ric9_spur`) e `homeNodes = { RICARICO_1, RICARICO_9 }`.
Tutte le altre flotte erano già corrette (1 home per capacity 1, 2 home per capacity 2).

### 1.3 "Agenti inutili o sfruttabili meglio"
Verificato a fondo: **nessun pool è orfano.** `op_Scarico`, `op_PickingMP`, `op_PickingSL`,
`op_Logistica` sono tutti referenziati direttamente dai blocchi Seize. Gli agenti "fermi" erano
sintomo del bug 1.1, non risorse inutili.

L'unica risorsa davvero sottodimensionata è `transporterFleet1` (retrattile MP, capacity 1) che
serve da solo 6 blocchi store/retrieve del magazzino MP. **Non l'ho modificato di proposito**: dopo
il fix della capacità il collo dovrebbe ridursi; se in AnyLogic vedi ancora attese su
`seize/delay/release_InMP`, raddoppia a capacity 2 e aggiungi una seconda piazzola home.

### 1.4 Errori di simulazione su magazzini/muletti
Coperti dai fix 1.1 e 1.2, più l'aggiornamento dell'evento `evt_UpdateMonitor`:
- soglia overflow SL `180 → 105`, barratura `/180 → /105`;
- etichetta `"Magazzino WIP S.L. (sl1-sl6)"` → `"(sl1-sl11)"`.

### 1.5 Punti lasciati invariati (scelta deliberata, da valutare in AnyLogic)
- **`sl12`** esiste sul canvas ma è **escluso** dalla lista `storages` di `storageSystemSL`:
  la capacità 105 copre solo sl1–sl11. Se vuoi includerlo → capacity 114 + aggiungerlo alla lista.
- **Nessun Sink** a fine linea: gli agenti si accumulano in `wait_Spediti`. Non blocca la
  simulazione, ma per run lunghi valuta un `Sink` a valle.
- I connettori retargetati mantengono la vecchia geometria: solo estetica, AnyLogic la rirenderizza.

---

## 2. Controllo qualità / collaudo componenti elettrici (nuovo)

Catena inserita **in uscita dalle 5 stazioni E3** (sottoassiemi elettrici), prima della confluenza
in `sel_P0_0`. Nessun blocco preesistente è stato rimosso: solo i 5 connettori
`release_E3_1..5 → sel_P0_0` sono stati ridirezionati verso il nuovo buffer.

Flusso:
```
release_E3_1..5 ──► buf_CollaudoE (Queue, cap 40)
                        │
                        ▼
                 seize_CollaudoE ──► delay_CollaudoE ──► release_CollaudoE
                 (op_CollaudoE,          8.0*(240/K) s,      │
                  3 operatori)           capacity 3          ▼
                                              sel_EsitoCollaudo (SelectOutput, p=0.94)
                                              ├── outT (94% OK)  ──► sel_P0_0  [n_CollaudoOK++]
                                              └── outF (6% KO)   ──► delay_RifacE (12.0*(240/K) s)
                                                                          │
                                                                          └──► buf_CollaudoE (loop rifacimento)
```

Dettagli:
- `op_CollaudoE`: ResourcePool, 3 operatori (agente `Operatore`), `RESOURCE_MOVING`,
  home `node_E3_1` + `node_E3_2`, velocità `1.4*K`.
- Tempi scalati con la variabile `K` esattamente come il resto del modello (`X * (240.0/K)`).
- Contatori globali nuovi: `n_CollaudoOK`, `n_CollaudoKO` (int, init 0) — usali in un monitor/chart.
- Se un pezzo fallisce il collaudo torna in coda e viene ritestato finché non passa.

---

## 3. Elenco completo delle modifiche

| # | Dove | Modifica |
|---|---|---|
| 1 | `storageSystem.capacityNumber` | 78 → **237** |
| 2 | `storageSystemSL.capacityNumber` | 64 → **105** |
| 3 | `storageSystemPF.capacityNumber` | 48 → **288** |
| 4 | `transporterFleet.homeNodes` | `{RICARICO_1}` → `{RICARICO_1, RICARICO_9}` |
| 5 | `evt_UpdateMonitor` (Action) | soglia e barratura SL su 105, testo "sl1-sl11" |
| 6 | Variabili | nuove `n_CollaudoOK`, `n_CollaudoKO` |
| 7 | Blocchi QC | `buf_CollaudoE`, `seize_CollaudoE`, `delay_CollaudoE`, `release_CollaudoE`, `sel_EsitoCollaudo`, `delay_RifacE`, `op_CollaudoE` |
| 8 | Markup | `RICARICO_9` (con 2 attractor), `sp_ric_9`, `path_ric9_seg`, `path_ric9_spur` |
| 9 | Connettori | 5 retarget (`release_E3_x → buf_CollaudoE`) + 7 nuovi (`conn_QC_1..7`) |

Diff rispetto all'originale: **+1489 / −15 righe**, XML validato, tutti gli Id nuovi
(prefisso `1910000000xxx`) unici e tutti i riferimenti (endpoint path, connettori) risolti.

## 4. Come revertare
Riapri l'originale `PROTOTIPO_LUPO22.alp` (intatto). Il file REV non tocca nulla di preesistente
a parte le 15 righe elencate sopra (3 capacityNumber, homeNodes, action del monitor, 5 connettori).

## 5. Checklist di validazione in AnyLogic
1. Apri `PROTOTIPO_LUPO22_REV.alp` → build (dovrebbe compilare senza errori).
2. Run breve: verifica che i monitor MP/SL/PF partano coerenti con il filling iniziale
   (default `capacityPercent` 50% → MP ≈ 118/237, SL ≈ 52/105, PF ≈ 144/288).
3. Controlla che i `wait_*Overflow` restino vuoti e che `sel_MPGate` non si chiuda più prematuramente.
4. Osserva i transpallet MP: ora hanno 2 piazzole home; se vedi ancora attese su InMP, valuta
   `transporterFleet1` capacity 2.
5. Aggiungi un chart su `n_CollaudoOK` / `n_CollaudoKO` per tarare il tasso di scarto (oggi 6%).

---

## 6. Flowchart del processo completo (Mermaid)

```mermaid
flowchart TD
    subgraph INBOUND
        EVTe[Eventi arrivo<br/>martedì / giovedì] --> SRCU[source UDC1/2/3]
        SRCU --> BC[BUFF_CAMION]
        BC --> SC[seize_Scarico → delay_Scarico → release_Scarico<br/>operatori scarico]
        SC --> MInMP[move_InMP]
        MInMP --> GATE{sel_MPGate<br/>celle libere &gt; 4?}
        GATE -- sì --> SMP[store_MP]
        GATE -- no --> WO[wait_MPOverflow<br/>svuotato da evt_UpdateMonitor] --> SMP
        SMP --> WSM[wait_StockMP] --> RMP[retrieve_MP] --> BOM[buf_OutMP]
    end

    subgraph WIP_SCELTE
        BOM --> MP1{Destinazione}
        MP1 -- MP1 --> P0a[P0]
        MP1 -- MP2 --> SF{select_StampFam} --> MS1_5[MS1–MS5 / MC / MT]
        MP1 -- MP3 --> AE{select_AssElIdr} --> E3I4[E3 / I4]
    end

    BOM --> PICKSL[store_SL → retrieve_SL → picking<br/>op_PickingSL]
    PICKSL --> AF{select_AssFam1/2}
    AF --> E3I4
    AF --> S2[S2]
    MS1_5 --> MOVEWIP[move_To_WIP_SL] --> PSTSL[store_SL]
    E3I4 --> MOVEWIP
    S2 --> MOVEWIP
    PSTSL --> RSL[retrieve_SL] --> PICKSL

    subgraph COLLAUDO_ELETTRICO
        E3 -- release_E3_1..5 --> BUF[buf_CollaudoE]
        BUF --> SEI[seize_CollaudoE<br/>op_CollaudoE ×3]
        SEI --> DEC[delay_CollaudoE<br/>8·240/K s]
        DEC --> REL[release_CollaudoE]
        REL --> ESI{sel_EsitoCollaudo<br/>OK 94%}
        ESI -- KO 6% --> RIF[delay_RifacE<br/>12·240/K s] --> BUF
    end

    RSL --> SELP0{sel_P0_0}
    ESI -- OK --> SELP0
    P0a --> SELP0
    SELP0 --> MOVF[move_To_PF] --> SPF[store_PF] --> RPF[retrieve_PF]
    RPF --> IMB[imballo] --> BAI[baias] --> WSP[wait_Spediti<br/>nessun Sink: si accumulano]
```

---

## 7. PERCHÉ VEDI I MULETTI FERMI E NESSUN SCARICO (importante)

Il modello segue un **calendario settimanale** (1 giorno = 3600 s di simulazione):

| Giorno | Tempo sim | Cosa succede |
|---|---|---|
| Lunedì | 0 – 3600 | SOLO picking/imballaggio/spedizione. **Nessun camion, magazzino MP fermo** |
| Martedì | 3600 – 7200 | Arrivano 114 pallet UDC1 (1 ogni 30 s) → scarico baie + stoccaggio |
| Mercoledì | 7200 – 10800 | Solo produzione; il magazzino MP inizia a rilasciare (catena 1) |
| Giovedì | 10800 – 14400 | Arrivano 24+16 pallet (UDC2/UDC3) + rilasci catene 2/3 |
| Venerdì | 14400 – 18000 | Solo spedizioni |

Quindi **lunedì i transpallet MP sono parcheggiati per progetto**: non hanno compiti finché non arriva merce (da t=3600). Gli eventi di arrivo hanno la prima occorrenza a t=3600/10800, non a t=0.

Come osservare la simulazione:
- **Virtual time (as fast as possible)**: la settimana intera scorre in pochi secondi → lo stato finale mostra tutto parcheggiato. Non è un blocco: è la fine.
- Per **vedere l'attività**: usa la modalità virtuale e regola lo **slider di velocità dell'animazione**, oppure guarda la riga di testo del monitor (mostra il giorno corrente, es. "MARTEDÌ (2/5) - ARRIVO MERCE + SCARICO CAMION").
- Lo "scarico camion" nel modello = i pallet che compaiono alle baie `BAIA_D_S_1..3` e vengono presi in carico dai 3 operatori di scarico. Non esistono agenti-camion animati: se li vuoi, è una nuova feature.

Cosa alimenta il picking: la sorgente `sourceStockMP` inietta 1 pallet ogni 75 s direttamente in `buf_StockMP` — rappresenta il **giacimento iniziale** di MP, non il prelievo reale dai rack. Per questo l'inventario MP non cala col picking: è una scelta di modello, non un bug.

Leve consigliate (da validare):
- `fleet_TranspalletSL` (2 unità) serve **43 blocchi** move: è il vero collo di sistema. Valuta capacity 3–4.
- `transporterFleet1` (1 retrattile) fa 6 store/retrieve MP: se martedì vedi code in `buf_InMP`, portala a 2.
- I transpallet MP lavorano solo martedì/giovedì per progetto: se li vuoi attivi anche gli altri giorni, serve ridisegnare il calendario arrivi.
