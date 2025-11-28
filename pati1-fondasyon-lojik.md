# Kominote TWOKECRYPTO
# PATI 1: Fondasyon Lojik ak Algorit

## Chapit 1: Ki Sa Lojik Ye?

### Definisyon Lojik

```
┌─────────────────────────────────────────────────────────────────┐
│                      KI SA LOJIK YE?                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LOJIK = Règ pou panse kòrèkteman                              │
│                                                                 │
│  Li pèmèt ou:                                                  │
│  • Tire konklizyon ki valid                                    │
│  • Evite erè nan rezònman                                      │
│  • Pran desizyon ki fè sans                                    │
│  • Rezoud pwoblèm sistematikman                                │
│                                                                 │
│  EGZANP SENP:                                                  │
│  Si lapli ap tonbe → tè a mouye                               │
│  Tè a mouye → Donk, li te fè lapli? PA NESESÈMAN!             │
│  (Dlo ka soti nan lòt sous)                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Poukisa Lojik Enpòtan?

```
SITIYASYON KI MANDE LOJIK:

1. ACHTE MACHIN
   ├── Ki machin ki pi bon pou mwen?
   ├── Nouvo vs Okasyon?
   ├── Gaz vs Elektrik?
   └── Kalkile kou total

2. CHWAZI TRAVAY
   ├── Salè vs benefis
   ├── Distans vs tan
   ├── Grandi nan karyè
   └── Balans travay-lavi

3. SANTE
   ├── Ki tretman ki pi bon?
   ├── Risk vs benefis
   └── Dezyèm opinyon

4. RELASYON
   ├── Konfyans baze sou prèv
   ├── Evite manipilasyon
   └── Rezoud konfli

5. LAJAN
   ├── Bidjè ak depans
   ├── Envèstisman
   └── Evite anaryen
```

---

### Lojik Fòmèl vs Lojik Enfòmèl

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  LOJIK FÒMÈL                    LOJIK ENFÒMÈL                  │
│  ────────────                   ───────────────                 │
│  • Matematik                    • Lavi chak jou                │
│  • Règ estrik                   • Règ fleksib                  │
│  • Senbòl ak fòmil              • Mo ak fraz                   │
│  • 100% presizyon               • Bon ase presizyon            │
│                                                                 │
│  LIV SA A = TOULÈDE!                                           │
│  Nou pral aprann règ fòmèl yo                                  │
│  ak kijan pou aplike yo nan lavi reyèl                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Chapit 2: Deklarasyon ak Verite

### Ki Sa yon Deklarasyon Ye?

```
DEKLARASYON (Proposition) = Fraz ki ka vre OSWA fo

EGZANP DEKLARASYON:
✓ "Pòtoprens se kapital Ayiti"              → VRE
✓ "2 + 2 = 5"                                → FO
✓ "Lapli ap tonbe kounye a"                  → VRE oswa FO (selon tan an)

PA DEKLARASYON:
✗ "Ki lè li ye?"                            → Kesyon
✗ "Fèmen pòt la!"                           → Lòd
✗ "Ala bèl!"                                → Esklamasyon
✗ "x + 5 = 10"                              → Varyab (pa konplè)
```

---

### Tab Verite (Truth Tables)

```
Tab verite montre tout posibilite:

DEKLARASYON SENP:
┌─────────┐
│    P    │
├─────────┤
│   VRE   │
│   FO    │
└─────────┘

2 DEKLARASYON:
┌─────────┬─────────┐
│    P    │    Q    │
├─────────┼─────────┤
│   VRE   │   VRE   │
│   VRE   │   FO    │
│   FO    │   VRE   │
│   FO    │   FO    │
└─────────┴─────────┘

