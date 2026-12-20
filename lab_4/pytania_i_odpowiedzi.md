# Lab 4 – Odbiornik FM i dekoder RDS: pytania i odpowiedzi

Zestawienie pytań, które się pojawiły podczas pracy nad ćwiczeniem, razem z odpowiedziami.
Pytania są w kolejności tematycznej, od ogólnego celu ćwiczenia do szczegółów RDS.

## Spis treści

1. [Cel i streszczenie ćwiczenia](#1-cel-i-streszczenie-ćwiczenia)
2. [Czym jest MPX?](#2-czym-jest-mpx)
3. [Czym jest mono?](#3-czym-jest-mono)
4. [Czym jest pilot?](#4-czym-jest-pilot)
5. [Czym są L i P?](#5-czym-są-l-i-p)
6. [Czym jest DSB-SC?](#6-czym-jest-dsb-sc)
7. [Jak z MPX wyciągamy mono, pilota, stereo i RDS?](#7-jak-z-mpx-wyciągamy-mono-pilota-stereo-i-rds)
8. [Czym jest pre-emfaza?](#8-czym-jest-pre-emfaza)
9. [Czym jest de-emfaza?](#9-czym-jest-de-emfaza)
10. [Czym jest „D (DEM) faza”? (dyskryminator fazowy)](#10-czym-jest-d-dem-faza-dyskryminator-fazowy)
11. [Czym jest RDS i jaka jest jego nośna?](#11-czym-jest-rds-i-jaka-jest-jego-nośna)
12. [Co dzieje się w kodzie, w całości](#12-co-dzieje-się-w-kodzie-w-całości)
13. [Pytania, które może zadać prowadzący](#13-pytania-które-może-zadać-prowadzący)

---

## 1. Cel i streszczenie ćwiczenia

**Cel:** zbudować od zera, wyłącznie na NumPy i SciPy, odbiornik radia FM z dekoderem RDS.
Wejściem są surowe próbki IQ z kluczyka RTL-SDR (albo z nagrania, albo z sygnału syntetycznego).
Wyjściem są dźwięk (mono i stereo) oraz dane stacji: PI, PS i RadioText.
Ćwiczenie pokazuje, jak z jednego sygnału radiowego wydobyć kilka informacji naraz: audio, stereo i dane cyfrowe.

**Jak to działa w skrócie:**

1. IQ z RTL-SDR. Odbiornik jest nastrojony 250 kHz obok stacji (91,6 MHz), żeby zakłócenie DC tunera nie wypadło na sygnale.
2. Przesunięcie stacji na 0 Hz, filtr i decymacja do 228 kHz.
3. Demodulacja FM: różnica faz kolejnych próbek daje częstotliwość chwilową, czyli sygnał MPX.
4. MPX zawiera mono (L+P) do 15 kHz, pilot 19 kHz, stereo (L−P) wokół 38 kHz i RDS wokół 57 kHz.
5. Dźwięk: filtr 15 kHz, de-emfaza 50 µs, przepróbkowanie do 48 kHz. Stereo odtwarzane z fazy pilota.
6. RDS: BPSK na nośnej 57 kHz, 1187,5 bit/s. Przesunięcie do 0 Hz, filtr dopasowany, odtworzenie taktu (Gardner), dekodowanie różnicowe.
7. Ramki RDS: grupa to 4 bloki po 26 bitów (16 bitów informacji i 10 bitów CRC). Synchronizacja po słowach kontrolnych, potem odczyt PI, PTY, PS i RadioTextu.

**Co dodano ponad notebook startowy:**

- korekcja błędów (26,16) dla serii do 5 bitów,
- PLL pilota zamiast `hilbert` (działa w czasie rzeczywistym),
- pętla Costasa: dekodowanie RDS bez pilota, dla stacji mono,
- nowe typy grup: 4A (czas), 10A (nazwa PTY), 14A (inne sieci),
- przetwarzanie strumieniowe (klasa `StreamingFmRds`),
- konstelacja I/Q i odtwarzacz dźwięku z radia.

**Wynik na prawdziwej stacji** (Radio Wrocław, 91,6 MHz): PI `3051`, PS `Wroclaw` / `RadioLUZ`,
RadioText `Radio LUZ 91,6 FM Wrocław, Tel. 71 320 44 55`.
Z 114 możliwych grup w 10 s zdekodowało się około 50–80, zależnie od nagrania.

---

## 2. Czym jest MPX?

**MPX (multiplex)** to sygnał pasma podstawowego w nadajniku FM. Łączy w jedno widmo wszystko, co stacja nadaje:
dźwięk mono, pilot, stereo i RDS. Nadajnik moduluje nim częstotliwość nośnej.
Odbiornik po demodulacji FM dostaje z powrotem MPX i musi go rozłożyć na części.

W kodzie MPX powstaje tak:

```python
mpx = np.angle(x[1:] * np.conj(x[:-1])) * FS_MPX / (2*np.pi*DEVIATION)
```

To wynik dyskryminatora fazowego, po odjęciu średniej (błąd strojenia).

Układ MPX w częstotliwości:

| Zakres | Zawartość |
|---|---|
| 0–15 kHz | mono (L+P) |
| 19 kHz | pilot |
| 23–53 kHz | stereo (L−P), DSB-SC na 38 kHz |
| 55–59 kHz | RDS na 57 kHz |

Stereo i RDS nie przeszkadzają w odbiorze mono, bo zajmują inne fragmenty tego samego pasma.

---

## 3. Czym jest mono?

**Mono (L+P)** to suma lewego i prawego kanału, w paśmie 0–15 kHz. Zajmuje dolną część MPX.
Stare odbiorniki mono słyszą tylko to, dlatego stereo zbudowano tak, żeby mono zostało nietknięte.

---

## 4. Czym jest pilot?

**Pilot 19 kHz** to czysty ton o małej amplitudzie (ok. 9 % dewiacji). Ma dwie funkcje:

- **Sygnalizuje, że stacja nadaje stereo.** Odbiornik zapala wtedy kontrolkę „stereo”.
- **Daje odniesienie fazy.** Odbiornik odtwarza z niego, zsynchronizowane z nadajnikiem:
  - 38 kHz (2× pilot) do demodulacji stereo,
  - 57 kHz (3× pilot) do demodulacji RDS.

Pilot leży poza pasmem audio, więc nie słychać go w dźwięku.
W kodzie łapiemy go filtrem pasmowym 18,5–19,5 kHz i z niego liczymy fazę φ.
Stacja mono nie nadaje pilota (do jej dekodowania służy pętla Costasa).

---

## 5. Czym są L i P?

**L i P** to lewy i prawy kanał dźwięku stereo (po angielsku L i R). W kodzie oznaczone jako `L` i `R`.

Stacja nie wysyła L i P osobno. Wysyła dwa sygnały, z których odbiornik je odtwarza:

- **L+P** (suma, czyli mono): słyszą ją odbiorniki mono,
- **L−P** (różnica): niesie informację o stereo, leży wokół 38 kHz w MPX.

Odbiornik stereo składa je z powrotem:

- L = (L+P) + (L−P), po podzieleniu przez 2 wychodzi L,
- P = (L+P) − (L−P), po podzieleniu przez 2 wychodzi P.

Dzięki temu jedna stacja obsługuje zarówno odbiorniki mono, jak i stereo.
W sygnale syntetycznym lewy kanał to ton 440 Hz, a prawy ton 660 Hz.

---

## 6. Czym jest DSB-SC?

**DSB-SC (Double Sideband Suppressed Carrier)** to modulacja amplitudy z dwiema wstęgami bocznymi i wytłumioną nośną.

Zwykła AM wysyła nośną i dwie wstęgi z kopią sygnału. DSB-SC wysyła same wstęgi, bez nośnej. Powstaje przez zwykłe mnożenie:

```
s(t) = m(t) · cos(2π f_c t)
```

gdzie m(t) to sygnał do przesłania (u nas L−P), a f_c to nośna (u nas 38 kHz).

**W widmie:** sygnał o paśmie 0–15 kHz trafia po obu stronach nośnej: wstęga dolna (23–38 kHz) i górna (38–53 kHz).
Na samej częstotliwości 38 kHz nie ma prążka, bo nośnej nie wysyłamy.

**Dlaczego tak w stereo:** nośna zjadałaby moc i miejsce w paśmie, a nie niesie informacji.
Odbiornik i tak odtwarza ją sam z pilota 19 kHz (podwójna częstotliwość).

**Odbiór:** mnożymy sygnał przez tę samą nośną 38 kHz (koherentnie, w fazie z nadajnikiem),
co przesuwa L−P z powrotem na 0–15 kHz. Potem filtr dolnoprzepustowy odcina składową wokół 76 kHz.
Dlatego faza nośnej musi się zgadzać. Prawdziwy nadajnik i filtry przesuwają ją o nieznany kąt β,
więc w kodzie estymujemy go: `β = ½·arg Σ z²`.

DSB-SC pojawia się dwa razy: L−P na 38 kHz oraz RDS na 57 kHz (tam jako BPSK, czyli dane cyfrowe).

---

## 7. Jak z MPX wyciągamy mono, pilota, stereo i RDS?

MPX to „zupa” z kilku składników leżących w różnych miejscach widma. Każdy wyławiamy innym „sitem”.

**Dwa narzędzia:**

- **Filtr** przepuszcza tylko wybrany zakres częstotliwości i wycina resztę.
- **Mnożenie przez sinusoidę** przesuwa widmo. Jeśli sygnał leży na 38 kHz i pomnożę go przez ton 38 kHz,
  ląduje na 0 Hz (i drugi odcinek na 76 kHz, który odfiltruję).

**Cztery sposoby:**

1. **Mono: filtr dolnoprzepustowy 15 kHz.** Mono (L+P) leży na dole widma, 0–15 kHz. Odcinamy wszystko powyżej
   (pilot, stereo, RDS). Zostaje czysty dźwięk.
2. **Pilot: filtr pasmowy 18,5–19,5 kHz.** Pilot to jeden ton 19 kHz. Wąski filtr przepuszcza tylko ten ton.
   Potrzebujemy go, bo z jego fazy odtwarzamy kolejne nośne.
3. **Stereo: nośna 38 kHz odtworzona z pilota, potem filtr 15 kHz.** L−P jest „schowane” wokół 38 kHz.
   Odtwarzamy ton 38 kHz (2× pilot), mnożymy przez niego MPX (to przesuwa L−P na 0–15 kHz) i filtrujemy 15 kHz.
   Potem L = (L+P) + (L−P), P = (L+P) − (L−P).
4. **RDS: mnożenie przez e^(−j3φ), potem filtr 2,4 kHz.** Dane RDS leżą wokół 57 kHz (3× pilot).
   Tu φ to faza pilota, więc `e^(−j3φ)` to zespolony ton 57 kHz zsynchronizowany z pilotem.
   Mnożenie przesuwa RDS z 57 kHz na 0 Hz, a filtr 2,4 kHz zostawia tylko wąskie pasmo RDS
   (jest wolne, 1187,5 bit/s) i wycina resztę.

**Dlaczego pilot jest taki ważny:** nośne 38 kHz i 57 kHz muszą mieć fazę zgodną z nadajnikiem.
Nadajnik zaszywa tę informację w pilocie, więc odbiornik bierze fazę φ pilota i mnoży przez 2 lub przez 3.

---

## 8. Czym jest pre-emfaza?

**Pre-emfaza** to podbicie wysokich tonów w nadajniku, zanim sygnał zostanie wysłany.
To pierwsza połowa pary: pre-emfaza w nadajniku, de-emfaza w odbiorniku.

**Po co:** szum w FM rośnie z częstotliwością, więc wysokie tony toną w nim najmocniej.
Nadajnik podbija je przed wysłaniem, żeby były silniejsze od szumu. Po odbiorze de-emfaza obniża je z powrotem, razem z szumem.

**Jak:** prosty filtr górnoprzepustowy o stałej czasowej τ = 50 µs (Europa) albo 75 µs (Ameryki).
Od około 3,2 kHz w górę wzmacnia coraz mocniej, do kilkunastu dB na górze pasma audio.

**Zależność od de-emfazy:**

- pre-emfaza: `H(s) = 1 + sτ` (podbija wysokie),
- de-emfaza: `H(s) = 1 / (1 + sτ)` (obcina wysokie).

Są swoimi odwrotnościami. Razem dają płaską odpowiedź, więc dźwięk wraca do oryginału.
Szum, który dochodzi między nimi, dostaje tylko tłumienie z de-emfazy.

**W kodzie:** pre-emfazy nie ma, bo robi ją nadajnik. Implementujemy tylko de-emfazę.

---

## 9. Czym jest de-emfaza?

**De-emfaza** to filtr w odbiorniku, który odwraca pre-emfazę z nadajnika.
Wysokie tony wracają do pierwotnej głośności, a szum jest tłumiony.

**Problem:** szum w radiu FM to głównie wysokie częstotliwości (syczenie). Wysokie tony muzyki
(talerze, „s”) są ciche i giną w tym syczeniu.

**Rozwiązanie w dwóch krokach:**

1. Nadajnik (pre-emfaza) podkręca wysokie tony, jak suwak „treble” na maksimum. Teraz są głośne i szum ich nie zagłuszy.
2. Odbiornik (de-emfaza) ściszy wysokie tony o tyle samo, o ile nadajnik je podkręcił.

**Co to daje:** muzyka wraca do normalnego brzmienia, bo podkręcenie i ściszenie się znoszą.
Szum jest dodawany w eterze, między tymi krokami, więc ściszenie obejmuje i jego. Syczenie znika.
Bez de-emfazy dźwięk byłby zbyt jasny, ostry, z syczeniem.

**Technicznie:** jednobiegunowy filtr dolnoprzepustowy `H(s) = 1 / (1 + sτ)`, τ = 50 µs w Europie (75 µs w Ameryce).
Częstotliwość graniczna `f = 1 / (2πτ) ≈ 3,18 kHz`. Powyżej niej filtr tłumi 6 dB na oktawę, łagodnie, bez ostrego odcięcia.

**W kodzie:**

```python
b_de, a_de = signal.bilinear([1], [TAU, 1], fs=FS_MPX)   # zaprojektuj filtr cyfrowy
mono = signal.lfilter(b_de, a_de, mono)                  # zastosuj do dźwięku
```

`bilinear` (transformacja biliniowa) zamienia filtr analogowy na cyfrowy dla danej częstotliwości próbkowania,
a `lfilter` go stosuje. W mono robimy to raz, w stereo osobno dla L i P.
De-emfaza dotyczy tylko dźwięku. Do toru RDS jej nie stosuje się, bo RDS to dane cyfrowe i nie przechodzi przez pre-emfazę.

---

## 10. Czym jest „D (DEM) faza”? (dyskryminator fazowy)

W kodzie nie ma takiego pojęcia. Pytanie dotyczyło najprawdopodobniej jednego z dwóch: de-emfazy
(opisanej w punkcie 9) albo **dyskryminatora fazowego**, czyli demodulacji FM.

**Dyskryminator fazowy** to sposób odczytu informacji z sygnału FM. Informacja jest zapisana w częstotliwości,
a ta jest pochodną fazy. Dla próbek zespolonych liczymy różnicę faz między kolejnymi próbkami:

```
Δφ[n] = arg( x[n] · conj(x[n−1]) )
```

W kodzie:

```python
np.angle(x[1:] * np.conj(x[:-1]))
```

Wynik skaluje się przez `fs / (2π · 75 kHz)`, żeby pełna dewiacja dała ±1. Wynikiem jest sygnał MPX (punkt 2).
Nie trzeba `unwrap`, a amplituda nie ma znaczenia. Stały błąd nośnej staje się po prostu składową stałą, którą odejmujemy.

---

## 11. Czym jest RDS i jaka jest jego nośna?

**RDS (Radio Data System)** to cyfrowy system przesyłania danych razem z audycją FM.
Dzięki niemu radio w samochodzie pokazuje nazwę stacji, a nie tylko częstotliwość.

**Co przesyła:**

- **PI:** identyfikator programu (u nas `3051`). Pierwsza cyfra szesnastkowa to kraj, Polska ma `3`.
- **PS:** nazwa stacji, 8 znaków (`Wroclaw`).
- **RadioText:** dowolny tekst do 64 znaków (np. tytuł utworu, numer telefonu).
- **PTY:** typ programu (muzyka, wiadomości, sport).
- Czas i data (4A), częstotliwości alternatywne (AF), informacje drogowe (TP/TA), inne sieci (EON, 14A).

**Nośna RDS: 57 kHz**, czyli 3× pilot. Cechy sygnału:

- modulacja **BPSK** na wytłumionej nośnej (bez prążka nośnej),
- szybkość **1187,5 bit/s** (57 000 / 48). To bardzo mało, dlatego RadioText trzeba odbierać kilka sekund,
- każdy bit to symbol **bifazowy**: plus w jednej połowie bitu, minus w drugiej. Dzięki temu przy samej częstotliwości 57 kHz
  nie ma energii i RDS nie zakłóca pilota,
- **kodowanie różnicowe:** bit zapisany jako zmiana względem poprzedniego, żeby odbiornik nie musiał znać bezwzględnej polaryzacji.

**Struktura danych:**

- **Grupa** = 4 bloki po 26 bitów = 104 bity.
- **Blok** = 16 bitów informacji + 10 bitów CRC zXORowanych ze słowem przesunięcia (A, B, C lub C′, D).
- **Blok A:** PI. **Blok B:** typ grupy i PTY. **Bloki C i D:** dane (np. 2 znaki PS albo 4 znaki RadioTextu).
- Wielomian generujący CRC: `g(x) = x¹⁰ + x⁸ + x⁷ + x⁵ + x⁴ + x³ + 1`.

| Grupa | Treść |
|---|---|
| 0A | PS: nazwa stacji, 2 znaki na grupę |
| 2A | RadioText: 4 znaki na grupę |
| 4A | czas i data (zmodyfikowana data juliańska MJD) |
| 10A | nazwa typu programu (PTYN) |
| 14A | EON: informacje o innych sieciach |

**Co z nim robi kod:**

1. Przesuwa 57 kHz na 0 Hz (mnożenie przez `e^(−j3φ)`), potem filtr 2,4 kHz i decymacja do 19 kHz (16 próbek na bit).
2. Filtr dopasowany do bifazy, odtwarzanie taktu (Gardner), decyzja bitowa, dekodowanie różnicowe.
3. Szuka bloków A, B, C, D co 26 bitów po słowach kontrolnych.
4. Poprawia błędy, jeśli to możliwe, i składa PS, RadioText i inne dane z grup.

---

## 12. Co dzieje się w kodzie, w całości

Notebook `fm_rds_starter_pl.ipynb` robi odbiornik FM i dekoder RDS od zera: z surowych próbek IQ do dźwięku,
nazwy stacji i RadioTextu.

**Parametry.** `FS = 1,14 MS/s` dobrane tak, że każda zmiana próbkowania jest całkowita
(1,14 MHz ÷ 5 = 228 kHz, a 228 kHz ÷ 12 = 19 kHz, czyli 16 próbek na bit RDS, `SPS`).
`STATION_HZ = 91,6 MHz`, odbiornik stroimy 250 kHz niżej (`TUNE_OFFSET`). `SOURCE`: `synthetic`, `file` albo `live`.

**Pozyskanie IQ.**

- Syntetyk (`synth_fm_rds`): stereo (440 i 660 Hz), pilot 19 kHz i RDS z przykładowymi grupami,
  modulowane FM z szumem, błędem nośnej i błędem zegara 30 ppm.
- Live: próbki z dongla RTL-SDR (czytane w kawałkach po 1 s, bo jeden odczyt przepełnia USB).
- File: nagranie `rtl_sdr` (8-bitowe I/Q).

**Tor odbiorczy FM.**

1. Widmo (Welch i spektrogram), żeby zobaczyć stację na +250 kHz.
2. Przesunięcie na 0 Hz (mnożenie przez `e^(−j2πf₀n/fs)`), FIR 100 kHz i decymacja ÷5 do 228 kHz.
3. Demodulacja dyskryminatorem fazowym. Wynikiem jest MPX, z którego odejmuję średnią (błąd strojenia).

**Dźwięk.**

- Mono: LPF 15 kHz, de-emfaza 50 µs, resampling 4/19 do 48 kHz.
- Pilot: filtr pasmowy, `hilbert` daje fazę φ, z niej błąd zegara w ppm.
- Stereo: L−P = 2·LPF(MPX·cos2φ), potem L i P z sumy i różnicy.

**RDS.**

1. Mnożenie przez `e^(−j3φ)`, LPF 2,4 kHz, decymacja do 19 kHz.
2. Stała korekcja fazy `θ = ½·arg Σz²`, bo BPSK ma niejednoznaczność 180°.
3. Filtr dopasowany do symbolu bifazowego `[+1×8, −1×8]`.
4. Pętla Gardnera odtwarza takt symboli.
5. Decyzja progowa i dekodowanie różnicowe: bit = symbol ⊕ poprzedni symbol.

**Dekodowanie grup.** Blok ma 26 bitów. Dla poprawnego bloku `blok mod g(x)` daje dokładnie słowo przesunięcia,
więc szukam sekwencji A→B→C→D co 26 bitów. To daje synchronizację i wykrywanie błędów naraz.
Dekoder czyta PI, PTY, nazwę PS (grupa 0A) i RadioText (2A).

**Rozszerzenia (sekcje 9–15 notebooka).**

| Sekcja | Co robi |
|---|---|
| 9 | Konstelacja I/Q RDS przed i po korekcji fazy. |
| 10 | Korekcja błędów: tablica syndromów dla serii do 5 bitów (367 wzorców na słowo przesunięcia). `GroupSync` łapie synchronizację ściśle, potem poprawia błędy. Filtr PI odrzuca fałszywe poprawki. |
| 11 | PLL pilota zamiast `hilbert`: pętla 2. rzędu, przyczynowa. Na żywo daje 73 grupy wobec 28 z `hilbert`. |
| 12 | Pętla Costasa: dekodowanie RDS bez pilota (dla stacji mono), z błędem `e = Re·Im`. |
| 13 | Grupy 4A (czas, data MJD), 10A (PTYN) i 14A (EON). Generator syntetyczny je nadaje, dekoder odczytuje. |
| 14 | Strumieniowanie: `StreamingFmRds.process(iq)` trzyma stan filtrów, PLL, Costasa, Gardnera i synchronizacji, więc działa na dowolnych kawałkach IQ. |
| 15 | Odtwarzacz: stereo z PLL. Faza podnośnej 38 kHz jest estymowana (β), bo prawdziwy nadajnik ją przesuwa. |

---

## 13. Pytania, które może zadać prowadzący

**Dlaczego 1,14 MS/s?**
Bo 1,14 MHz = 5 × 228 kHz, a 228 kHz = 12 × 19 kHz. Wszystkie decymacje są wtedy całkowite
i wychodzi dokładnie 16 próbek na bit RDS.

**Dlaczego stroimy 250 kHz obok stacji?**
Tuner RTL-SDR ma prążek DC na środku pasma. Przesunięcie sprawia, że nie nakłada się na sygnał.

**Po co de-emfaza?**
Nadajnik podbija wysokie tony (pre-emfaza 50 µs), żeby zwalczyć szum FM, który rośnie z częstotliwością.
Odbiornik odwraca to filtrem dolnoprzepustowym.

**Po co pilot 19 kHz?**
Jest wspólnym odniesieniem fazy. Podnośna stereo (38 kHz) to jego 2. harmoniczna, a RDS (57 kHz) 3. harmoniczna.
Dlatego mnożymy przez `e^(−j3φ)`.

**Czemu RDS jest bifazowy?**
Symbol ma plus w jednej połowie bitu i minus w drugiej, więc przy 57 kHz nie ma energii nośnej.
RDS nie zakłóca pilota.

**Czemu dekodowanie różnicowe?**
BPSK ma niejednoznaczność znaku (180°). Bit to różnica dwóch kolejnych symboli, więc znak się skraca.

**Co robi pętla Gardnera?**
Zegar odbiornika nie jest idealnie zgodny z nadajnikiem. Pętla odtwarza moment próbkowania,
żeby decyzja zapadała w środku oka.

**Jak działa synchronizacja bloków?**
CRC wielomianem `g(x) = x¹⁰+x⁸+x⁷+x⁵+x⁴+x³+1` zXORowane ze słowem przesunięcia (A, B, C, C′, D).
Dla poprawnego bloku reszta z dzielenia równa się słowu przesunięcia. Szukamy więc A, B, C, D co 26 bitów.

**PLL czy `hilbert`?**
`hilbert` z `sosfiltfilt` jest nieprzyczynowy: działa tylko na gotowym nagraniu.
PLL jest przyczynowy, więc nadaje się do radia na żywo. Na prawdziwej stacji PLL dał 73 grupy, a `hilbert` 28.

**Po co Costas?**
Stacje mono nie nadają pilota. Costas śledzi fazę RDS sam, bez pilota.

**Jak działa korekcja błędów?**
Syndrom odebranego bloku jednoznacznie wskazuje błąd. Tablica syndromów mapuje je na wzorce serii do 5 bitów.
Dodatkowo filtr PI odrzuca grupy, których PI nie zgadza się z PI stacji.

**Jakie są ograniczenia?**
Przy bardzo słabym sygnale (SNR około 10 dB) korekcja zaczyna dawać fałszywe poprawki (15 błędnych grup w teście).
Na prawdziwej stacji dekoduje się tylko część grup (około 50–80 ze 114), bo sygnał jest umiarkowanie silny.
PS się zmienia, więc ostatni odczyt wygrywa.
