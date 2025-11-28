# Kominote TWOKECRYPTO
# PATI 2: Pran Desizyon ak Algorit

## Chapit 6: Ki Sa yon Algorit Ye?

### Definisyon Algorit

```
┌─────────────────────────────────────────────────────────────────┐
│                      KI SA YON ALGORIT YE?                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ALGORIT = Seri etap klè pou rezoud yon pwoblèm               │
│                                                                 │
│  KARAKTERISTIK:                                                │
│  • Fini - Gen fen                                              │
│  • Presiz - Chak etap klè                                      │
│  • Input - Resevwa done                                        │
│  • Output - Pwodui rezilta                                     │
│  • Efikas - Fonksyone nan tan rezonab                         │
│                                                                 │
│  OU DEJA ITILIZE ALGORIT CHAK JOU!                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp Algorit nan Lavi

```
ALGORIT: FÈ KAFE

ETAP 1: START
ETAP 2: Pran tas
ETAP 3: Mete dlo nan bòy
ETAP 4: Bouyi dlo
ETAP 5: SI dlo bouyi ALÒS kontinye, SINON tann
ETAP 6: Mete kafe nan tas
ETAP 7: Vide dlo cho sou kafe
ETAP 8: Mete sik (SI ou vle)
ETAP 9: Bwase
ETAP 10: END

DYAGRAM:
┌────────┐
│ START  │
└───┬────┘
    ↓
┌───────────┐
│ Pran tas  │
└─────┬─────┘
      ↓
┌───────────────┐
│ Mete dlo nan  │
│ bòy, bouyi    │
└───────┬───────┘
        ↓
    ┌───────┐
    │ Dlo   │──NO──→ Tann
    │bouyi? │         ↓
    └───┬───┘←────────┘
        │YES
        ↓
┌───────────────┐
│Mete kafe, vide│
│dlo, bwase     │
└───────┬───────┘
        ↓
   ┌────────┐
   │  END   │
   └────────┘
```

---

### Algorit pou Desizyon Achte

```
ALGORIT: DESIDE SI POU ACHTE YON BAGAY

INPUT: Bagay ou vle, Pri, Bidjè ou

START
│
├── ETAP 1: Èske ou BEZWEN li? (pa jis vle)
│   ├── NON → PA ACHTE → END
│   └── WI → Kontinye
│
├── ETAP 2: Èske ou gen lajan pou li?
│   ├── NON → PA ACHTE → END
│   └── WI → Kontinye
│
├── ETAP 3: Èske li nan bidjè ou?
│   ├── NON → PA ACHTE → END
│   └── WI → Kontinye
│
├── ETAP 4: Èske gen pi bon opsyon/pri?
│   ├── WI → Rechèch plis → Retounen ETAP 4
│   └── NON → Kontinye
│
├── ETAP 5: Tann 24-48 èdtan (evite FOMO)
│
├── ETAP 6: Ou toujou vle li?
│   ├── NON → PA ACHTE → END
│   └── WI → ACHTE
│
END

OUTPUT: Desizyon (ACHTE oswa PA ACHTE)
```

---

## Chapit 7: Matris Desizyon

### Ki Sa yon Matris Desizyon Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                    MATRIS DESIZYON                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Zouti pou konpare plizyè opsyon selon plizyè kritè           │
│                                                                 │
│  ETAP:                                                          │
│  1. Lis opsyon yo (kolòn)                                      │
│  2. Lis kritè yo (liy)                                         │
│  3. Bay pwa a chak kritè (enpòtans)                           │
│  4. Note chak opsyon pou chak kritè                           │
│  5. Kalkile skò total                                         │
│  6. Chwazi pi wo skò                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp: Chwazi Telefòn

```
PWOBLÈM: Chwazi ant 3 telefòn

KRITÈ ak PWA (total = 100%):
• Pri: 30%
• Kalite kamera: 25%
• Batri: 20%
• Espas stokaj: 15%
• Mak/Repitasyon: 10%

MATRIS:
┌──────────────┬──────┬──────────┬──────────┬─────────┐
│   KRITÈ      │ PWA  │ iPhone   │ Samsung  │ Xiaomi  │
├──────────────┼──────┼──────────┼──────────┼─────────┤
│ Pri          │ 30%  │  6/10    │  7/10    │  9/10   │
│ Kamera       │ 25%  │  9/10    │  9/10    │  7/10   │
│ Batri        │ 20%  │  7/10    │  8/10    │  8/10   │
│ Espas        │ 15%  │  8/10    │  8/10    │  7/10   │
│ Repitasyon   │ 10%  │  9/10    │  8/10    │  6/10   │
└──────────────┴──────┴──────────┴──────────┴─────────┘

