# Kominote TWOKECRYPTO
# PATI 3: Pwobabilite nan Lavi Chak Jou

## Chapit 12: Konprann Chans

### Ki Sa Pwobabilite Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                    PWOBABILITE                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PWOBABILITE = Mezi chans yon bagay rive                       │
│                                                                 │
│  FÒMIL FONDAMANTAL:                                            │
│                                                                 │
│                    Nonm rezilta favorab                        │
│  P(Evènman) = ─────────────────────────────                    │
│                    Nonm rezilta total posib                    │
│                                                                 │
│  ECHÈL: 0 (enposib) → 1 (sèten) oswa 0% → 100%                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp Fondamantal

```
EGZANP 1: WOULE YON DE (Dice)

Rezilta posib: 1, 2, 3, 4, 5, 6 (6 total)

P(jwenn 4) = 1/6 = 16.67%
P(jwenn nonm pè) = 3/6 = 1/2 = 50%
P(jwenn < 4) = 3/6 = 50%
P(jwenn 7) = 0/6 = 0% (enposib)


EGZANP 2: TRE KAT

Nan yon pakèt 52 kat:
• 4 As
• 13 kè
• 26 kat rouj

P(tire yon As) = 4/52 = 1/13 = 7.7%
P(tire yon kè) = 13/52 = 1/4 = 25%
P(tire kat rouj) = 26/52 = 1/2 = 50%


EGZANP 3: LAVI REYÈL

100 machin nan yon faktori, 5 gen defò:
P(achte machin ak defò) = 5/100 = 5%
P(achte bon machin) = 95/100 = 95%
```

---

### Règ Konpleman

```
┌─────────────────────────────────────────────────────────────────┐
│                    RÈG KONPLEMAN                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  P(A pa rive) = 1 - P(A rive)                                  │
│                                                                 │
│  Si chans pou fè lapli = 30%                                   │
│  Alòs chans pa fè lapli = 70%                                  │
│                                                                 │
│  ITILIZASYON:                                                   │
│  Parfwa pi fasil kalkile sa ou PA vle                          │
│  epi soustrè de 1                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

EGZANP:
Chans pou PA jwenn aksidan nan yon ane = 98%
Chans pou jwenn aksidan = 1 - 0.98 = 2%

Si ou kondi pandan 30 an:
Chans pou JANM gen aksidan = 0.98^30 = 54.5%
Chans pou gen omwen 1 aksidan = 1 - 0.545 = 45.5%
```

---

## Chapit 13: Risk ak Rekonpans

### Evalye Risk nan Lavi

```
MATRIS RISK:

           │  CHANS FÈB        │  CHANS MWAYÈN    │  CHANS WO
───────────┼───────────────────┼──────────────────┼─────────────
           │                   │                  │
  KONSEKANS│  • Maladi ra grav │ • Aksidan machin │ • Grip
  GRAV     │    Surveye        │   Asirans KRIT   │  Vaksen!
           │                   │                  │
───────────┼───────────────────┼──────────────────┼─────────────
           │                   │                  │
  KONSEKANS│  • Vòl idantite   │ • Pèdi travay    │ • Trafik
  MWAYÈN   │    Pwoteksyon baz │   Epay ijans    │  Planifye
           │                   │                  │
───────────┼───────────────────┼──────────────────┼─────────────
           │                   │                  │
  KONSEKANS│  • Pèdi $5        │ • Reta nan travay│ • Bliye kle
  FÈB      │    Inyore         │   Kalandriye     │  Kopi kle
           │                   │                  │

PRIYORITE:
WO CHANS + GRAV KONSEKANS = AKSYON IJAN
FÈB CHANS + FÈB KONSEKANS = PA ENKYETE
```

---

### Kalkile Risk Finansye

```
EGZANP: ENVESTI $1000

OPSYON A: KON EPAY BANK (Garanti)
├── Chans pèdi: 0%
├── Retou garanti: 2%/an = $20
└── Risk Score: 1/10

OPSYON B: OBLIGASYON (Bond)
├── Chans pèdi: 5%
├── Retou mwayèn: 5%/an = $50
└── Risk Score: 3/10

OPSYON C: AKSYON (Stocks)
├── Chans pèdi: 30% (nan yon ane)
├── Retou mwayèn: 10%/an = $100
└── Risk Score: 6/10

OPSYON D: CRYPTO
├── Chans pèdi: 50%+
├── Retou potansyèl: 50%+ oswa -80%
└── Risk Score: 9/10

RÈG JENERAL:
Pi wo risk = Pi wo potansyèl retou
Pi ba risk = Pi ba potansyèl retou
```

---

## Chapit 14: Esperans Matematik

### Ki Sa Esperans Matematik Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                   ESPERANS MATEMATIK                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Esperans = Valè mwayèn ou ta espere nan longtan               │
│                                                                 │
│  FÒMIL:                                                         │
│  E(X) = Σ (valè × pwobabilite)                                 │
│                                                                 │
│  = (Rezilta1 × P1) + (Rezilta2 × P2) + ...                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Egzanp: Jwèt Bòlèt/Casino

