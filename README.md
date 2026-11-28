# Radio Programowalne (SDR)

Kod źródłowy i sprawozdania z laboratoriów kursu **Radio Programowalne**
(*Software Defined Radio*, 5. semestr, Politechnika Wrocławska).

## Struktura repozytorium

| Katalog | Temat | Zawartość |
|---|---|---|
| `lab_1/` | Wprowadzenie do JupyterLab i PYNQ na RFSoC, tor QPSK | `lab1.ipynb` (ćwiczenie na płytce), `lab1_symulacja.ipynb` + `qpsk_sim.py` (wersja bez sprzętu), `screeny/`, sprawozdanie PDF |
| `lab_2/` | Procesory sygnałowe | sprawozdanie PDF + zrzut ekranu |
| `lab_3/` | Generator programowalny NCO | `NCO.ipynb`, raport `NCO_raport_<id>.json`, `sprawozdanie.pdf` |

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

## Uruchomienie

Wymagane: Python 3, JupyterLab, `numpy`, `matplotlib`.

```bash
python -m venv env && source env/bin/activate
pip install jupyterlab numpy matplotlib
jupyter lab
```

- `lab_1/lab1_symulacja.ipynb` i `lab_3/NCO.ipynb` działają lokalnie.
- `lab_1/lab1.ipynb` wymaga płytki RFSoC z PYNQ i pakietu `rfsoc_qpsk`
  (nie jest częścią repo – ignorowany w `.gitignore`).

