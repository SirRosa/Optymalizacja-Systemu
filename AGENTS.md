# AGENTS — Optymalizacja systemu

## Zasady nadrzędne
- Cel: realna redukcja zbędnego zużycia RAM, CPU, I/O i przestrzeni dyskowej, bez pogorszenia funkcjonowania komputera i aktywnych projektów.
- Pracuj w zwykłym ChatGPT z ReMCP i GitHub. Nie wymagaj Codex, Work ani API. Nie uruchamiaj samoczynnie innych czatów; dyrygent dostarcza użytkownikowi gotowe polecenia delegacji.
- Przed pracą przeczytaj AGENTS.md, CONDUCTORS.md, HANDOFF.md, OptimizationPlan.md, ostatnie raporty oraz polecenie wykonawcy. Zweryfikuj aktualny stan, nie powtarzaj zaakceptowanych testów.
- Maksymalnie 15 minut na checkpoint, lecz nie dziel pracy na sztucznie małe zadania. Raportuj widoczny postęp w trakcie, zapisuj wynik i rzeczywisty commit przed zakończeniem. Jeśli kończy się czas, zatrzymaj bezpiecznie operacje i opisz stan.
- Każde twierdzenie o wykonanej zmianie musi mieć odczyt zwrotny. Rozróżniaj VERIFIED_SCOPED, PARTIAL, BLOCKED, NOT_RUN. Nie utożsamiaj obserwacji z przyczynowością.
- ReMCP: sprawdź stan połączenia, urządzenie i aktualne możliwości. Nie publikuj identyfikatorów, lokalnych ścieżek użytkownika, surowych list plików, danych prywatnych, sekretów ani pełnych logów w publicznym repo. Szczegółowe manifesty i kopie zapasowe przechowuj lokalnie.

## Ochrona i zasoby
- Nie usuwaj cache shaderów, DDC, aktywnych pośrednich plików kompilacji, kodu, projektów, repozytoriów, danych profili, synchronizacji ani unikatowych dowodów testowych. Nie czyść hurtowo Temp, Windows Installer, Package Cache.
- Zachowaj Defender, zaporę, Windows Update, ReMCP, sieć, sterowniki, audio i obsługę sprzętu. Nie usuwaj zależności deweloperskich w ciemno.
- Nie przejmuj pulpitu, nie restartuj, nie uruchamiaj UE ani pełnego builda bez koordynacji i odpowiedniego slotu. Nie zatrzymuj cudzych procesów. Przed ciężkim I/O sprawdź aktywne kompilacje i testy; podczas pracy sprawdzaj ponownie przed każdym kolejnym elementem. Przerwij na bezpiecznej granicy przy wykryciu aktywności.
- Zmiany odwracalne preferowane. Eksportuj poprzednie konfiguracje, stosuj właściwe deinstalatory, sprawdzaj zależności. Nie wymuszaj usunięcia sterowników ani nie usuwaj danych aplikacji bez upoważnienia.
- Audyt dysku D jest odroczony; początkowo tylko odczyt. Duplikat SHA-256 nie oznacza zbędności ścieżki. Usunięcie projektów, assetów, archiwów i kopii zapasowych wymaga akceptacji dokładnego manifestu przez użytkownika.

## Metodyka
- Pomiar: 6 próbek co 2 s dla porównywalności z baseline; oddziel working set prywatny, commit, dostępny RAM, CPU, pagefile, przestrzeń fizyczną i logiczną. Dla realnej wydajności stosuj kontrolowane warunki.
- Nie używaj Win32_Product; może uruchomić naprawy MSI. Nie publikuj prywatnej inwentaryzacji.
- Zapisuj raporty w Reports/ i podawaj zweryfikowany SHA commita. Każdy wykonawca pracuje na przydzielonej gałęzi/pliku; dyrygent integruje zmiany.
- Operacje przeniesienia do kosza na tym samym woluminie nie zwalniają miejsca. Kompresja: raportuj zmniejszenie alokacji, hash przed/po dla plików wymagających integralności, oraz rzeczywistą zmianę wolnego miejsca oddzielnie.

## Operator-specific protected applications (DEC-012)
- Preserve standalone Codex (OpenAI.Codex): required for operator access to Astra. No uninstall, package/data cleanup, closing its needed sessions or startup changes absent separate explicit instruction. Prior ChatGPT Desktop exit does not authorize Codex changes. Opera GX and Ubisoft Connect retained under DEC-011; preserve their profiles/data and For Honor access. Steam protected. See latest Coordination decisions for exact scope.
