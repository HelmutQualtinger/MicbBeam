[🇬🇧 English](README.md) · [🇩🇪 Deutsch](README.de.md) · **🇮🇹 Italiano**

# MicbBeam – Array di 4 microfoni: differenze di tempo, localizzazione e focalizzazione

**Demo online:** https://helmutqualtinger.github.io/MicbBeam/

<img src="preview.jpg" align="right" width="50%" alt="Illustrazione: array di microfoni che focalizza onde sonore">

Simulazione interattiva nel browser di un array planare di quattro microfoni. Mostra

- come le differenze dei tempi di arrivo (TDOA) tra coppie di microfoni generano iperboli e dove queste si intersecano (localizzazione della sorgente),
- quanto è grande l'area possibile della sorgente quando i ritardi sono affetti da errori di misura,
- quanto un array focalizzato su un punto (delay-and-sum) attenua i segnali provenienti da altre direzioni,
- come appaiono i quattro segnali dei canali e la loro somma su un oscilloscopio multicanale.

Tutto è contenuto in un unico file senza dipendenze: `index.html` (HTML, CSS, JavaScript, Canvas).

## Avvio

Tramite la demo online oppure in locale:

```bash
open index.html
```

Il file funziona direttamente nel browser (testato con Brave e Chrome); non serve un server web.

<br clear="right">

## Uscita audio (toni sintetici e radio)

**▶ play** riproduce dall'altoparlante il segnale scelto in *signal shape*: i toni sintetici (sinusoide continua, triangolare continua, burst a campana, burst triangolare; entrambi i burst sono larghi 0,5 s e si ripetono ogni 1,5 s; l'oscilloscopio mostra il burst completo (banda d'inviluppo se la portante non è risolta)) oppure un'**emittente radio** dallo stesso menu (Ö1, Ö2 Wien, Ö3, SRF 1/2/3, Rai Radio 1/2/3). Uno stream stereo viene sommato in mono (L + R). Ogni microfono riceve una copia ritardata del tempo di propagazione dal punto di prova (posizione del mouse) più i ritardi di steering, se attivi, pesata 1/r; le quattro copie vengono sommate. È la stessa traccia SUM/4 dell'oscilloscopio, quindi il suono cambia muovendo il mouse: punto di focus = livello pieno, altri punti = attenuati e con effetto a pettine.

Nell'oscilloscopio un'emittente scelta mostra un'istantanea dello stream (aggiornata 4 volte al secondo) nei quattro canali e nella somma. Gli stream sono riprodotti direttamente nel browser (devono consentire l'accesso cross-origin); l'host dello stream Rai è inserito direttamente perché il suo redirect non invia intestazioni CORS.

## File

| File | Contenuto |
|---|---|
| `index.html` | versione attuale (4 microfoni) |
| `index_3mics.html` | prima versione con 3 microfoni in un triangolo equilatero (10 cm) |
| `index_backup_before_*.html` | versioni intermedie prima di modifiche importanti |
| `preview.jpg` | immagine di anteprima (1200 × 630 px) per le anteprime dei link (Open Graph, Twitter card) |
| `README.md`, `README.de.md`, `README.it.md` | questa descrizione in inglese, tedesco e italiano |

I file di backup contengono ancora un errore nel frattempo corretto (vedi sotto) e servono solo per confronto.

## Geometria e convenzioni

- Quattro microfoni M1–M4 agli angoli di un quadrato; lato regolabile (2–100 cm, predefinito 10 cm), centro nell'origine.
- M1 in basso a sinistra, M2 in basso a destra, M3 in alto a destra, M4 in alto a sinistra; coordinate in cm, asse y verso l'alto.
- Velocità del suono c = 343 m/s = 0,0343 cm/µs.
- Differenza di tempo di una coppia: τᵢⱼ = tᵢ − tⱼ. Un τᵢⱼ positivo significa che il microfono j riceve il segnale per primo.

## Comandi

### Righelli (differenze di tempo)

- I righelli si trovano nel blocco richiudibile **Delay differences τ**. Da chiuso, l'intestazione mostra i tre valori liberi (τ12, τ23, τ34) e li aggiorna continuamente.
- Sei righelli, uno per coppia di microfoni: τ12, τ23, τ34, τ13, τ24, τ14, ciascuno in µs e come differenza di percorso Δs in cm.
- L'intervallo di ogni righello è limitato dalla distanza della coppia (|Δs| < distanza).
- **keep consistent** (predefinito): solo τ12, τ23, τ34 sono liberi; gli altri sono calcolati come somme (ad es. τ14 = τ12 + τ23 + τ34). Le sei iperboli si incontrano allora in un unico punto.
- Senza spunta tutti e sei i righelli sono liberi; in generale le curve non si incontrano più in un unico punto.

### Piano

- **Clic o trascinamento** sul piano posiziona la sorgente; tutti i ritardi vengono calcolati di conseguenza ed elencati nel riquadro informativo (distanze r1–r4, tempi di percorrenza t1–t4, tutti i τ).
- **Rotellina del mouse, scorrimento a due dita, pinch sul trackpad** ingrandiscono e riducono attorno al puntatore (0,5–80 px/cm). Sui touchscreen si zooma con il pinch a due dita.
- **reset view** ricentra i microfoni a 16 px/cm.
- **Passaggio del mouse**: un tooltip mostra posizione, distanza dalla sorgente, attenuazione in dB e le distanze da tutti i microfoni.

