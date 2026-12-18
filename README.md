# Radio Programowalne (SDR)

Kod źródłowy i sprawozdania z laboratoriów kursu **Radio Programowalne**
(*Software Defined Radio*, 5. semestr, Politechnika Wrocławska).

## Struktura repozytorium

| Katalog | Temat | Zawartość |
|---|---|---|
| `lab_1/` | Wprowadzenie do JupyterLab i PYNQ na RFSoC, tor QPSK | `lab1.ipynb` (ćwiczenie na płytce), `lab1_symulacja.ipynb` + `qpsk_sim.py` (wersja bez sprzętu), `screeny/`, sprawozdanie PDF |
| `lab_2/` | Procesory sygnałowe | sprawozdanie PDF + zrzut ekranu |
| `lab_3/` | Generator programowalny NCO | `NCO.ipynb`, raport `NCO_raport_<id>.json`, `sprawozdanie.pdf` |
| `lab_4/` | Odbiornik FM i dekoder RDS (RTL-SDR) | `fm_rds_starter_pl.ipynb` (pełny tor + rozszerzenia), `fm_radio.ipynb` (proste mono na żywo) |

## Lab 1 – JupyterLab, PYNQ i tor QPSK

Ćwiczenie w 8 blokach na platformie **RFSoC + PYNQ** z overlayem
`rfsoc_qpsk` (Strathclyde SDR):

- NumPy i FFT: widmo, okna, przeciek widmowy, szum,
- architektura PS/PL, bloki IP, rejestry MMIO (`set_gain()`),
- przechwytywanie próbek przez DMA (AXI-Stream) i pomiar czasu transferu,
- mini-projekt: konstelacje z kolejnych etapów odbiornika
  (`dec → csync → rrc → tsync`), **EVM**, widmo nadajnika i szerokość pasma −20 dB.

**Symulacja bez płytki.** `lab_1/qpsk_sim.py` zawiera klasę `QpskSim` o tym samym
interfejsie co sterowniki overlayu (`get_many_symbols`, `get_shaped_time`,
`get_decimated`, `get_coarse_synced`, `get_rrced`, `get_data`, `set_gain`). Modeluje:
symbole QPSK → filtr RRC (SPS = 8, β = 0,35) → kanał (szum, offset częstotliwości
i fazy, opóźnienie ułamkowe) → grubą synchronizację częstotliwości (metoda `s⁴`)
→ filtr dopasowany → synchronizację symbolową. Funkcja `ewm()` liczy EVM [%].
Notebook `lab1_symulacja.ipynb` używa go zamiast `rfsoc_qpsk`.

## Lab 2 – Procesory sygnałowe

Sprawozdanie w `lab_2/` (PDF).

## Lab 3 – Generator NCO

Notebook `lab_3/NCO.ipynb` – teoria, implementacja i weryfikacja
*Numerically Controlled Oscillator*:

- akumulator fazy, słowo FTW, rozdzielczość częstotliwości, aliasing,
- LUT sinusa, błąd obcięcia fazy i kwantyzacja amplitudy, spury, SFDR/SNR
  (porównanie z 6,02·A dB i 6,02·B + 1,76 dB),
- wyjście zespolone I/Q, ciągłość fazy przy zmianie FTW, FSK,
- klasy `NCO` (pełna LUT) i `NCOQuarter` (LUT skompresowana do ćwiartki okresu)
  wraz z testem negatywnym i opcjonalnym ditheringiem,
- automatyczny zestaw testów oraz 6 zadań spersonalizowanych, których wyniki
  zapisuje do `NCO_raport_<id>.json`.

## Lab 4 – Odbiornik FM i dekoder RDS

Cel: zbudować od zera, wyłącznie na **NumPy + SciPy**, odbiornik radia FM z dekoderem **RDS**.
Wejściem są surowe próbki IQ z kluczyka **RTL-SDR** (albo z nagrania, albo z sygnału syntetycznego),
wyjściem dźwięk (mono i stereo) oraz dane stacji: **PI**, **PS** i **RadioText**.

### Teoria

**Sygnał MPX.** Nadajnik FM moduluje częstotliwość nośnej jednym sygnałem pasma podstawowego, zwanym *multipleksem* (MPX).
Po demodulacji FM odbiornik dostaje go z powrotem i rozkłada na składniki, które leżą w różnych miejscach widma:

| Zakres | Składnik |
|---|---|
| 0–15 kHz | mono (L+P) |
| 19 kHz | pilot (ton, sygnalizuje stereo i daje odniesienie fazy) |
| 23–53 kHz | stereo (L−P), DSB-SC na nośnej 38 kHz |
| 55–59 kHz | RDS, BPSK na nośnej 57 kHz |