4 posibilite = 2²
3 deklarasyon = 8 posibilite (2³)
```

---

### Kondisyon nan Lavi Reyèl

```
┌─────────────────────────────────────────────────────────────────┐
│                    KONDISYON (SI...ALÒS)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FÒMA: SI [kondisyon] ALÒS [rezilta]                           │
│                                                                 │
│  EGZANP:                                                        │
│  • Si ou travay di, alòs ou ap reyisi (jeneralman)            │
│  • Si li fè lapli, alòs match la anile                        │
│  • Si ou gen $100, alòs ou ka achte liv sa a                  │
│                                                                 │
│  ATANSYON:                                                      │
│  Kondisyon NESESÈ vs Kondisyon SIFIZAN                         │
│                                                                 │
│  Dlo NESESÈ pou lavi (san li, pa gen lavi)                    │
│  Dlo pa SIFIZAN pou lavi (bezwen lòt bagay tou)              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Chapit 3: Operatè Lojik

### AND (E) - Konjònksyon

```
P AND Q = Vre SÈLMAN si toulède vre

TAB VERITE AND:
┌─────────┬─────────┬───────────┐
│    P    │    Q    │  P AND Q  │
├─────────┼─────────┼───────────┤
│   VRE   │   VRE   │    VRE    │
│   VRE   │   FO    │    FO     │
│   FO    │   VRE   │    FO     │
│   FO    │   FO    │    FO     │
└─────────┴─────────┴───────────┘

EGZANP LAVI REYÈL:

"Mwen ka pran vwayaj la SI mwen gen lajan E mwen gen konje"

Gen lajan: VRE     Gen konje: VRE    → Ka pran vwayaj: VRE
Gen lajan: VRE     Gen konje: FO     → Ka pran vwayaj: FO
Gen lajan: FO      Gen konje: VRE    → Ka pran vwayaj: FO
Gen lajan: FO      Gen konje: FO     → Ka pran vwayaj: FO
```

---

### OR (OSWA) - Disjonksyon

```
P OR Q = Vre si YOUN OSWA lòt (oswa toulède) vre

TAB VERITE OR:
┌─────────┬─────────┬──────────┐
│    P    │    Q    │  P OR Q  │
├─────────┼─────────┼──────────┤
│   VRE   │   VRE   │   VRE    │
│   VRE   │   FO    │   VRE    │
│   FO    │   VRE   │   VRE    │
│   FO    │   FO    │   FO     │
└─────────┴─────────┴──────────┘

EGZANP LAVI REYÈL:

"Mwen ka al lopital si mwen gen asirans OSWA mwen gen lajan"

Gen asirans: VRE   Gen lajan: VRE   → Ka ale: VRE
Gen asirans: VRE   Gen lajan: FO    → Ka ale: VRE
Gen asirans: FO    Gen lajan: VRE   → Ka ale: VRE
Gen asirans: FO    Gen lajan: FO    → Ka ale: FO
```

---

### NOT (PA) - Negasyon

```
NOT P = Kontrè a P

TAB VERITE NOT:
┌─────────┬─────────┐
│    P    │  NOT P  │
├─────────┼─────────┤
│   VRE   │   FO    │
│   FO    │   VRE   │
└─────────┴─────────┘

EGZANP LAVI REYÈL:

"Lapli ap tonbe" (P)
"Lapli PA ap tonbe" (NOT P)

ATANSYON - DOUB NEGASYON:
NOT (NOT P) = P

"Li PA vre ke li PA konn li"
= "Li konn li"
```

---

### Konbinezon Operatè

