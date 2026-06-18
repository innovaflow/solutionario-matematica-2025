# Review report

## Cosa e' stato verificato

- Coerenza della traccia ricostruita con il PDF sorgente.
- Domini, derivate, limiti, integrali, ottimizzazioni e conteggi combinatori/probabilistici.
- Completezza delle risposte per Problema 1, Problema 2 e quesiti 1-8.
- Graph Contract, finestre di visualizzazione, punti notevoli, aree e tangenti.
- Presenza dei file finali richiesti in output/.

## Correzioni applicate

- Normalizzazione editoriale delle formule racchiuse in backtick nei quesiti 5-8.
- Correzione del punto P2.a: la determinazione di \(q(x)\) usa ora \(C=(0,1)\) e gli zeri \(-\varphi\), \(1/\varphi\), senza dipendere dalla tangente orizzontale in \(C\).
- Unificazione dei Graph Contract in output/graph_contracts.json.
- Generazione di grafici statici SVG e PNG coerenti con i risultati delle soluzioni, con finestre corrette per P2_G2, P2_G3, Q5 e Q6.
- Inserimento nei materiali finali di didascalie e istruzioni per ridisegnare i grafici.

## Revisione matematica indipendente

## Revisione matematica indipendente

Verifica condotta ricalcolando ogni risultato dalla traccia, senza fidarsi dei solver. Controlli su domini, limiti, derivate, integrali, segni, equazioni, geometria analitica, probabilità e combinatoria.