**Demodulacja FM.** Informacja jest zapisana w częstotliwości chwilowej, czyli pochodnej fazy. Dla próbek zespolonych
dyskryminator fazowy liczy różnicę faz sąsiednich próbek: `Δφ[n] = arg(x[n] · x*[n−1])`.
Amplituda nie ma znaczenia, a stały błąd nośnej staje się składową stałą, którą odejmujemy. Skalowanie przez
`fs / (2π · 75 kHz)` normalizuje pełną dewiację ±75 kHz do ±1.

**Dobór częstotliwości próbkowania.** 1,14 MS/s = 5 × 228 kHz, a 228 kHz = 12 × 19 kHz = 4 × 57 kHz = 192 × 1187,5 Hz.
Wszystkie zmiany próbkowania są więc całkowite, a na jeden bit RDS przypada dokładnie 16 próbek (przy 19 kHz).
Odbiornik stroimy 250 kHz obok stacji, żeby prążek DC tunera nie wypadł na sygnale.

**Pre-emfaza i de-emfaza.** Szum w FM rośnie z częstotliwością, więc nadajnik podbija wysokie tony (pre-emfaza, τ = 50 µs w Europie),
a odbiornik tłumi je z powrotem jednobiegunowym filtrem dolnoprzepustowym `H(s) = 1/(1 + sτ)` (częstotliwość graniczna ≈ 3,18 kHz).
Dźwięk wraca do oryginału, a szum wysokich częstotliwości zostaje stłumiony. De-emfaza dotyczy tylko audio, nie RDS.

**Pilot i stereo.** Pilot 19 kHz jest odniesieniem fazy: nośna stereo to `2φ`, a nośna RDS to `3φ`. Różnica L−P jest przesunięta
na 38 kHz modulacją **DSB-SC** (dwie wstęgi boczne, wytłumiona nośna, `s(t) = m(t)·cos(2π·38 kHz·t)`).
Odbiornik odtwarza nośną z pilota, mnoży przez nią MPX, odfiltrowuje 15 kHz i składa kanały: `L = (L+P) + (L−P)`, `P = (L+P) − (L−P)`.
Mono (L+P) zostaje nietknięte, dzięki czemu stare odbiorniki mono nadal działają.
Prawdziwy nadajnik i filtry przesuwają fazę podnośnej o nieznany kąt β, więc estymujemy go jak w RDS: `β = ½·arg Σ z²`.

**RDS.** Dane cyfrowe nadawane w paśmie 55–59 kHz z szybkością **1187,5 bit/s** (57 000 / 48):

- modulacja **BPSK** na wytłumionej nośnej 57 kHz,
- kodowanie bitu **bifazowe** (+ w jednej połowie bitu, − w drugiej), więc przy samych 57 kHz nie ma energii i RDS nie zakłóca pilota,
- kodowanie **różnicowe** (bit = zmiana względem poprzedniego), które usuwa niejednoznaczność polaryzacji 180°,
- **grupa** = 4 bloki po 26 bitów (104 bity); **blok** = 16 bitów informacji + 10 bitów CRC zXORowanych ze **słowem przesunięcia** (A, B, C lub C′, D),
- wielomian generujący CRC: `g(x) = x¹⁰ + x⁸ + x⁷ + x⁵ + x⁴ + x³ + 1`.

Dla poprawnego bloku `blok(x) mod g(x)` jest równe dokładnie słowu przesunięcia, więc ciągłe szukanie sekwencji A→B→C/C′→D co 26 bitów
daje naraz synchronizację bloków i grup oraz wykrywanie błędów. Zawartość grup:

| Grupa | Treść |
|---|---|
| blok A każdej grupy | **PI**: identyfikator programu (pierwsza cyfra szesnastkowa = kraj, Polska to `3`) |
| blok B | typ grupy, wersja A/B, TP, **PTY** (typ programu) |
| 0A | **PS**: nazwa stacji, 2 znaki na grupę (8 znaków łącznie) |
| 2A | **RadioText**: do 64 znaków, 4 znaki na grupę |
| 4A | czas i data (zmodyfikowana data juliańska MJD, godzina, minuty, przesunięcie lokalne) |
| 10A | nazwa typu programu (PTYN) |
| 14A | EON: informacje o innych sieciach |

### Tor odbiorczy w notebooku