```
EGZANP KONPLÈKS:

"Mwen ka achte kay SI:
 (Mwen gen lajan OSWA mwen jwenn prè)
 E
 (Kay la nan bon kondisyon)"

ANALIZ:
Let A = Gen lajan
Let B = Jwenn prè
Let C = Kay nan bon kondisyon

FÒMIL: (A OR B) AND C

┌─────┬─────┬─────┬─────────┬───────────────────┐
│  A  │  B  │  C  │  A OR B │ (A OR B) AND C    │
├─────┼─────┼─────┼─────────┼───────────────────┤
│ VRE │ VRE │ VRE │   VRE   │       VRE         │
│ VRE │ VRE │ FO  │   VRE   │       FO          │
│ VRE │ FO  │ VRE │   VRE   │       VRE         │
│ VRE │ FO  │ FO  │   VRE   │       FO          │
│ FO  │ VRE │ VRE │   VRE   │       VRE         │
│ FO  │ VRE │ FO  │   VRE   │       FO          │
│ FO  │ FO  │ VRE │   FO    │       FO          │
│ FO  │ FO  │ FO  │   FO    │       FO          │
└─────┴─────┴─────┴─────────┴───────────────────┘
```

---

## Chapit 4: Rezònman Dediktif

### Ki Sa Deddiksyon Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                    REZÒNMAN DEDIKTIF                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  De JENERAL → ESPESIFIK                                        │
│                                                                 │
│  Si premis yo vre, konklizyon an GARANTI vre                   │
│                                                                 │
│  FÒMA:                                                          │
│  Premis 1: Tout A se B                                         │
│  Premis 2: X se yon A                                          │
│  ─────────────────────                                         │
│  Konklizyon: Donk X se B                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Silogis Klasik

```
EGZANP SILOGIS:

EGZANP 1:
Premis 1: Tout moun mòtèl
Premis 2: Socrate se yon moun
─────────────────────────────
Konklizyon: Donk Socrate mòtèl ✓

EGZANP 2:
Premis 1: Tout chat gen 4 pat
Premis 2: Mimi se yon chat
─────────────────────────────
Konklizyon: Donk Mimi gen 4 pat ✓

EGZANP 3 (Lavi Reyèl):
Premis 1: Tout machin bezwen gaz oswa elektrik
Premis 2: Toyota Corolla se yon machin
─────────────────────────────
Konklizyon: Donk Toyota Corolla bezwen gaz oswa elektrik ✓
```

---

### Modus Ponens ak Modus Tollens

```
MODUS PONENS (Afime Antecedent):
┌─────────────────────────────────────────────────────────────────┐
│  Si P alòs Q                                                   │
│  P vre                                                         │
│  ────────────                                                  │
│  Donk Q vre                                                    │
└─────────────────────────────────────────────────────────────────┘

EGZANP:
Si li fè lapli, alòs match la anile
Li fè lapli
────────────
Donk match la anile ✓


MODUS TOLLENS (Nye Konsekans):
┌─────────────────────────────────────────────────────────────────┐
│  Si P alòs Q                                                   │
│  Q fo (pa vre)                                                 │
│  ────────────                                                  │
│  Donk P fo                                                     │
└─────────────────────────────────────────────────────────────────┘

EGZANP:
Si li te manje pwason, alòs li ta malad
Li pa malad
────────────
Donk li pa t manje pwason ✓
```

---

### Erè Dediktif pou Evite

```
ERÈ KLASIK:

1. AFIME KONSEKANS (ERÈ!)
   Si P alòs Q
   Q vre
   ────────────
   Donk P vre? NON!

   EGZANP:
   Si li fè lapli, tè a mouye
   Tè a mouye
   ────────────
   Donk li fè lapli? PA NESESÈMAN!
   (Ka gen lòt rezon tè a mouye)

2. NYE ANTECEDENT (ERÈ!)
   Si P alòs Q
   P fo
   ────────────
   Donk Q fo? NON!

   EGZANP:
   Si li rich, li ka achte machin
   Li pa rich
   ────────────
   Donk li pa ka achte machin? PA NESESÈMAN!
   (Ka gen lòt fason pou achte)
```

---

## Chapit 5: Rezònman Endiktif

