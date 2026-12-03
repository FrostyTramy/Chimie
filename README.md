# Redresoare de tensiune

Lecție completă după fișele R1–R13, rescrisă pe capitole, cu definiții, formule și exerciții rezolvate.

## Formule de ținut minte

| Ce | Formula | De reținut |
|---|---|---|
| Transformator, tensiuni | **N1/N2 = U1/U2** | raport direct |
| Transformator, curenți | **N1/N2 = I2/I1** | raport inversat |
| Transformator, putere | **U1 · I1 = U2 · I2** | P1 = P2 |
| Valoare maximă | **Umax = 1,41 · Uef** | voltmetrul arată Uef |
| Mono, valoare medie | **Uo = Umax / π** | π ≈ 3,14 |
| Mono, tensiune inversă | **Uinv max = Umax** | de la intrare |
| Punte, valoare medie | **Uo = 2 · Umax / π** | dublă față de mono |
| Punte, tensiune inversă | **Uinv = Umax / 2** | pe o diodă |
| Încărcare condensator | **ti = Rd · C** | repede (Rd mică) |
| Descărcare condensator | **τd = Rs · C** | încet (Rs mare) |
| Pierdere pe diodă | **≈ 0,6 V** | contează doar la Uo |

> π ≈ 3,14 · 1 µF = 10⁻⁶ F · 1 kΩ = 1000 Ω · 1 s = 1000 ms

---

## Cuprins