KALKIL:
iPhone:   (6×0.30)+(9×0.25)+(7×0.20)+(8×0.15)+(9×0.10) = 7.35
Samsung:  (7×0.30)+(9×0.25)+(8×0.20)+(8×0.15)+(8×0.10) = 7.85
Xiaomi:   (9×0.30)+(7×0.25)+(8×0.20)+(7×0.15)+(6×0.10) = 7.60

REZILTA: Samsung genyen (7.85)!
```

---

### Egzanp: Chwazi Apatman

```
PWOBLÈM: Chwazi kote pou rete

OPSYON:
A = Apatman nan vil (pre travay)
B = Kay nan banlye (pi gwo)
C = Studio (mwens chè)

MATRIS:
┌──────────────────┬──────┬────────┬────────┬────────┐
│     KRITÈ        │ PWA  │   A    │   B    │   C    │
├──────────────────┼──────┼────────┼────────┼────────┤
│ Pri/Mwa          │ 35%  │  5/10  │  6/10  │  9/10  │
│ Distans travay   │ 25%  │  9/10  │  4/10  │  7/10  │
│ Espas            │ 20%  │  6/10  │  9/10  │  3/10  │
│ Sekirite         │ 15%  │  7/10  │  8/10  │  6/10  │
│ Aminite          │  5%  │  8/10  │  5/10  │  4/10  │
└──────────────────┴──────┴────────┴────────┴────────┘

KALKIL:
A: (5×0.35)+(9×0.25)+(6×0.20)+(7×0.15)+(8×0.05) = 6.60
B: (6×0.35)+(4×0.25)+(9×0.20)+(8×0.15)+(5×0.05) = 6.35
C: (9×0.35)+(7×0.25)+(3×0.20)+(6×0.15)+(4×0.05) = 6.70

REZILTA: C (Studio) genyen pou ou!
(Men si espas pi enpòtan pou ou, ajiste pwa yo)
```

---

## Chapit 8: Analiz Kou-Benefis

### Prensip Kou-Benefis

```
┌─────────────────────────────────────────────────────────────────┐
│                   ANALIZ KOU-BENEFIS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PRENSIP: Si BENEFIS > KOU → Fè li                             │
│           Si BENEFIS < KOU → Pa fè li                          │
│                                                                 │
│  KOU yo enkli:                                                 │
│  • Lajan                                                       │
│  • Tan                                                         │
│  • Efò                                                         │
│  • Strès                                                       │
│  • Sa ou pèdi (opòtinite)                                     │
│                                                                 │
│  BENEFIS yo enkli:                                             │
│  • Lajan ekonomize oswa rantre                                │
│  • Tan ekonomize                                               │
│  • Plezi/Satisfaksyon                                         │
│  • Sante                                                       │
│  • Konesans/Eksperyans                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp: Achte Machin Nouvo vs Okasyon

```
ANALIZ: Achte machin nouvo vs okasyon

OPSYON A: MACHIN NOUVO ($25,000)
┌─────────────────────────────────────────────────────────────────┐
│  KOU:                          │  BENEFIS:                      │
│  • $25,000 pri                │  • Garanti 5 an                │
│  • Depresyasyon rapid         │  • Pa gen pwoblèm mekanik     │
│  • Asirans pi chè             │  • Teknoloji nouvo             │
│  • Tax pi wo                  │  • Satisfaksyon pèsonèl       │
│                               │  • Valè revant bon (2-3 an)   │
├───────────────────────────────┼────────────────────────────────┤
│  KOU TOTAL 5 AN:              │  BENEFIS TOTAL:                │
│  $35,000                      │  $28,000 (valè + ekonomi)      │
└───────────────────────────────┴────────────────────────────────┘

OPSYON B: MACHIN OKASYON ($10,000, 3 an laj)
┌─────────────────────────────────────────────────────────────────┐
│  KOU:                          │  BENEFIS:                      │
│  • $10,000 pri                │  • Mwens depresyasyon          │
│  • Reparasyon potansyèl       │  • Asirans mwens chè          │
│  • Pa gen garanti             │  • Tax mwens                   │
│  • Ensètitid istwa            │  • Lajan disponib pou lòt     │
├───────────────────────────────┼────────────────────────────────┤
│  KOU TOTAL 5 AN:              │  BENEFIS TOTAL:                │
│  $18,000                      │  $15,000 (valè + ekonomi)      │
└───────────────────────────────┴────────────────────────────────┘

KONKLIZYON:
Machin Nouvo: Benefis - Kou = $28,000 - $35,000 = -$7,000
Machin Okasyon: Benefis - Kou = $15,000 - $18,000 = -$3,000

→ Machin Okasyon pi bon finansyèman!
  (Men ka gen faktè emosyonèl)
```

