# FM-DEMOD — odbiornik radia FM w LabVIEW z RTL-SDR

Programowy odbiornik szerokopasmowego radia FM (WFM) zbudowany w LabVIEW. Próbki IQ są pobierane w czasie rzeczywistym z odbiornika RTL-SDR, demodulowane metodą fazową, filtrowane, decymowane do 48 kHz i odtwarzane na karcie dźwiękowej komputera.

## Funkcje

- obsługa odbiornika RTL-SDR (wykrywanie urządzenia, częstotliwość środkowa, częstotliwość próbkowania, AGC, wzmocnienie tunera),
- zmiana częstotliwości stacji „na żywo” z panelu, bez zatrzymywania programu,
- demodulacja FM przez różniczkowanie rozwiniętej fazy sygnału IQ,
- de-emfaza ze stałą czasową 50 µs (norma europejska),
- filtr dolnoprzepustowy FIR (311 współczynników) wczytywany z pliku tekstowego,
- decymacja 2,4 MS/s → 48 kHz i odtwarzanie dźwięku w trybie ciągłym,
- podgląd przebiegów czasowych i widma mocy (FFT / PSD) na wykresach.

## Architektura

Program działa według wzorca **producent–konsument** z kolejką pomiędzy pętlami:

- **Producer Loop** — konfiguruje RTL-SDR i w pętli odczytuje bloki surowych próbek (`read sync.vi`), które trafiają do kolejki. Struktura zdarzeń obsługuje zmianę pola *Frequency MHz* i przestraja tuner (`set center freq.vi`).
- **Consumer Loop** — pobiera bloki z kolejki, demoduluje je w `Demod.vi` i wysyła dźwięk do karty dźwiękowej.

Dzięki rozdzieleniu pętli odczyt z odbiornika nie czeka na przetwarzanie i odtwarzanie dźwięku, co ogranicza przerwy w audio.

## Tor przetwarzania sygnału

```
RTL-SDR (U8, I/Q przeplatane, 2,4 MS/s)
  → korekcja offsetu U8 (−127,5)
  → rozdzielenie I/Q → liczby zespolone
  → faza → rozwinięcie fazy (Unwrap Phase)
  → pochodna fazy = sygnał zdemodulowany
  → de-emfaza (τ = 50 µs)
  → filtr dolnoprzepustowy FIR, 311 współczynników
  → decymacja ×50 (2,4 MS/s → 48 kHz)
  → Sound Output Write (48 kHz)
```

Filtr FIR jest symetryczny (liniowa faza), ma wzmocnienie jednostkowe dla DC, a jego pasmo przepustowe sięga ok. 0,01 · fs, czyli ok. 24 kHz przy 2,4 MS/s — połowy wyjściowej częstotliwości 48 kHz. Pełni więc rolę filtru antyaliasingowego przed decymacją. Tłumienie w paśmie zaporowym wynosi ok. 75 dB.

## Struktura repozytorium

| Plik | Opis |
|---|---|
| `FM receiver.lvproj` | projekt LabVIEW — od niego należy zacząć |
| `main.vi` | główny VI: panel użytkownika, konfiguracja RTL-SDR, pętle producenta i konsumenta |
| `Demod.vi` | demodulacja FM, filtracja, decymacja, wykresy i wyjście audio |
| `de–emphasis.vi` | filtr de-emfazy (parametry: stała czasowa, częstotliwość próbkowania) |
| `read_FIR_coefficients.vi` | wczytuje współczynniki filtru FIR z pliku tekstowego |
| `params/FIR_coefficients.txt` | 311 współczynników filtru FIR, jeden na wiersz |
| `labview_fm_demod_albert.png` | schemat blokowy referencyjnej wersji demodulatora (wyjście 22 050 Hz, decymacja ×13), do porównania |
| `FM receiver.aliases`, `FM receiver.lvlps` | pliki pomocnicze projektu LabVIEW |

## Wymagania

**Sprzęt**

- odbiornik RTL-SDR (np. RTL2832U + R820T/R820T2),
- antena na pasmo UKF FM (87,5–108 MHz),
- karta dźwiękowa / głośniki.

**Oprogramowanie**

- LabVIEW 2025 Q1 lub nowszy (projekt zapisano w wersji 25.0) w edycji **Full** lub **Professional** — `Unwrap Phase.vi`, `FIR Filter.vi`, `Decimate (continuous).vi` i `FFT Power Spectrum and PSD.vi` pochodzą z bibliotek analizy niedostępnych w edycji Base,
- biblioteka `rtlsdr.lvlib` zainstalowana w `vi.lib\rtlsdr` (VI: `open`, `set sample rate`, `set center freq`, `read sync` itd.) wraz z biblioteką `librtlsdr` (`rtlsdr.dll`),
- sterownik WinUSB dla odbiornika (np. zainstalowany przez Zadig) — w miejsce domyślnego sterownika DVB-T.

## Uruchomienie

1. Podłącz odbiornik RTL-SDR i sprawdź, czy system widzi go ze sterownikiem WinUSB.
2. Otwórz `FM receiver.lvproj` w LabVIEW.
3. Ustaw ścieżkę do pliku współczynników w `read_FIR_coefficients.vi` (patrz niżej).
4. Otwórz `main.vi`, wpisz częstotliwość stacji w polu **Frequency MHz** i ustaw **Gain dB** albo włącz AGC.
5. Uruchom VI (Run). Częstotliwość można zmieniać w trakcie działania.
6. Zakończ przyciskiem **STOP** — program zamyka urządzenie i zadanie audio.

Jeśli odbiornik nie zostanie wykryty, program zgłosi błąd *No RTL device detected.*

## Konfiguracja

**Ścieżka do współczynników FIR.** `read_FIR_coefficients.vi` ma zapisaną na stałe ścieżkę `C:\Users\user\Desktop\Main Project\params\FIR_coefficients.txt`. Na innym komputerze trzeba ją zmienić na lokalizację `params/FIR_coefficients.txt` w sklonowanym repozytorium albo wskazać plik w oknie dialogowym, które LabVIEW wyświetli, gdy pliku nie znajdzie.

**Własny filtr.** Plik współczynników to zwykły tekst: jedna liczba w wierszu, kropka jako separator dziesiętny. Można go wygenerować np. w MATLAB-ie lub SciPy. Przy zmianie częstotliwości próbkowania albo współczynnika decymacji pasmo filtru powinno sięgać co najwyżej połowy nowej częstotliwości wyjściowej.

**De-emfaza.** Domyślna stała czasowa to 50 µs (Europa). Dla odbioru w Ameryce Północnej zmień ją na 75 µs.

## Parametry domyślne

| Parametr | Wartość |
|---|---|
| Częstotliwość próbkowania RTL-SDR | 2,4 MS/s |
| Częstotliwość wyjściowa audio | 48 kHz |
| Współczynnik decymacji | 50 |
| Stała czasowa de-emfazy | 50 µs |
| Liczba współczynników FIR | 311 |
