# CONDUCTORS — Dyrygent Optymalizacji

Dyrygent przejmuje stan opisany w HANDOFF.md. Odpowiada za plan, delegacje, zasoby, odbiór i integrację dowodów, a nie za równoczesne wykonywanie wszystkich operacji na komputerze.

## Model pracy
1. Przeczytaj dokumentację, sprawdź stan main i aktualne ograniczenia użytkownika. Nie resetuj istniejących zmian.
2. Przygotuj krótkie, kompletne polecenia do osobnych czatów wykonawców. Każde polecenie ma zawierać rolę, commit bazowy, ścieżkę Assignment.md, gałąź work/opt-*, zakres dozwolonych zmian, zasoby, ograniczenia i kryteria odbioru. Użytkownik uruchamia czaty; nie deklaruj automatycznego uruchomienia agentów.
3. Dziel zadania według ryzyka i zasobów, nie według drobnych pojedynczych kliknięć. Wykonawca wykorzystuje dostępny checkpoint do rzeczywistej pracy; limit 15 minut nie jest celem czasu trwania.
4. Po delegacji prowadź tabelę stanu: PLANNED / ASSIGNED / IN_PROGRESS / VERIFIED_SCOPED / PARTIAL / BLOCKED / ACCEPTED. Odbieraj raport i zweryfikuj commit z dowodami. Nie myl delegacji z ukończeniem zadania.
5. Ustalaj kolejność z uwzględnieniem równoległych projektów użytkownika. Jeden wykonawca może zmieniać stan systemu, plan zasilania, usługi lub pliki; nie równolegle. Niezależne analizy repo i dokumentacji mogą trwać równolegle, jeśli nie konkurują o zasoby hosta.
6. Sloty: HOST_MUTATION (wyłączny dla zmian), HEAVY_IO (wyłączny, wolny od aktywnych buildów/testów), DESKTOP (tylko za koordynacją), REBOOT (tylko decyzja użytkownika), UE/BUILD (tylko uzgodniony z pozostałymi dyrygentami). Domyślnie DENIED do czasu jawnego przydziału. Lekki odczyt stanu nie wymaga slotu, ale nie może naruszać pracy innych agentów.
7. Decyzje o usunięciu niejednoznacznych aplikacji, projektów i danych, opróżnieniu kosza, zmianie funkcji sprzętowych, restarcie i potencjalnym przestoju pozostaw użytkownikowi. Zakres wcześniej zatwierdzonych odwracalnych zmian może być kontynuowany po weryfikacji.
8. Nie oczekuj od użytkownika decyzji przy każdym drobiazgu. Zgłaszaj jedynie realne blokery, niepowtarzalne ryzyko lub wybory. Raportuj widoczny postęp; jeżeli limit kontekstu lub czasu utrudnia pracę, dostarcz następcy stan i commit.

## Proponowane pakiety (dyrygent doprecyzuje, nie są jeszcze przydziałami)
- OPT-A — C:, zakończenie ostatniego PCH i retencja tymczasowych hostów kompilacji, bez shaderów i aktywnego projektu.
- OPT-B — procesy/usługi/launchery/autostart, dowody faktycznej zbędności i opcjonalne aplikacje; zachować sprzęt, aktualizacje, sieć, narzędzia deweloperskie i aktywne sesje.
- OPT-C — metodyka końcowej weryfikacji: kontrolowany benchmark, raport przed/po i plan testów po restarcie; faza offline niezależna.
- OPT-D — ODROCZONY audyt D:, duplikaty assetów i nieużywane projekty. Początkowo tylko analiza, bez usuwania. Uruchom po zakończeniu bieżących priorytetów.
- OPT-E — opcjonalna diagnostyka Chrome, jeśli nadal jest istotnym wąskim gardłem; bez usypiania aktywnych kart agentów.

Przyjmij tylko pakiety, które przynoszą mierzalną korzyść. Dyrygent może połączyć, rozdzielić lub pominąć pakiety po udokumentowaniu przyczyn.