---

## Chapit 9: Pri Opòtinite

### Ki Sa Pri Opòtinite Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRI OPÒTINITE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Pri Opòtinite = Valè pi bon altènatif ou pa chwazi           │
│                                                                 │
│  Lè ou chwazi A, ou pèdi valè B (si B te pi bon altènatif)    │
│                                                                 │
│  TOUT CHWA GEN PRI OPÒTINITE!                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

EGZANP SENP:
Ou gen $1000. Ou ka:
A) Achte telefòn nouvo
B) Mete nan kont epay (5% enterè)
C) Envesti nan aksyon

Si ou chwazi A (telefòn):
Pri opòtinite = $50/an enterè OU potansyèl gain aksyon
```

---

### Egzanp: Pri Opòtinite Tan

```
SENARYO: Ou gen 3 èdtan lib samdi

OPSYON:
A) Travay overtime ($50/èdtan = $150)
B) Etidye pou sètifika (valè fiti)
C) Repoze ak fanmi (valè emosyonèl)

SI OU CHWAZI A (Travay):
├── Ou resevwa: $150
├── Pri opòtinite: Konesans + Repo fanmi
└── Bon si ou bezwen lajan kounye a

SI OU CHWAZI B (Etidye):
├── Ou resevwa: Konesans, potansyèl ogmantasyon salè
├── Pri opòtinite: $150 + Repo fanmi
└── Bon pou fiti karyè

SI OU CHWAZI C (Fanmi):
├── Ou resevwa: Repo, relasyon fò
├── Pri opòtinite: $150 + Konesans
└── Bon pou sante mantal ak relasyon

PA GEN MOVE REPONS - Depann de priyorite ou!
```

---

### Kalkile Pri Opòtinite

```
FÒMIL PRI OPÒTINITE:

Pri Opòtinite = Valè sa ou pa chwazi a

EGZANP PRATIK:

SITIYASYON:
Ou gen posiblite al nan inivèsite (4 an) oswa travay dirèkteman

OPSYON A: ALE INIVÈSITE
Kou dirèk: $40,000 (4 an edikasyon)
Pri opòtinite: $120,000 (salè ou ta genyen si ou te travay 4 an @ $30,000/an)
KOU TOTAL: $160,000

BENEFIS APRE:
Salè mwayèn: $50,000/an (vs $30,000 san diplòm)
Diferans: $20,000/an

KONBYEN TAN POU REKIRERE?
$160,000 ÷ $20,000 = 8 an

Apre 8 an travay, ou kòmanse wè benefis diplòm ou!

┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  YAN 1-4: Etidye (depanse $40K + pèdi $120K salè)             │
│  YAN 5-12: Travay, rekirere pri opòtinite                      │
│  YAN 13+: Pwofi net de edikasyon                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Chapit 10: Algorit Desizyon Konplèks

### Arb Desizyon

```
ALGORIT ARB DESIZYON:

         ┌──────────────────┐
         │   Dwe mwen ale   │
         │   nan fèt la?    │
         └────────┬─────────┘
                  │
         ┌───────┴───────┐
         │   Gen mwayen  │
         │  transpòtasyon?│
         └───────┬───────┘
            ├── NON → PA ALE
            └── WI
                 │
         ┌───────┴───────┐
         │  Gen lajan pou │
         │    depanse?    │
         └───────┬───────┘
            ├── NON → PA ALE
            └── WI
                 │
         ┌───────┴───────┐
         │ Gen obligasyon │
         │     demen?     │
         └───────┬───────┘
            ├── WI (enpòtan) → PA ALE
            └── NON oswa pa enpòtan
                 │
         ┌───────┴───────┐
         │  Moun ou renmen│
         │   ap la?       │
         └───────┬───────┘
            ├── WI → ALE
            └── NON
                 │
         ┌───────┴───────┐
         │  Ou vle fè    │
         │ nouvo zanmi?  │
         └───────┬───────┘
            ├── WI → ALE
            └── NON → PA ALE
```

---

### Algorit pou Gwo Desizyon Lavi