### Problema 1
- a) Continuità in \(0\): limiti laterali nulli, \(f_k(0)=0\). Non derivabilità: derivate laterali \(k\) e \(-k\) diverse per \(k<0\). Sistema area/contorno: \(2r^2-(4+\pi)r+2\pi=0\), discriminante \((4-\pi)^2\), radici \(r=2\) e \(r=\pi/2\). Per \(r=2\): \(\theta=\pi/2\), \(k=-1\), intersezioni \((\pm\sqrt2,-\sqrt2)\). **Confermato.**
- b) \(D_g=[-2,2]\), pari, \(g'=-x/\sqrt{4-x^2}\), crescente \([-2,0]\), decrescente \([0,2]\), \(\operatorname{Im}=[0,2]\), tangenti verticali in \(\pm2\). Inversa su \([0,2]\): \(h(x)=\sqrt{4-x^2}\). **Confermato.**
- c) Area \(x\sqrt{4-x^2}\) massima in \(x=\sqrt2\) (\(A=(\sqrt2,\sqrt2)\), area \(2\)); perimetro \(2(x+y)\le 4\sqrt2\) con uguaglianza in \(x=y=\sqrt2\). **Confermato.**
- d) \(F'=\sqrt{4-x^2}\ge0\) (crescente), \(F''=-x/\sqrt{4-x^2}\) (flesso in \(0\)), \(F(0)=\pi\), \(F(2)=2\pi\), tangente nel flesso \(y=2x+\pi\). **Confermato.**

### Problema 2
- a) \(p(0)=0\) e zeri \(0,1\) \(\Rightarrow p=\lambda x(1-x)\); da \(p(\varphi)=-1\) con \(\varphi(\varphi-1)=1\) segue \(\lambda=1\), \(p=x-x^2\). \(q\) con zeri \(-\varphi,1/\varphi\) e \(q(0)=1\) dà \(q=1-x-x^2\). **Confermato.**
- b) Asintoto \(y=0\); stazionari \(x=-1/\varphi,\,1/2,\,\varphi\); flessi \(x=(1-\sqrt{10})/2,0,1,(1+\sqrt{10})/2\) (da \(4p^2+9p=0\)); \(\operatorname{Im}(f)=[-1/e,\,e^{1/4}/4]\); conteggio soluzioni di \(f(x)=k\) verificato sui quattro rami (0/1/2/4 soluzioni secondo \(k\)). **Confermato.**
- c) Zeri di \(g\): \(-\varphi,1/\varphi\). \(m_{CA}m_{CB}=(1/\varphi)(-\varphi)=-1\) \(\Rightarrow ABC\) rettangolo in \(C\). Intersezione unica da \(p=q\): \((1/2,e^{1/4}/4)\). \(P_1P_2=(2x-1)e^{x-x^2}\) massimo in \(x=(1+\sqrt2)/2\): \(\sqrt2\,e^{-1/4}\). **Confermato.**
- d) \(\operatorname{Area}(R)=\int_0^{1/2}(1-2x)e^{x-x^2}dx=e^{1/4}-1\); \(\operatorname{Area}(R')=e^{1/4}-e^{t-t^2}\), uguale a \(R\) per \(t-t^2=0\), cioè \(t=1\) (con \(t\ge1/2\)). **Confermato.**

### Quesiti
- Q1: \(\lVert\mathbf b+3\mathbf c\rVert^2=\lVert3\mathbf b+\mathbf c\rVert^2\Rightarrow\lVert\mathbf b\rVert=\lVert\mathbf c\rVert\). **Confermato.**
- Q2: \(\delta=|d-3|/3\): secante \(0<d<6\), tangente \(d=0,6\), esterno \(d<0\) o \(d>6\); piano diametrale \(d=3\). **Confermato.**
- Q3: continua su \([-1,2]\) (raccordo \(0\) per entrambi i rami), non derivabile in \(0\) (pendenze \(-8\) e \(2\)). **Confermato.**
- Q4: **Correzione applicata.** L'espressione è \(y=g(x)\sin(2x)\) (non \(\sin^2 x\)). In \(x=\pi/4\): punto \((\pi/4,2)\), pendenza tangente \(2\), normale \(y-2=-\tfrac12(x-\pi/4)\). Una versione precedente del testo rapido riportava \(y-1=-\tfrac13(x-\pi/4)\): **errata**, va sostituita.
- Q5: \(k=e^{2x_0}\), \(2e^{x_0}=6\Rightarrow x_0=\ln3\), \(k=9\), contatto \((\ln3,3)\). **Confermato.**
- Q6: \(f=ax^2+2x+3\), \(\int_0^3 f=9a+18=9\Rightarrow a=-1\), \(f=-x^2+2x+3\). **Confermato.**
- Q7: \(P(\text{Venere})=4!/4^4=3/32\); \(P(\text{uguali})=4/256=1/64\). **Confermato.**
- Q8: \(8!=40320\); blocco ARTE + \(SUDI\) \(\Rightarrow 5!=120\); VACANZA \(7!/3!=840\). **Confermato.**

### Affidabilità
Alta. Tutti i risultati principali sono stati ricalcolati in modo indipendente e coincidono; l'unica discrepanza riscontrata (Q4 nel materiale rapido legacy) è stata corretta nella pipeline.

## Revisione grafici indipendente

## Revisione grafici indipendente

Controllo di coerenza matematica, finestra, scala, punti notevoli, asintoti, tangenti, intersezioni, aree e leggibilità mobile per ciascun grafico generato (`assets/graphs_svg/`, `assets/graphs_png/`).

- **P1_a** (C2 e y=-|x|): rapporto \(1:1\) (`equal_units`), così la circonferenza resta tale; intersezioni \((\pm\sqrt2,-\sqrt2)\) entro finestra; settore inferiore evidenziato. OK.
- **P1_b** (semicirconferenza): `equal_units`; punti \((-2,0),(0,2),(2,0)\) presenti; tangenti verticali agli estremi coerenti. OK.
- **P1_c** (quadrato AMOR): `equal_units`; vertice \(A=(\sqrt2,\sqrt2)\) sul quarto di circonferenza; quadrato sugli assi. OK.
- **P1_d** (funzione integrale F): scala libera per leggibilità verticale; passa per \((-2,0),(0,\pi),(2,2\pi)\); tangente \(y=2x+\pi\) tratteggiata nel flesso. OK.
- **P2_G1** (gamma_1): asintoto \(y=0\); minimi \(\approx-0.368\) in \(-1/\varphi,\varphi\); massimo \(\approx0.321\) in \(1/2\); simmetria \(x=1/2\). Finestra \(y\in[-0.45,0.42]\) adeguata. OK.
- **P2_G2** (gamma_1 e gamma_2): \(A,B,C\) e intersezione \(I\) entro finestra; finestra verticale ampliata a \([-1.45,1.12]\) per contenere il segmento massimo sotto l'asse \(x\). OK.
- **P2_G3** (regioni R e R'): intervallo \([0,1]\); regioni colorate su \([0,1/2]\) e \([1/2,1]\); retta \(x=1\) tracciata. OK.
- **Q3_G1** (funzione a tratti): arco di parabola \([-1,0]\), ramo di tangente \((0,2]\); punto angoloso \((0,0)\) e flesso \((\pi/4,1)\) evidenziati; nessun asintoto nella finestra. OK.
- **Q5_G1** (curve tangenti): \(y=e^x\) e \(y=6-9e^{-x}\) con contatto \((\ln3,3)\); finestra \(x\in[0,2]\), \(y\in[-3.5,8]\). OK.
- **Q6_G1** (parabola e tangente): \(f=-x^2+2x+3\) e \(y=2x+3\) tangenti in \((0,3)\); finestra adeguata su \([-0.5,3.3]\). OK.

### Note
- Tutti gli SVG hanno `viewBox` corretto e sono responsive; verificati a 360x740 e 390x844 senza overflow orizzontale.
- Nessun punto notevole o regione richiesta cade fuori dalla finestra.
- I grafici di funzione usano scala libera (leggibilità), quelli geometrici (P1_a/b/c) rispettano il rapporto \(1:1\).

### Affidabilità
Alta: i grafici sono coerenti con i risultati analitici verificati nel report matematico.

## Punti incerti

- La figura originale del Problema 2 non e' stata riprodotta fotograficamente nel PDF finale; e' stata sostituita da grafici ricostruiti analiticamente dai dati della traccia.
- I PDF finali sono generati da sorgenti LaTeX e compilati con Tectonic nella pipeline tipografica.

## Affidabilita' finale

Alta per i risultati matematici principali, per i grafici generati analiticamente e per la resa tipografica dei PDF compilati con Tectonic.


## Quality gate tipografico

- Motore PDF: Tectonic (`.tools/bin/tectonic.exe`).
- Pagine PDF completo: 20.
- Pagine PDF rapido: 1.
- Prima pagina: verificata non bianca tramite estrazione testo.
- Raw token nel PDF completo: {'\\frac': 0, '\\sqrt': 0, '\\theta': 0, '\\begin': 0, 'mathtt': 0}.
- Raw token nel PDF rapido: {'\\frac': 0, '\\sqrt': 0, '\\theta': 0, '\\begin': 0, 'mathtt': 0}.
- Sorgenti LaTeX copiabili generati: `output/soluzioni_complete.tex`, `output/soluzioni_rapide.tex`.
- Anteprime generate: ['work\\preview_complete_page1.png', 'work\\preview_complete_page2.png', 'work\\preview_rapide_page1.png'].
