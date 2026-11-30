# Optymalizacja systemu

## Cel
Zmniejszyć stałe zużycie RAM, CPU, I/O i liczbę zbędnych procesów bez zakłócania pracy deweloperskiej.

## Metodyka
1. Pomiar stanu bieżącego: CPU, dostępna pamięć fizyczna, commit/limit, pagefile, wolne miejsce.
2. Sześć próbek liczników CIM co 2 sekundy, grupowanie instancji procesów; prywatny working set (MiB), CPU podzielone przez liczbę procesorów logicznych, I/O.
3. Identyfikacja właściciela procesów przez hierarchię PID/PPID.
4. Inwentaryzacja rejestru aplikacji, AppX, Win32_StartupCommand, StartupApproved, usług i zaplanowanych zadań.
5. Oddzielić aktywne obciążenie od nieaktywnych wpisów i pakietów SDK. Nie używać Win32_Product (może inicjować naprawy MSI).
6. Kolejne zmiany pojedynczo, z możliwością cofnięcia; porównywać przy tym samym obciążeniu, następnie po restarcie i podczas reprezentatywnego build/testu. Nie wyłączać zabezpieczeń, narzędzi zdalnych ani aktywnych procesów pracy.

## Pierwszy audyt — 2026-11-30
Status: BASELINE_MEASURED / NO_CHANGES.
- Odczyty rzeczywiste, nie test bezczynności; 6 próbek w około 20 s.
- Wykryto dominujące obciążenie pamięci przez procesy WebView2 należące do aplikacji synchronizacji plików. Najpierw kontrolowany restart i ponowny pomiar, nie odinstalowanie wspólnego runtime.
- Duża część wpisów instalacyjnych to zależności narzędzi deweloperskich.
- Wytypowano opcjonalne launchery, usługi pomocnicze i osierocone wpisy autostartu. Nie wykonano dezinstalacji.
- Trzy woluminy zapełnione w ponad 84%.
- Brak porównania po optymalizacji, brak potwierdzenia długookresowego wycieku pamięci.

Repozytorium jest publiczne. Nie zamieszczamy surowej inwentaryzacji komputera, ścieżek użytkownika, PID, identyfikatorów urządzeń, danych synchronizacji ani logów zawierających dane osobiste.