### Ki Sa Endiksyon Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                    REZÒNMAN ENDIKTIF                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  De ESPESIFIK → JENERAL                                        │
│                                                                 │
│  Konklizyon PWOBAB men pa garanti                              │
│                                                                 │
│  FÒMA:                                                          │
│  Obsèvasyon 1: X1 gen pwopryete P                              │
│  Obsèvasyon 2: X2 gen pwopryete P                              │
│  Obsèvasyon 3: X3 gen pwopryete P                              │
│  ...                                                           │
│  ─────────────────────                                         │
│  Konklizyon: Petèt tout X gen pwopryete P                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp Endiksyon

```
EGZANP 1 - OBSÈVASYON NATIRÈL:
Obsèvasyon: Solèy leve nan lès chak jou
           (pandan tout vi ou)
─────────────────────────────────
Konklizyon: Solèy ap leve nan lès demen

Fòs konklizyon: TRÈ FÒ (men pa 100%)

EGZANP 2 - EKSPERYANS PÈSONÈL:
5 restoran chinwa ou te ale te bon
─────────────────────────────────
Konklizyon: Restoran chinwa yo bon

Fòs konklizyon: FÈB (echantiyon piti)

EGZANP 3 - RECHÈCH SYANTIFIK:
1000 pasyan pran medikaman, 950 geri
─────────────────────────────────
Konklizyon: Medikaman nan efikas 95%

Fòs konklizyon: FÒ (gwo echantiyon)
```

---

### Fòs Agiman Endiktif

```
FAKTÈ KI FÈ ENDIKSYON PI FÒ:

1. KANTITE OBSÈVASYON
   ┌────────────────────────────────┐
   │  5 egzanp → konklizyon fèb    │
   │  50 egzanp → konklizyon mwayèn│
   │  500 egzanp → konklizyon fò   │
   └────────────────────────────────┘

2. DIVÈSITE OBSÈVASYON
   • Diferan kote
   • Diferan tan
   • Diferan kondisyon

3. REPREZANTATIVITE
   • Echantiyon reprezante popilasyon
   • Pa gen byas nan seleksyon

4. ABSANS KONTR-EGZANP
   • Yon sèl kontr-egzanp ka kraze agiman an
```

---

### Endiksyon nan Lavi Chak Jou

```
┌─────────────────────────────────────────────────────────────────┐
│              NOU ITILIZE ENDIKSYON CHAK JOU                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  MATEN:                                                         │
│  "Mwen pran menm wout la pou travay paske li                   │
│   toujou pi rapid" (baze sou eksperyans pase)                  │
│                                                                 │
│  MANJE:                                                         │
│  "Mwen pa manje sa paske dènye fwa li te                       │
│   fè m malad" (yon sèl eksperyans!)                            │
│                                                                 │
│  TRAVAY:                                                        │
│  "Bòs la toujou move lendi, mwen ap evite l"                   │
│  (pattern rekonet)                                             │
│                                                                 │
│  RELASYON:                                                      │
│  "Li toujou an reta, li pa serye"                              │
│  (jeneralizasyon de obsèvasyon)                                │
│                                                                 │
│  DANJE: Jeneralizasyon rapid ka mennen nan erè!                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Dediktif vs Endiktif - Rezime

```
┌─────────────────────────────────────────────────────────────────┐
│         DEDIKTIF              vs          ENDIKTIF              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Jeneral → Espesifik          Espesifik → Jeneral             │
│                                                                 │
│  Konklizyon garanti           Konklizyon pwobab               │
│  (si premis vre)              (menm ak bon prèv)              │
│                                                                 │
│  Pa ajoute nouvo              Ajoute nouvo                     │
│  enfòmasyon                   enfòmasyon                       │
│                                                                 │
│  Matematik, Lojik             Syans, Lavi chak jou            │
│                                                                 │
│  EGZANP:                      EGZANP:                          │
│  Tout triyang gen 3 kote      100 kòbo wè = nwa               │
│  Sa a se triyang              Konklizyon: kòbo nwa            │
│  Donk li gen 3 kote           (jiskaske wè youn blan)         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

*Pwochen Pati: Pran Desizyon ak Algorit*