```
EGZANP 1: WOULE DE POU $10

Règ: Si ou jwenn 6, ou genyen $50. Sinon, ou pèdi $10.

P(6) = 1/6
P(pa 6) = 5/6

ESPERANS:
E = ($50 × 1/6) + (-$10 × 5/6)
E = $8.33 - $8.33
E = $0

Jwèt sa a JIS (fair game)!


EGZANP 2: BÒLÈT AYITI (simplified)

Achte tikè: $1
Chans genyen gwo lo: 1/100,000
Pri gwo lo: $50,000

ESPERANS:
E = ($50,000 × 1/100,000) + (-$1 × 99,999/100,000)
E = $0.50 - $0.99999
E = -$0.50

POU CHAK $1 OU JWE, OU PÈDI $0.50 AN MWAYÈN!

┌─────────────────────────────────────────────────────────────────┐
│  ⚠️ TOUT JWÈ AZARD GEN ESPERANS NEGATIF!                       │
│     Se konsa kazino fè lajan.                                  │
│     "The house always wins" - matematikmam vre!               │
└─────────────────────────────────────────────────────────────────┘
```

---

### Esperans nan Desizyon Biznis

```
EGZANP: LANSE NOUVO PWODUI

SENARYO POSIB:
A) Siksè (30% chans): Pwofi $100,000
B) Mwayèn (50% chans): Pwofi $20,000
C) Echèk (20% chans): Pèt -$50,000

ESPERANS:
E = ($100,000 × 0.30) + ($20,000 × 0.50) + (-$50,000 × 0.20)
E = $30,000 + $10,000 - $10,000
E = $30,000

KONKLIZYON: Pwojè a gen esperans pozitif!
            Li vo lapenn eseye (si ou ka absòbe risk la)


EGZANP 2: ASIRANS

Ou peye $1,200/an pou asirans kay
Chans pou pèdi kay (dife, inondasyon): 1%
Valè kay: $200,000

SAN ASIRANS:
E = (-$200,000 × 0.01) + ($0 × 0.99) = -$2,000

AK ASIRANS:
E = (-$1,200 × 1.00) = -$1,200

→ Asirans ekonomize ou $800 an esperans!
```

---

## Chapit 15: Lwa Gwo Nonm

### Prensip La

```
┌─────────────────────────────────────────────────────────────────┐
│                   LWA GWO NONM                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Plis ou fè eksperyans, plis rezilta ap pwoche esperans        │
│                                                                 │
│  EGZANP: Lanse yon pyès                                        │
│                                                                 │
│  10 lanse: Ka jwenn 7 tèt, 3 ke (70% tèt)                     │
│  100 lanse: Ka jwenn 55 tèt, 45 ke (55% tèt)                  │
│  1000 lanse: Ap jwenn ~500 tèt, ~500 ke (50% tèt)             │
│  10000 lanse: Ap jwenn ~5000 tèt (prèske egzakteman 50%)      │
│                                                                 │
│  Plis N gwo → Plis rezilta pwoche 50%                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Aplikasyon nan Lavi

```
POUKISA SA ENPÒTAN:

1. PA JIJ SOU TI ECHANTIYON
   "Mwen te ale 2 restoran chinwa, yo pa t bon"
   → 2 restoran PA reprezante tout restoran chinwa!

2. KAZINO TOUJOU GENYEN
   Nan longtan, ak anpil jwè, kazino ap fè pwofi
   Règ matematik garanti sa

3. ASIRANS FONKSYONE
   Konpayi asirans ka predi pèt aktyèl
   paske yo gen anpil kliyan

4. ENVÈSTISMAN LONG-TERM
   Aksyon ka monte/desann chak jou
   Men nan 20+ ane, yo istorikman monte ~10%/an

RÈG PRATIK:
┌─────────────────────────────────────────────────────────────────┐
│  N < 30: Pa fè konklizyon solid                                │
│  N = 30-100: Kòmanse wè pattern                                │
│  N > 100: Rezilta ap estabilize                                │
│  N > 1000: Rezilta trè prediksib                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## Chapit 16: Byas Sivivan (Survivorship Bias)

### Ki Sa Byas Sivivan Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│                   BYAS SIVIVAN                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Ou wè sèlman sa ki "siviv" oswa reyisi                       │
│  Ou pa wè sa ki echwe oswa disparèt                           │
│                                                                 │
│  REZILTA: Ou panse siksè pi fasil pase li ye                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

EGZANP KLASIK:

"Jeff Bezos te kite travay li pou kòmanse Amazon"
"Bill Gates te kite Harvard"

SA OU PA TANDE:
- 1000 lòt moun ki te fè menm bagay e ki echwe
- Yo pa fè nouvèl paske yo pa reyisi

