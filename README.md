# DipStick po polsku dla NanoVNA-H4

Nieoficjalna polska wersja firmware'u [DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)
dla **NanoVNA-H4 (ekran 4")**, zbudowana z wydania **DT-2.01**.

*Unofficial Polish translation of DipStick DT-2.01 for the NanoVNA-H4. Only the on-screen text is
changed. The official project, in English, is
[HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick).*

![Ekrany polskiej wersji](doc/pl/ekrany.png)

## Co jest zmienione

- Przetłumaczone są menu, komunikaty, podpowiedzi i strony pomocy.
- Układ ekranów, pomiary i kalibracja są takie same jak w oryginale.
- Teksty są bez polskich znaków („Dlugosc", „Obciazenie"), bo w pamięci nie ma miejsca na dodatkowe litery.
- OPEN, SHORT, LOAD, THRU, SWR i RETURN LOSS zostały po angielsku, tak jak na złączkach i w poradnikach.
- Po angielsku są też okno instalatora i rzadkie komunikaty awaryjne przy starcie.

Wersję poznasz po napisie `DT-2.01-PL` w `Ustawienia > O programie`.

## Dla jakiego urządzenia

Tylko dla **NanoVNA-H4**. Nie wgrywaj tego pliku do NanoVNA-H (2,8"), H4 PLUS ani serii F i V2.

## Instalacja w Windows

1. Pobierz paczkę `DipStick-H4-DT-2.01-PL-Windows.zip` z [Releases](../../releases) i ją rozpakuj.
2. Wyłącz NanoVNA. Wciśnij i przytrzymaj pokrętło, włącz urządzenie i podłącz je przez USB. Ekran pozostaje ciemny.
3. Uruchom `install.bat`. Instalator najpierw robi kopię zapasową, potem wgrywa firmware i sprawdza zapis.
4. Zachowaj plik `h4-backup-....bin`. Z niego `restore.bat` przywraca poprzednią wersję.

Jeśli instalator nie widzi urządzenia, a w Menedżerze urządzeń jest „STM32 BOOTLOADER", zainstaluj dla
niego sterownik WinUSB programem [Zadig](https://zadig.akeo.ie/). Jeśli zamiast tego jest „Device
Descriptor Request Failed", to nie wina sterownika: spróbuj innego portu lub kabla i podłącz ponownie.

## Instalacja w Linuksie i na Macu

```
dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin
dfu-util -d 0483:df11 -a 0 -D NanoVNA-H4_DipStick-DT-2.01-PL.dfu
```

Pierwsza komenda robi kopię zapasową, druga wgrywa firmware. Potem wyłącz i włącz urządzenie.

## Budowanie ze źródeł

```
sudo apt install gcc-arm-none-eabi make python3
make TARGET=F303
```

Wynik to `build/H4.dfu`. Plik z wydania odtworzysz co do bajta w Ubuntu 24.04, ustawiając
`SOURCE_DATE_EPOCH=1798577538`.

## Testy i zgłoszenia

Wersja działa na jednym NanoVNA-H4. Nie ma żadnej gwarancji, instalujesz ją na własną odpowiedzialność.

Błędy w tłumaczeniu zgłaszaj w tym repozytorium. Do autorów DipSticka pisz tylko wtedy, gdy ten sam
problem występuje w oryginalnej, angielskiej wersji.

## Autorzy i licencja

DipStick: Dude Tested and Friends ([HamRadioDude](https://github.com/HamRadioDude)), na bazie
[NanoVNA-D](https://github.com/DiSlord/NanoVNA-D) (DiSlord) i
[NanoVNA](https://github.com/ttrftech/NanoVNA) (edy555). Autorów oryginału możesz wesprzeć przez
[Buy Me a Coffee](https://buymeacoffee.com/hamradiodude).

Licencja [GPL v3](LICENSE), tak jak w oryginale. Zmiany z grudnia 2026: polskie napisy w `main.c`,
`vna_modules/dt_ui.c`, `vna_modules/dt_screens.c` i `vna_modules/dt_analyzer.c`.