1. [Ce este un redresor (R1)](#1-ce-este-un-redresor-r1)
2. [Transformatorul de rețea (R2)](#2-transformatorul-de-rețea-r2)
3. [Redresorul monoalternanță (R3)](#3-redresorul-monoalternanță-r3)
4. [Parametrii redresorului monoalternanță (R4)](#4-parametrii-redresorului-monoalternanță-r4)
5. [Analiza redresorului monoalternanță (R5)](#5-analiza-redresorului-monoalternanță-r5)
6. [Filtre de netezire (R6)](#6-filtre-de-netezire-r6)
7. [Filtrarea cu condensator (R8)](#7-filtrarea-cu-condensator-r8)
8. [Redresorul monoalternanță cu filtru (R9)](#8-redresorul-monoalternanță-cu-filtru-r9)
9. [Redresorul dublă alternanță în punte (R10)](#9-redresorul-dublă-alternanță-în-punte-r10)
10. [Parametrii redresorului în punte (R11)](#10-parametrii-redresorului-în-punte-r11)
11. [Redresorul dublă alternanță cu priză mediană (R13)](#11-redresorul-dublă-alternanță-cu-priză-mediană-r13)

**Lanțul complet al unei surse de alimentare:**

```
Rețea 230 V ~  →  Transformator  →  Redresor  →  Filtru  →  Stabilizator
 (alternativ)     (coboară U)      (un sens)   (pulsații    (linie dreaptă,
                                                mici)        dioda Zener)
```

---

## 1. Ce este un redresor (R1)

> **Definiție.** Redresorul este un circuit electronic care transformă **curentul alternativ** în **curent continuu**. La fel face și cu tensiunea: din alternativă devine continuă.

### Alternativ sau continuu?

- **Curentul alternativ** își schimbă sensul pe rând: o jumătate de perioadă circulă într-un sens (alternanța **a**), apoi în sens invers (alternanța **b**), și tot așa.
- **Curentul continuu** circulă mereu în același sens, deci tensiunea are mereu aceeași polaritate (+ și −) la borne. **Nu trebuie să fie constant:** poate varia ca valoare, important e ca sensul să nu se schimbe.

### De ce avem nevoie de redresare?

Aparatele din casă funcționează în curent continuu, dar rețeaua ne dă tensiune **alternativă de 230 V**. Tensiunea e și prea mare, așa că mai întâi trebuie micșorată. Asta face **transformatorul electric**, pus **înaintea** redresorului.

---

## 2. Transformatorul de rețea (R2)

> **Definiție.** Transformatorul primește tensiunea alternativă **U1** în circuitul **primar** și o redă ca tensiune alternativă **U2**, cu **aceeași frecvență**, în circuitul **secundar**. La fel se întâmplă cu curenții: I1 în primar, I2 în secundar.

### Cum e construit

Pe un **miez de fier** sunt două înfășurări din sârmă de cupru:
- **bobina 1 (primarul)**, cu **N1** spire;
- **bobina 2 (secundarul)**, cu **N2** spire.

### Cum funcționează

Este un aparat **static**, adică nu are piese în mișcare. Se bazează pe **inducția electromagnetică** și merge **doar în curent alternativ**.

1. La intrare se aplică tensiunea alternativă U1, iar prin bobina 1 trece curentul alternativ I1.
2. Curentul I1 produce un câmp magnetic, iar câmpul dă un **flux magnetic** care trece prin miez.
3. Fluxul ajunge prin bobina 2 și induce în ea un curent alternativ, așa că la ieșire apare tensiunea alternativă U2.

### Formule

Puterea trece întreagă din primar în secundar: **P1 = P2**, adică **U1 · I1 = U2 · I2**.

| Mărime | Formula | Observație |
|---|---|---|
| Tensiuni | **N1 / N2 = U1 / U2** | raport direct |
| Curenți | **N1 / N2 = I2 / I1** | raport inversat |

> **Regula de ținut minte:** pe bobina cu mai multe spire tensiunea e **mare** și curentul e **mic**. Pe bobina cu mai puține spire tensiunea e **mică** și curentul e **mare**.

### Exerciții rezolvate

**Ex. 1.** N1 = 2000 spire, N2 = 100 spire, I2 = 40 mA. Calculează I1.
> N1/N2 = I2/I1, deci 2000/100 = 40 mA / I1. Rezultă I1 = 40 · 100 / 2000 = **2 mA**.

**Ex. 2.** N1 = 2000 spire, N2 = 100 spire, U2 = 20 V. Calculează U1.
> N1/N2 = U1/U2, deci U1 = 2000 · 20 / 100 = **400 V**.

**Ex. 3.** N1 = 1000 spire, N2 = 50 spire, U1 = 230 V. Calculează U2.
> U2 = U1 · N2 / N1 = 230 · 50 / 1000 = **11,5 V**.

---

## 3. Redresorul monoalternanță (R3)

> **Definiție.** E cel mai simplu redresor: o singură **diodă** pusă în serie cu rezistența de sarcină **Rs**. Lasă să treacă doar alternanțele pozitive.

- **Alternanța pozitivă (a):** dioda e polarizată direct, deci **conduce**. Curentul trece prin Rs, iar pe Rs apare o tensiune cu aceeași polaritate ca intrarea, așa că **Us = Ui**. De fapt Us e puțin mai mică, cu aproximativ 0,6 V care se pierd pe diodă, dar de obicei neglijăm diferența.
- **Alternanța negativă (b):** dioda e polarizată invers, deci **blocată**. Prin circuit nu trece curent, așa că **Us = 0**.

```
Intrare:   /\      /\          Ieșire:   /\      /\
          /  \    /  \                  /  \    /  \
     ----/----\--/----\--          ----/----\__/----\__
               \/      \/
```

> **Concluzie:** prin Rs curentul are mereu același sens, chiar dacă jumătate din timp e zero. Deci e **curent continuu**, iar tensiunea de ieșire își păstrează mereu polaritatea.

---

## 4. Parametrii redresorului monoalternanță (R4)

Transformatorul dă în secundar o tensiune tot alternativă, dar mai mică, care se aplică diodei. Pe Rs curentul vine sub formă de „cocoașe” într-un singur sens. Se numește **curent pulsatoriu** și este continuu, pentru că sensul nu se schimbă niciodată.

| Parametru | Formula |
|---|---|
| Valoarea medie a tensiunii de ieșire | **Uo = Umax / π** |
| Tensiunea inversă maximă pe diodă | **Uinv max = Umax** |

**Tensiunea inversă maximă** este cea mai mare tensiune pe care dioda trebuie s-o suporte cât timp e blocată, adică pe alternanța b. Trebuie să fie **mai mică decât tensiunea de străpungere Ustr** dată de producător, altfel dioda se distruge.

### Exercițiu rezolvat

**Ex.** Umax = 25 V. Calculează Uo și Uinv max.
> Uo = Umax / π = 25 / 3,14 = **7,96 V**
> Uinv max = Umax = **25 V**

---

## 5. Analiza redresorului monoalternanță (R5)

> **De reținut.** În curent alternativ voltmetrul arată **valoarea efectivă Uef**, nu valoarea maximă. Amplitudinea Umax o calculezi tu.

**Umax = 1,41 · Uef**

De exemplu, 5 V efectivi înseamnă Umax = 1,41 · 5 = 7,05 V.

### Când nu neglijăm dioda

Pe diodă se pierd aproximativ **0,6 V**. Asta schimbă un singur parametru:

- **Valoarea medie** se calculează din maximul de la **ieșire**: Umax ieșire = Umax intrare − 0,6 V, iar Uo = Umax ieșire / π.
- **Tensiunea inversă** rămâne egală cu maximul de la **intrare**, pentru că pe acela îl suportă dioda la borne: Uinv max = Umax intrare.

### Exercițiu rezolvat

Tensiunea de intrare are valoarea efectivă Uef = 10 V.

**a)** Amplitudinea: Umax = 1,41 · 10 = **14,1 V**
**b)** Valoarea medie: Uo = 14,1 / 3,14 ≈ **4,5 V**
**c)** Tensiunea inversă: Uinv max = Umax = **14,1 V**

**Dacă ținem cont de dioda de 0,6 V:**
- Umax ieșire = 14,1 − 0,6 = 13,5 V, deci Uo = 13,5 / 3,14 ≈ **4,3 V**
- Uinv max = Umax intrare = **14,1 V** (nu se schimbă)

---

## 6. Filtre de netezire (R6)

> **Definiție.** Filtrele de netezire sunt circuite care **micșorează pulsațiile** tensiunii redresate.

Tensiunea redresată are **pulsații mari**: sare mereu între 0 și Umax. Filtrul le reduce, iar tensiunea rămâne undeva între cele două valori. Procesul se numește **filtrare**, iar rezultatul e **tensiunea filtrată**.

Ce vrem de fapt la final este o tensiune **perfect constantă**, ca o linie dreaptă, numită **tensiune stabilizată**. Nu putem trece direct de la pulsații mari la linie dreaptă, așa că filtrarea e o **etapă intermediară obligatorie**. Ultima etapă, **stabilizarea**, elimină și pulsațiile mici și se face cu **dioda Zener**.

> **Ordinea:** redresare → filtrare → stabilizare

---

## 7. Filtrarea cu condensator (R8)

> **Definiție.** Filtrul este un condensator **electrolitic**, adică polarizat, cu o bornă + și una −. Se montează **în paralel** cu rezistența de sarcină Rs.

### 1. Încărcarea, rapidă (alternanța a)

Dioda conduce, iar condensatorul se încarcă până la **Umax**. Încărcarea se face prin rezistența diodei, **Rd**, care e mică. Asta înseamnă curent mare, deci condensatorul se încarcă **repede**, chiar dacă are capacitate mare.

**ti = Rd · C** (timpul de încărcare)

### 2. Descărcarea, lentă (alternanța b)

Dioda se blochează și se poartă ca un fir întrerupt, așa că C și Rs rămân deconectate de la intrare. Condensatorul se descarcă **prin Rs**. Rs e mare, deci curentul e mic, iar descărcarea e **lentă**.

**τd = Rs · C** (timpul de descărcare)

### 3. Ciclul se repetă

La următoarea alternanță pozitivă, dioda se deschide din nou abia când tensiunea de intrare o depășește pe cea a condensatorului. Atunci îl reîncarcă la Umax.

> **Important:** prin Rs curentul are mereu același sens. Pe durata a vine prin diodă, pe durata b vine din condensator. Deci este **curent continuu**. Condensatorul se descarcă mai încet decât se încarcă, pentru că Rs > Rd.

**Unități:** 1 µF = 10⁻⁶ F · 1 kΩ = 1000 Ω · 1 s = 1000 ms

### Exerciții rezolvate

**Ex. 1.** C = 100 µF, Rd = 30 Ω. Calculează timpul de încărcare.
> ti = Rd · C = 30 · 100 · 10⁻⁶ = 3000 · 10⁻⁶ s = 0,003 s = **3 ms**

**Ex. 2.** C = 100 µF, Rs = 2 kΩ. Calculează timpul de descărcare.
> τd = Rs · C = 2000 · 100 · 10⁻⁶ = 0,2 s = **200 ms**

---

## 8. Redresorul monoalternanță cu filtru (R9)

> **Ideea.** Condensatorul se încarcă repede și se descarcă încet, așa că „umple golurile” dintre alternanțe. Semnalul devine mai neted și pulsațiile scad.

Cât de bine filtrează depinde de **capacitatea C** și de **rezistența Rs**.

| Condensator | Ce se întâmplă | Rezultat |
|---|---|---|
| C mic (0,1 µF) | se descarcă complet înainte de următoarea alternanță | filtrare inutilă |
| C mai mare (1 µF) | nu mai apucă să se descarce complet | filtrare utilă |
| C mare (10 µF, 100 µF) | tensiunea scade foarte puțin | aproape o linie dreaptă |

> **Concluzie:** cu un condensator **mai mare** filtrarea e **mai bună**, iar **valoarea medie** a tensiunii de ieșire **crește**.

---

## 9. Redresorul dublă alternanță în punte (R10)

> **Definiție.** Redresorul în punte are **4 diode** și folosește **ambele alternanțe**. Păstrează avantajele redresorului monoalternanță și scapă de dezavantajul lui, care era că pierdea o jumătate din semnal.

- **Alternanța pozitivă (a):** conduc **D2 și D4**, polarizate direct (+ pe anod, − pe catod). D1 și D3 sunt blocate. Ieșirea e egală cu intrarea, cu același semn.
- **Alternanța negativă (b):** conduc **D1 și D3**. D2 și D4 sunt blocate. Curentul trece prin Rs **în același sens** ca înainte, deci ieșirea e egală cu intrarea, dar cu semnul inversat.

Pe ambele alternanțe curentul pleacă de la borna + a intrării, trece prin diodele deschise și prin Rs, apoi se întoarce la borna −.

```
Intrare:   /\      /\          Ieșire:   /\  /\  /\  /\
          /  \    /  \                  /  \/  \/  \/  \
     ----/----\--/----\--          ----/----------------\--
               \/      \/
```

> **Atenție:** curentul trece doar prin diode deja deschise de o tensiune de polarizare directă. Curentul **nu poate deschide** singur o diodă.

> **Concluzie:** prin Rs curentul are mereu același sens, aici sensul acelor de ceas, deci e **curent continuu**. Us are mereu aceeași polaritate.

---

## 10. Parametrii redresorului în punte (R11)

| Parametru | Formula | De ce |
|---|---|---|
| Valoarea medie | **Uo = 2 · Umax / π** | sunt redresate ambele alternanțe, deci e dublă față de mono |
| Tensiunea inversă pe o diodă | **Uinv = Umax / 2** | când sunt blocate, două diode suportă împreună Umax, deci fiecăreia îi revine jumătate |

### Puntea desenată ca romb

Deseori puntea apare desenată ca un romb, dar e exact aceeași schemă ca cea dreptunghiulară.

- **Intrările** sunt în colțurile unde diodele sunt **diferite**: anod cu catod.
- **Ieșirile** sunt în colțurile unde diodele sunt **la fel**: anod cu anod, catod cu catod.

### Exercițiu rezolvat

**Ex.** Umax = 12 V. Calculează Uo și Uinv.
> Uo = 2 · 12 / 3,14 = **7,64 V**
> Uinv = 12 / 2 = **6 V**

---

## 11. Redresorul dublă alternanță cu priză mediană (R13)

> **Definiție.** Redresorul dublă alternanță redresează **ambele alternanțe**. Varianta cu priză mediană folosește **2 diode** și un transformator al cărui secundar are un punct scos **exact la mijloc**.

**Priza mediană** este punctul **B**, aflat exact la jumătatea secundarului, între capetele A și C.

| Între punctele | Amplitudinea tensiunii |
|---|---|
| A – C | **2 · Umax** (tot secundarul) |
| A – B | **Umax** (jumătate) |
| B – C | **Umax** (jumătate) |

- **Alternanța a:** conduce **D1**, D2 e blocată.
- **Alternanța b:** conduce **D2**, D1 e blocată.
