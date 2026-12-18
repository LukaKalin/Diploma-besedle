# Optimalno reševanje igre Besedle

Diplomska naloga – Fakulteta za računalništvo in informatiko, Univerza v Ljubljani

**Avtor:** Luka Kalin  
**Mentor:** doc. dr. Tomaž Hočevar  
**Vir:** Bertsimas D, Paskov A. [An Exact and Interpretable Solution to Wordle](https://auction-upload-files.s3.amazonaws.com/Wordle_Paper_Final.pdf)

---

## Opis

Besedle je popularna slovenska različica besedne igre Wordle, kjer ugibamo skrito besedo s povratnimi informacijami o pravilnih črkah na pravih mestih in preostalih črkah, ki niso na pravem mestu.

Ta projekt implementira **optimalni algoritem za reševanje igre Besedle** z uporabo dinamičnega programiranja (Bellmanova enačba). Algoritem poišče strategijo ugibanja, ki minimizira pričakovano število ugibanj.

V* (optimalna vrednost) predstavlja pričakovano število ugibanj optimalne strategije.

---

## Struktura repozitorija

```
Diploma-besedle/
├── src/
│   └── wordle_solver.cpp    # Implementacija DP algoritma v C++
├── scripts/
│   ├── parse_sloleks.py     # Parser za morfološki leksikon Sloleks 3.0
│   └── prepare_wordlists.py # Priprava besednih seznamov po dolžinah
├── data/
│   ├── besede_resitve.txt   # Vse rešitve iz Sloleksa (frekvenca ≥ 200)
│   ├── besede_ugibanja.txt  # Vsa ugibanja iz Sloleksa (frekvenca ≥ 1)
│   ├── besedle_resitve.txt  # Rešitve iz igre Besedle (1861 besed)
│   ├── besedle_ugibanja.txt # Ugibanja iz igre Besedle (3956 besed)
│   ├── resitve_3.txt ...    # Besedni seznami po dolžinah (3-15 črk)
│   ├── resitve_3_200.txt, resitve_3_300.txt,
│   │   resitve_4_300.txt, resitve_4_500.txt   # Podmnožice za kratke besede
│   └── resitve_5_<n>.txt    # Naključne podmnožice besed Besedle (n = 200, 500, 750, 1000, 1200, 1500; seme 42)
└── results/                 # Izpisi in povzetki izračunov (opis spodaj)
```

---

## Kako zagnati

### Zahteve
- C++ prevajalnik z podporo za C++17 in OpenMP
- Python 3.x (za skripte)

### Prevajanje (Linux)
```bash
g++ -O3 -fopenmp -o wordle_solver src/wordle_solver.cpp
```

### Prevajanje (Windows – Visual Studio)
Odpri projekt v Visual Studio 2022, nastavi:
- `C/C++` → `Language` → `OpenMP Support` → **Yes**
- Zgradi v **Release** načinu

### Zagon
```bash
./wordle_solver
```
Program bere besedne datoteke iz delovne mape. Kopiraj jih vanjo ali nastavi delovno mapo na data/ (v Visual Studiu: Project → Properties → Debugging → Working Directory).

Izpis gre v konzolo. Če ga želiš shraniti, ga preusmeri:
```bash
./wordle_solver > izpis.txt
```

### Koraki v `main`
Funkcija `main` izvede za vsak nabor v vektorju `testi` do štiri korake:

1. **DP izračun** – `compute_V`: izračuna V* in čas.
2. **Eksperimentalna potrditev** – simulacija z optimalno strategijo (`evaluiraj_optimalno`); uporablja memo tabelo iz koraka 1.
3. **Primerjava strategij** – naključna in hevristična strategija (`evaluiraj`), neodvisno od DP.
4. **Optimalni prvi ugib** – preizkusi vse začetne besede; uporablja memo tabelo iz koraka 1.

Koraki 2 in 4 zahtevajo korak 1. Privzeto je v `testi` vključen samo majhen nabor; ostale nabore odkomentiraj po potrebi.
Eksperiment praga memoizacije je na koncu `main` v komentarju (`/* ... */`).

**Opozorilo o času:** čas raste eksponentno z velikostjo nabora. Okvirno (lokalni računalnik, 8 jeder): 200 besed približno 0,2 s, 1000 besed približno 18 min, 1500 besed približno 11,5 ure. Polni nabor Besedle (1861 besed) je trajal 129 ur na strežniku s 6 jedri.

### Priprava besednih seznamov
```bash
# Najprej razčleni Sloleks (zahteva Sloleks 3.0 XML datoteke)
python scripts/parse_sloleks.py

# Pripravi besedne sezname po dolžinah
python scripts/prepare_wordlists.py
```

---

## Implementirane optimizacije

Iz članka Bertsimas & Paskov:
1. **Skrajšanje horizonta** – omejeno število ugibanj
2. **Dva kandidata** → V* = 1,5 – robni pogoj brez rekurzije
3. **Predizračun obarvanj** – tabela vseh kombinacij
4. **Obrezovanje s spodnjimi mejami** – zgodnje odrezanje slabih ugibanj
5. **Prioriteta kandidatov** – optimalen vrstni red ugibanj

Lastne optimizacije:
- **Paralelizacija z OpenMP** – vzporedno preizkušanje ugibanj
- **Večnitno varna memoizacija** – mutex zaščita memo tabele
- **Ključ z bitno masko** – kompaktna predstavitev množice kandidatov

---

## Rezultati

Vrednosti V* so neodvisne od strojne opreme, časi pa ne. Če ni navedeno drugače, so časi izmerjeni na fakultetnem strežniku (Intel Xeon E5-2650 v4, 6 jeder). Eksperimenti s podmnožicami (memoizacija, prag, časovna zahtevnost) so bili izvedeni na lokalnem računalniku (AMD Ryzen 7 9700X, 8 jeder).


### Besedle (petčrkovne besede)
| Besed | Max potez | V*    | Optimalni začetek | Čas    |
|-------|-----------|-------|-------------------|--------|
| 1861  | 6         | 3,395 | **TOREK**         | 129 ur |

### Sloleks baza – različne dolžine besed (fakultetni strežnik, 6 jeder)
| Dolžina | Besed | Max potez | V*    | Optimalni začetek | Čas       |
|---------|-------|-----------|-------|-------------------|-----------|
| 3       | 200   | 9         | 3,985 | SOK               | 39 min    |
| 3       | 300   | 9         | 4,347 | DOK               | 3,2 ure   |
| 4       | 300   | 8         | 3,317 | KALO              | 16 min    |
| 4       | 500   | 8         | 3,558 | KALO              | 5,1 ure   |
| 5       | 1861  | 6         | 3,395 | TOREK             | 129 ur    |
| 6       | 2566  | 7         | 3,080 | KRTINA            | 7,4 ure   |
| 7       | 2943  | 7         | 2,863 | KAROTEN           | 1,5 ure   |
| 8       | 2926  | 6         | 2,692 | KLARINET          | 2,1 min   |
| 9       | 2684  | 6         | 2,561 | PODARITEV         | 34,5 s    |
| 10      | 2164  | 5         | 2,414 | POLRESNICA        | 8,5 s     |
| 11      | 1613  | 5         | 2,280 | REDOVALNICA       | 2,3 s     |
| 12      | 1128  | 4         | 2,176 | NARKOLEPSIJA      | 0,76 s    |
| 13      | 691   | 4         | 2,100 | RAZPREDELNICA     | 0,19 s    |
| 14      | 385   | 3         | 2,034 | NESORAZMERNOST    | 0,03 s    |
| 15      | 203   | 3         | 2,005 | PROFESIONALIZEM   | 0,006 s   |

**Opažanja:**
- Z večjo dolžino besed V* pada – daljše besede je lažje ugibati, ker vsako ugibanje da več informacije.
- Z večjim naborom besed V* raste – večji slovar pomeni težjo igro.
- Čas izračuna eksponentno raste z velikostjo nabora.

---

## Časovna zahtevnost (petčrkovne besede, lokalni računalnik, 8 jeder)

| Besed | 200    | 500  | 750     | 1000   | 1200     | 1500      |
|-------|--------|------|---------|--------|----------|-----------|
| Čas   | 0,16 s | 14 s | 2,4 min | 18 min | 1,8 ure  | 11,5 ure  |

Izračun za polni nabor (1861 besed, 129 ur) je bil izveden na strežniku s 6 jedri, zato ni neposredno primerljiv s temi časi.

---

## Eksperimentalna potrditev

Izračunani V* je bil preverjen s simulacijo iger z optimalno strategijo. Strategija na vsakem koraku izbere ugibanje, ki minimizira V* naslednjega stanja; pri izbiri ugibanja se upošteva celoten nabor besed (enako kot v DP algoritmu), vrednosti pa so že shranjene v memo tabeli. Povprečno število ugibanj v simulaciji je v vseh primerih natanko enako izračunanemu V*.

| Dolžina | Besed | V* izračunan | V* eksperiment | Razlika |
|---------|-------|--------------|----------------|---------|
| 3       | 200   | 3,985        | 3,985          | 0       |
| 4       | 300   | 3,317        | 3,317          | 0       |
| 6       | 2566  | 3,080        | 3,080          | 0       |
| 7       | 2943  | 2,863        | 2,863          | 0       |
| 8       | 2926  | 2,692        | 2,692          | 0       |
| 9       | 2684  | 2,561        | 2,561          | 0       |
| 10      | 2164  | 2,414        | 2,414          | 0       |
| 11      | 1613  | 2,280        | 2,280          | 0       |
| 12      | 1128  | 2,176        | 2,176          | 0       |
| 13      | 691   | 2,100        | 2,100          | 0       |
| 14      | 385   | 2,034        | 2,034          | 0       |
| 15      | 203   | 2,005        | 2,005          | 0       |

---

## Vpliv memoizacije in praga velikosti shranjenih stanj

Funkcija `compute_V` ima dodaten parameter `max_memo_n` (privzeto `INT_MAX`).
Rezultat se v memoizacijsko tabelo shrani samo za stanja z največ `max_memo_n`
kandidati; za večja stanja se vrednost izračuna vsakič znova. Vrednost `0`
pomeni izračun brez memoizacije.

Eksperiment je bil izveden na naključnih podmnožicah petčrkovnih besed iz nabora
Besedle (200, 500, 750 in 1000 besed, seme 42, `max_potez = 6`, 8 niti, lokalni računalnik).
Primerjani sta različici z memoizacijo (brez omejitve praga) in brez nje;
V* je pri vseh nastavitvah enak.

| Besed | Čas z memo | Čas brez memo | Razmerje časov | Klici z memo | Klici brez memo | Razmerje klicev |
|-------|------------|---------------|----------------|--------------|-----------------|-----------------|
| 200   | 0,14 s     | 0,22 s        | 1,5            | 50.993       | 58.155          | 1,1             |
| 500   | 12,9 s     | 27,6 s        | 2,1            | 2.299.711    | 3.850.747       | 1,7             |
| 750   | 137 s      | 373 s         | 2,7            | 17.033.877   | 35.359.745      | 2,1             |
| 1000  | 1324 s     | 4720 s        | 3,6            | 120.997.055  | 724.517.729     | 6,0             |

Vpliv praga `max_memo_n` pri 1000 besedah:

| Prag          | Čas    | Velikost tabele | Število klicev |
|---------------|--------|-----------------|----------------|
| brez omejitve | 1324 s | 3.282.204       | 120.997.055    |
| 100           | 1106 s | 3.275.721       | 122.227.324    |
| 50            | 1027 s | 3.228.849       | 124.790.939    |
| 20            | 1085 s | 2.857.836       | 133.308.798    |

Vpliv praga `max_memo_n = 20` glede na izračun brez omejitve:

| Besed | Zmanjšanje tabele | Povečanje števila klicev |
|-------|-------------------|--------------------------|
| 500   | 5,2 %             | 1,1 %                    |
| 750   | 8,5 %             | 3,7 %                    |
| 1000  | 12,9 %            | 10,2 %                   |

**Opažanja:**
- Prednost memoizacije narašča z velikostjo nabora.
- Nižji prag zmanjša tabelo, vendar poveča število klicev.
- Časi med pragi so znotraj merskega šuma, zato so za primerjavo zanesljivejša števila klicev.

---

## Primerjava strategij (petčrkovne besede Besedle, 1861 besed)

| Strategija   | Povprečno število ugibanj |
|--------------|---------------------------|
| Naključna    | 3,965                     |
| Hevristična  | 3,658                     |
| DP optimalna | 3,395                     |

Rezultat naključne strategije je dobljen z enim zagonom s semenom 42.

---

## Datoteke z rezultati (`results/`)

| Datoteka | Vsebina |
|----------|---------|
| `besedle_rezultat.txt` | DP za Besedle (1861 besed): V*, optimalna začetna beseda, čas (strežnik, 6 jeder) |
| `primerjavaStrategij_n5_Besedle.txt` | Naključna in hevristična strategija za 1861 besed |
| `outputCasZahtevnost_5.txt`, `casovna_zahtevnost.xlsx` | Časovna zahtevnost (200–1500 besed, lokalni računalnik) in povzetek v Excelu |
| `outputExpMEMO_5_<n>.txt`, `rezultati_prag_memoizacije.xlsx` | Eksperiment memoizacije in praga (n = 200, 500, 750, 1000) in povzetek |
| `outputExpFIXED.txt`, `rezultati_eksperimentalna_potrditev.xlsx` | Eksperimentalna potrditev (simulacija) |
| `rezultati_n3_300.txt`, `rezultati_n4_300.txt`, `rezultati_n6_n7_n8.txt`, `rezultati_n9_do_n15.txt` | Izpisi DP za besede različnih dolžin |
| `rezultati_n3_200_n4_500_n5_500.txt` | Izpisi DP za 3-črkovne (200 besed) in 4-črkovne (500 besed); vsebuje tudi stari nabor 500 petčrkovnih besed, ki ga naloga ne uporablja |
| `rezultatiOPT_ZAC_BESEDE.txt`, `rezultatiOPT_ZAC_BESEDE_3_300_4_500.txt` | Optimalne začetne besede |
| `rezultati_optimalne_strategije.xlsx` | Povzetek optimalnih strategij |

**Opomba:** v izpisu za Besedle (1861 besed, `besedle_rezultat.txt`) sta števca `Memo hits` in `Compute calls` zaradi prekoračitve tipa `int` napačna (negativna), zato ju ne uporabljamo. Velikost memo tabele (157.135.761 vnosov) in V* sta pravilna.

---

## Besedišče

Besede so pridobljene iz:
- **Sloleks 3.0** – morfološki leksikon slovenščine (CLARIN.SI)
- **Besedle** – slovenska različica igre Wordle ([besedle.com](https://besedle.com))