### Opzioni di visualizzazione

| Comando | Effetto |
|---|---|
| Mic spacing | lato del quadrato (2–100 cm) |
| dB colour range | estremo superiore della scala dei colori (1–20 dB, predefinito 6 dB) |
| animate wavefront | fronte d'onda animato dalla sorgente; i microfoni lampeggiano al suo arrivo |
| show uncertainty area | area possibile della sorgente in presenza di errori sui ritardi |
| delay error ± | errore ipotizzato per ogni differenza di tempo (0–50 µs, predefinito 10 µs) |
| show attenuation (dB) as colour | mappa a colori dell'attenuazione |
| array focused on the source | la mappa mostra l'attenuazione dell'array (delay-and-sum) invece della sola attenuazione con la distanza |
| signal frequency | 200 Hz – 10 kHz, con indicazione della lunghezza d'onda λ |
| broadband | media su 0,5·f – 1,5·f; nell'oscilloscopio i burst diventano brevi |
| Reset τ = 0 | azzera tutte le differenze di tempo |

### Oscilloscopio (in basso)

- Un segnale di prova viene emesso nel punto sotto il puntatore del mouse (l'ultima posizione viene mantenuta e indicata come "test point").
- Quattro tracce M1–M4 (colori come le etichette dei microfoni) con tempo di percorrenza e ampiezza 1/r; sotto, **SUM / 4** con valore di picco e attenuazione in dB.
- **signal shape**: sinusoide continua, onda triangolare continua, burst a campana (inviluppo gaussiano), burst triangolare (inviluppo triangolare).
- **apply steering delays**: ogni canale viene ritardato in modo che un impulso proveniente dal punto di focalizzazione sia allineato in tutti i canali (linea tratteggiata gialla). Senza spunta si vedono i tempi di arrivo grezzi.

## Calcoli

**Iperboli.** Per ogni coppia il luogo delle sorgenti possibili

  rᵢ − rⱼ = c · τᵢⱼ

è un ramo di iperbole con i due microfoni come fuochi. Le intersezioni sono determinate numericamente (campionamento di una curva, cambio di segno dell'altra, bisezione). Esiste un'intersezione comune quando il residuo massimo rispetto a tutte le altre curve è inferiore a 0,15 cm.

**Area di incertezza.** Un punto vi appartiene se per tutte e sei le coppie vale

  |rᵢ − rⱼ − c · τᵢⱼ| ≤ c · Δτ

con l'errore impostato Δτ. L'area viene contata su una griglia di celle da 3 px; se raggiunge il bordo della vista, il valore è un limite inferiore ("≥").

**Attenuazione con la distanza** (onda sferica): A = 20 · log₁₀(r / 1 cm).

**Attenuazione dell'array** (delay-and-sum, focalizzato sul punto F, segnale dal punto P, numero d'onda k = 2πf/c):

  A(P) = −20 · log₁₀( |Σₖ aₖ · e^(j·k·(rₖ(P) − rₖ(F)))| / Σₖ aₖ ),  aₖ = 1 / rₖ(P)

In modalità a banda larga la potenza viene mediata su sei frequenze tra 0,5·f e 1,5·f.

**Oscilloscopio.** Il valore in dB è l'attenuazione del picco della somma. Con la sinusoide continua coincide esattamente con la mappa a colori; con i burst e con l'onda triangolare (armoniche 3f, 5f, …) se ne discosta.

## Note di fisica

- La larghezza del lobo è circa λ / D (D = apertura). Con un lato di 10 cm la focalizzazione è poco efficace al di sotto di circa 1 kHz.
- Se la distanza tra i microfoni supera λ/2 compaiono lobi di reticolo (aliasing spaziale); con il quadrato appaiono come un motivo a griglia.
- Un'apertura maggiore, frequenze più alte e segnali a banda larga migliorano la focalizzazione. Metodi adattivi (MVDR), elaborazione non lineare (PHAT) e separazione del parlato appresa, come ad esempio nel MacBook, vanno oltre il limite lineare mostrato qui.
- Sul MacBook, macOS fornisce solo un segnale mono già elaborato dei microfoni integrati; per vere misure multicanale serve un array di microfoni esterno (ad es. ReSpeaker, miniDSP UMA-8).

## Errori corretti

- **La distanza tra i microfoni seguiva altri cursori.** Il pannello laterale e il cursore della distanza avevano entrambi l'id `side`; ogni cursore del pannello impostava quindi la distanza al proprio valore (ad es. 3000 cm a 3000 Hz), producendo un motivo a griglia quadrata. Il cursore ora si chiama `sideLen`.
- **Trascinamento bloccato.** Il trascinamento sul piano usa ora il pointer capture e non può più rimanere bloccato.

## Limiti

- Modello bidimensionale: microfoni e sorgente giacciono in un piano; nessuna riflessione, nessun assorbimento dell'aria, sorgenti e ricevitori omnidirezionali ideali.
- La mappa a colori e l'area di incertezza sono calcolate su una griglia di pixel (2–4 px); con uno zoom molto ridotto il valore dell'area diventa più grossolano.
- Il pinch su touchscreen è implementato, ma sono stati testati solo la rotellina del mouse e il pinch sul trackpad.