```
ALGORIT: AKSEPTE YON NOUVO TRAVAY?

INPUT: Òf travay nouvo, Travay aktyèl

START
│
├─→ ETAP 1: KONPARE SALÈ
│   Nouvo > Aktyèl + 10%?
│   ├── WI → +2 pwen
│   └── NON → 0 pwen
│
├─→ ETAP 2: KONPARE BENEFIS
│   (Asirans, Konje, Retret)
│   Nouvo pi bon?
│   ├── WI → +2 pwen
│   └── NON → 0 pwen
│
├─→ ETAP 3: OKAZYON GRANDI
│   Plis opòtinite nan nouvo?
│   ├── WI → +2 pwen
│   └── NON → 0 pwen
│
├─→ ETAP 4: KILTI TRAVAY
│   Nouvo anviwonman pi bon?
│   ├── WI → +1 pwen
│   └── NON → 0 pwen
│
├─→ ETAP 5: DISTANS/COMMUTE
│   Nouvo pi kout?
│   ├── WI → +1 pwen
│   └── NON → -1 pwen
│
├─→ ETAP 6: RISK
│   Nouvo konpayi estab?
│   ├── WI → +1 pwen
│   └── NON → -2 pwen
│
└─→ TOTAL PWEN:
    ≥ 5 pwen → AKSEPTE ÒF
    3-4 pwen → NEGOSYE
    < 3 pwen → REFIZE

END
```

---

## Chapit 11: Rezoud Pwoblèm Sistematikman

### Metòd IDEAL

```
┌─────────────────────────────────────────────────────────────────┐
│                   METÒD IDEAL                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  I - IDANTIFYE pwoblèm nan                                     │
│  D - DEFINI ak konprann li                                     │
│  E - EKSPLORE solisyon posib                                   │
│  A - AJI sou pi bon solisyon                                   │
│  L - LESON - gade rezilta, aprann                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

EGZANP: "Mwen pa gen ase lajan chak mwa"

I - IDANTIFYE:
    Pwoblèm: Defisi lajan chak mwa

D - DEFINI:
    • Konbyen defisi? $200/mwa
    • Ki kote lajan ale? (fè lis depans)
    • Ki revni total? $2000/mwa

E - EKSPLORE SOLISYON:
    1. Redwi depans (kote?)
    2. Ogmante revni (kijan?)
    3. Toulède

A - AJI:
    • Elimine depans pa nesesè ($100)
    • Pran yon ti djòb wikenn ($150)
    • Total ekonomi: $250/mwa

L - LESON:
    Apre 1 mwa: Evalye rezilta
    Ajiste si nesesè
```

---

### Algorit Dyagnostik

```
ALGORIT: JWENN SOUS YON PWOBLÈM

TEKNIK "5 POUKISA" (5 Whys)

PWOBLÈM: Machin pa vle demarè

POUKISA 1: Poukisa machin pa vle demarè?
→ Batri vid

POUKISA 2: Poukisa batri vid?
→ Altènatè pa t charge li

POUKISA 3: Poukisa altènatè pa t charge?
→ Senti altènatè kase

POUKISA 4: Poukisa senti a kase?
→ Li te twò vye, pa t ranplase

POUKISA 5: Poukisa li pa t ranplase?
→ Pa t fè maintenance regilye

SOUS VREMAN: PA T FÈ MAINTENANCE!
SOLISYON: Kreye kalandriye maintenance

┌─────────────────────────────────────────────────────────────────┐
│  Pwoblèm sifas: Machin pa demarè                               │
│       ↓                                                        │
│  Pwoblèm entèmedyè: Batri, Altènatè, Senti                    │
│       ↓                                                        │
│  Sous fondamantal: Mank maintenance                           │
└─────────────────────────────────────────────────────────────────┘
```

---

### Algorit Priyorite (Matris Eisenhower)

```
MATRIS EISENHOWER:

           │  IJAN             │  PA IJAN
───────────┼───────────────────┼───────────────────
           │                   │
  ENPÒTAN  │  1. FÈ KOUNYE A  │  2. PLANIFYE
           │                   │
           │  • Ijans medikal │  • Egzèsis
           │  • Deadline jodi │  • Aprann nouvo
           │  • Kriz          │  • Relasyon
           │                   │  • Planifikasyon
───────────┼───────────────────┼───────────────────
           │                   │
PA ENPÒTAN │  3. DELEGUE      │  4. ELIMINE
           │                   │
           │  • Kèk imel      │  • Rezo sosyal
           │  • Kèk reyinyon  │  • TV san rezon
           │  • Kèk apèl      │  • Aktivite vid
           │                   │

ALGORIT:
POUR chak tach:
    SI enpòtan ET ijan → FÈ KOUNYE A
    SI enpòtan ET pa ijan → METE NAN KALANDRIYE
    SI pa enpòtan ET ijan → DELEGUE si posib
    SI pa enpòtan ET pa ijan → ELIMINE
FIN POUR
```

---

*Pwochen Pati: Pwobabilite nan Lavi*