1. **IQ** z RTL-SDR (`live`), z nagrania `rtl_sdr` (`file`) lub z sygnału syntetycznego (`synthetic`, znana nazwa PS i RadioText).
2. Widmo (metoda Welcha, spektrogram), przesunięcie stacji na 0 Hz, FIR 100 kHz i decymacja ÷5 do 228 kHz.
3. Demodulacja FM dyskryminatorem fazowym, wynikiem jest MPX.
4. **Audio:** LPF 15 kHz, de-emfaza, przepróbkowanie 4/19 do 48 kHz. Stereo z pilota (`sosfiltfilt` + `hilbert`).
5. **RDS:** mnożenie przez `e^(−j3φ)`, LPF 2,4 kHz i decymacja ÷12 do 19 kHz, korekcja stałej fazy `θ = ½·arg Σz²`,
   filtr dopasowany do symbolu bifazowego, odtwarzanie taktu **pętlą Gardnera**, dekodowanie różnicowe.
6. Synchronizacja bloków po słowach kontrolnych i parsowanie grup do PI, PTY, PS i RadioTextu.

### Rozszerzenia

- **Korekcja błędów (26,16):** tablica syndromów `syndrom → wzorzec błędu` dla serii do 5 bitów (367 wzorców na słowo przesunięcia).
  Klasa `GroupSync` łapie synchronizację ściśle, a poprawia błędy dopiero po jej uzyskaniu (inaczej fałszywych synchronizacji byłoby dużo).
  **Filtr PI** przyjmuje grupę po poprawce tylko wtedy, gdy jej PI zgadza się z najczęstszym PI z grup bezbłędnych.
- **PLL pilota** (pętla 2. rzędu, przyczynowa) zamiast filtrowania nieprzyczynowego z `hilbert`. Nadaje się do pracy w czasie rzeczywistym
  i na prawdziwej stacji daje wyraźnie więcej grup (73 wobec 28).
- **Pętla Costasa** dla BPSK (`e = Re(r)·Im(r)`): dekodowanie RDS bez pilota, więc także dla stacji mono.
- **Dodatkowe grupy:** 4A (czas i data), 10A (PTYN), 14A (EON).
- **Konstelacja I/Q** RDS przed i po korekcji fazy oraz po pętli Costasa.
- **Przetwarzanie strumieniowe:** klasa `StreamingFmRds.process(iq)` trzyma stan filtrów (`zi`), PLL, pętli Costasa i Gardnera
  oraz synchronizacji grup, więc wynik nie zależy od podziału IQ na kawałki.
- **Odtwarzacz dźwięku** z odbieranej stacji (stereo albo mono, zależnie od obecności pilota).

### Wyniki

Odbiór **Radio Wrocław, 91,6 MHz** (RTL-SDR z tunerem FC0013, wzmocnienie 30, nagranie 10 s): PI `3051`,
PS `Wroclaw` / `RadioLUZ` (nazwa zmienia się w czasie), RadioText `Radio LUZ 91,6 FM Wrocław, Tel. 71 320 44 55`.
Zdekodowało się około 50–80 grup ze 114 możliwych w 10 s, zależnie od nagrania.
Dla sygnału syntetycznego dekoder odzyskuje 113 z 114 grup. Korekcja błędów podnosi liczbę poprawnych grup
(przy SNR 12 dB: 72 → 108). Przy SNR rzędu 10 dB zaczyna jednak dawać pojedyncze fałszywe poprawki.

## Uruchomienie

Wymagane: Python 3, JupyterLab, `numpy`, `matplotlib`. Lab 4 dodatkowo wymaga `scipy`,
a do pracy na żywo `pyrtlsdr` (z biblioteką `librtlsdr`) i `sounddevice`.

```bash
python -m venv env && source env/bin/activate
pip install jupyterlab numpy matplotlib scipy
pip install "pyrtlsdr[lib]" sounddevice   # tylko do odbioru na żywo (lab_4)
jupyter lab
```

- `lab_1/lab1_symulacja.ipynb` i `lab_3/NCO.ipynb` działają lokalnie.
- `lab_1/lab1.ipynb` wymaga płytki RFSoC z PYNQ i pakietu `rfsoc_qpsk`
  (nie jest częścią repo – ignorowany w `.gitignore`).
- `lab_4/fm_rds_starter_pl.ipynb`: parametr `SOURCE` wybiera źródło (`synthetic` działa bez sprzętu,
  `live` wymaga kluczyka RTL-SDR i ustawienia `STATION_HZ`, `file` czyta nagranie z `rtl_sdr`).