VIZUALIZASYON:
┌─────────────────────────────────────────┐
│  ★★★                 SA OU WÈ          │
│  (5 siksè)                              │
├─────────────────────────────────────────┤
│  ✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗✗  │
│  (995 echèk)        SA OU PA WÈ        │
└─────────────────────────────────────────┘
```

---

### Egzanp Byas Sivivan

```
1. MOUN RICH
   "Li te kòmanse san anyen e li vin milyadè!"

   REYALITE:
   Pou chak milyadè ki kòmanse san anyen,
   gen 10,000 moun ki te eseye e ki echwe

2. RESTORAN
   "Restoran nan katye a genyen 10 an"

   REYALITE:
   60% restoran fèmen nan premye ane
   80% fèmen nan 5 an
   Ou sèlman wè sa ki siviv

3. MIZIK/SINEMA
   "Tout aktè/mizisyen rich"

   REYALITE:
   99% aktè/mizisyen pa ka viv de travay yo
   Ou sèlman tande de 1% ki reyisi

4. ENVÈSTISMAN
   "Fon sa a bat mache a 10 ane!"

   REYALITE:
   Fon ki mal pèfòme fèmen oswa fizyone
   Sèlman sivivan yo parèt nan istwa
```

---

### Kijan pou Konbat Byas Sivivan

```
ESTRATEJI:

1. MANDE "KI SA KI MANKE?"
   ┌─────────────────────────────────────────────┐
   │  Lè ou wè siksè, mande:                    │
   │  "Konbyen moun te eseye menm bagay la      │
   │   e ki pa reyisi?"                         │
   └─────────────────────────────────────────────┘

2. CHÈCHE "BASE RATE"
   Anvan ou fè yon bagay, chèche estatistik:
   • Konbyen biznis nan sektè sa reyisi?
   • Ki pousantaj moun ki fè sa reyisi?

3. ETIDYE ECHÈK
   Aprann de echèk otan ke siksè
   • Poukisa yo echwe?
   • Ki erè yo te fè?

4. PA KOPYE SAN KONPRANN
   Jis paske yon moun reyisi ak yon metòd
   PA vle di metòd la ap travay pou ou

EGZANP BON PANSE:
Move: "Steve Jobs te kite kolèj, mwen ta dwe fè sa tou"
Bon: "Ki pousantaj moun ki kite kolèj ki reyisi?
      Ki kondisyon spesyal Steve Jobs te genyen?"
```

---

## Chapit 17: Pwobabilite Kondisyonèl

### Ki Sa Li Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│              PWOBABILITE KONDISYONÈL                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  P(A | B) = Pwobabilite A, SI B deja rive                      │
│                                                                 │
│  FÒMIL:                                                         │
│              P(A ak B)                                         │
│  P(A | B) = ──────────                                         │
│                P(B)                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

EGZANP SENP:

Sak gen 3 boul rouj, 2 boul ble

P(tire rouj) = 3/5 = 60%

SI ou deja tire yon rouj (e pa remete l):
P(tire rouj | premye te rouj) = 2/4 = 50%

Sitiyasyon chanje apre premye evènman!
```

---

### Egzanp Pratik

```
EGZANP: TÈS MEDIKAL

Yon maladi afekte 1% popilasyon
Tès la gen 90% presizyon

SI tès la pozitif, ki chans ou gen maladi a?

REPONS ENTWITIF: 90%?
REPONS KÒRÈK: SÈL 8.3%!

POUKISA:
┌─────────────────────────────────────────────────────────────────┐
│  Nan 1000 moun:                                                │
│  • 10 gen maladi (1%)                                          │
│  • 990 pa gen maladi                                           │
│                                                                 │
│  TÈS YO:                                                        │
│  • 10 malad: 9 teste pozitif (90% presizyon)                  │
│  • 990 pa malad: 99 teste pozitif (10% fo-pozitif)            │
│                                                                 │
│  TOTAL POZITIF: 9 + 99 = 108                                   │
│  VRE MALAD PAMI POZITIF: 9/108 = 8.3%                         │
└─────────────────────────────────────────────────────────────────┘

LESON: Lè yon kondisyon ra, menm bon tès ka twonpe!
```

---

### Baze Rate Fallacy

```
┌─────────────────────────────────────────────────────────────────┐
│              BAZE RATE FALLACY                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Erè: Inyore frekans jeneral (base rate) lè ou evalye         │
│                                                                 │
│  EGZANP:                                                        │
│  "Li abiye ak kostim chè, li dwe rich"                        │
│                                                                 │
│  REYALITE:                                                      │
│  • 90% moun ak kostim chè PA rich (yo jis vle parèt)         │
│  • 10% moun ak kostim chè rich                                │
│  • Baze rate: Mwens rich > plis rich                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

LÒT EGZANP:

"Li ale Harvard, li dwe entèlijan"
Base rate: Harvard aksepte 5%
Men: Gen moun rich/legacy ki antre san merit

"Biznis la nan Silicon Valley, li dwe bon"
Base rate: 90%+ startups echwe
Kote a pa garanti siksè
```

---

*Pwochen Pati: Lajan ak Finans*
