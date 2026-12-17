# Szron — plan raportu końcowego z Internet Technologies

**Szymon Michałowski pisze część A. Borys Cieśliński pisze część B.** Podział dotyczy autorstwa raportu. Nie wynika z niego, kto programował dany moduł.

**Dla osoby lub asystenta zaczynającego pracę** — po pobraniu aktualnego `main` przeczytaj też `AGENTS.md`, `PROJECT_CONTEXT.md` i `TODO.md`. Jeśli pracujesz z Borysem, przygotuj tylko B, z Szymonem tylko A. Gdy nie znasz autora, ustal go przed pisaniem. Zachowaj wspólną numerację poniżej. Każdy może zacząć niezależnie, bez dostępu do rozmowy drugiej osoby.

## Podział 50/50

Planujemy po **10 stron treści, 1 diagramie, 4 zrzutach ekranu i 2 tabelach** na osobę. Ilustracje i tabele wliczamy w strony. Każdy dokumentuje źródła swojej części i sprawdza część drugiej osoby. Liczby są naszym planem roboczym. Język roboczy raportu to angielski, jak we wcześniejszych raportach. Format do ustalenia przed składem.

| Sekcja w gotowym raporcie | Autor | Strony | Co ma się znaleźć |
|---|---|---:|---|
| 1. Introduction | A | 1 | Kiedy klient kupuje sprzęt, kiedy go wypożycza i jakie zadania ma obsługa sklepu. |
| 2. Scope and requirements | A | 1,5 | Cel, użytkownicy, pierwotne założenia, planowane funkcje, etapy od analizy do testów, wymagania sprzętowe i programowe. |
| 3. Planned and actual work | A | 1 | Dwie tabele harmonogramu, różnice i ich przyczyny. |
| 4.1–4.2. Design constraints and technology choices | A | 1,5 | Cel techniczny, rozdzielenie sprzedaży od wypożyczeń, możliwe rozwiązania i kryteria wyboru. Uzasadnić Django, szablony i PostgreSQL. |
| 4.3. Architecture and data model | B | 1 | Przepływ żądania od przeglądarki do bazy, podział na aplikacje Django i diagram relacji. Odnieść wybór do kryteriów z 4.2. |
| 4.4.1–4.4.3. Customer experience | A | 5 | Katalog i poradnik, konta i dostęp, koszyk i przejście do zakupu. |
| 4.4.4–4.4.6. Orders, rentals and verification | B | 7 | Zakup i obsługa zamówienia (2,5), rezerwacja i obsługa sprzętu (3), weryfikacja (1,5). |
| 4.5. Development challenges | B | 1 | Konkretne problemy, objawy, przyczyny, poprawki i sposób sprawdzenia. |
| 5. Results and limitations | B | 1 | Odnieść wynik do celów z rozdziału 2. Wskazać braki, przyczyny i priorytety rozwoju. |

Razem około 20 stron treści. Rozdział 4 zajmuje 15,5 strony, w tym **12 stron sekcji 4.4**. Po składzie sprawdzić faktyczną objętość. Poza tym bilansem Szymon składa stronę tytułową, spis treści, wspólną bibliografię i plik końcowy. Borys przygotowuje dodatek instalacyjny oraz sprawdza kompletność paczki i możliwość uruchomienia projektu na czystym środowisku.

## A — Szymon

- **Harmonogram.** Do 3.1 zdobyć plan zatwierdzony na pierwszym spotkaniu. Do 3.2 wykorzystać `git log --reverse --date=short --format="%ad %s"` i raporty cząstkowe. Punkty kontrolne z 2026 r. to 15–16.10 (start i katalog), 21–22.10 (strona główna i filtry), 31.10 (konta, koszyk i promocje), 05.11 (PL/EN i wypożyczalnia), 19.11 (zakupy i poradnik), 25.11 (testy prezentacji). Daty commitów dokumentują zapis zmian. Powody odstępstw potwierdzić z zespołem.
- **4.4.1.** Pokazać drogę od kategorii przez filtry i poziom umiejętności do szczegółów produktu. Wyjaśnić relacje z materiałami i poziomami, ceny promocyjne i prezentację PL/EN. Sprawdzić `catalog/models.py`, `catalog/taxonomy.py`, `catalog/skill_levels.py`, `templates/`, `static/` i `locale/`.
- **4.4.2.** Opisać rejestrację, logowanie, uprawnienia pracownika, profil i prywatne ulubione na podstawie `accounts/models.py` i `accounts/views.py`. Wyjaśnić, jak serwer ogranicza dostęp do danych konta.
- **4.4.3.** Opisać dodawanie pozycji, zmianę ilości i cenę wyświetlaną w koszyku. Zakończyć na przejściu do formularza zamówienia. Koszyk nie rezerwuje stanu. Do B przekazać też po jednym udokumentowanym problemie i scenariuszu testowym z tej części.
- **Materiały.** Diagram przypadków użycia klienta i pracownika, zrzuty katalogu z filtrami, poradnika, profilu i koszyka oraz obie tabele z rozdziału 3.

## B — Borys

- **4.3.** Oprzeć schemat na `config/urls.py` i modelach czterech aplikacji. Pokazać powiązania użytkownika i produktu z koszykiem, pozycjami zamówienia i rezerwacjami. Zaznaczyć różnicę między `Product.sale_stock` a numerowanym `RentalItem`.
- **4.4.4.** Zacząć od formularza zamówienia. W `orders/models.py` i `orders/services.py` prześledzić dostawę, podpisane podsumowanie, kontrolę cen, blokady, ochronę przed podwójnym zapisem, zmianę magazynu, realizację i anulowanie. Pokazać, co stanie się przy dwóch próbach kupna ostatniej sztuki.
- **4.4.5.** W `rentals/models.py`, `rentals/services.py` i `rentals/admin.py` sprawdzić dostępność na daty, naliczanie ceny za oba dni graniczne, kolizje, anulowanie, wydanie i zwrot na stan lub do serwisu. Wyjaśnić, dlaczego niezwrócony egzemplarz blokuje kolejną rezerwację.
- **4.4.6 i 4.5.** Wykorzystać testy modułów, `catalog/test_acceptance.py` i wpis z 25.11 w `PROJECT_CONTEXT.md`. Zapisać środowisko, datę, scenariusz, oczekiwanie i wynik. Historycznie przeszło 190 testów PostgreSQL, w tym dwa scenariusze HTTP. Nie potwierdzono wtedy wizualnie układu na telefonie. Oddzielić późniejsze próby od historycznych. W 4.5 można opisać udokumentowany problem połączenia przez localhost i sprawdzenie rozwiązania na 127.0.0.1.
- **Materiały.** Diagram relacji, zrzuty potwierdzenia zakupu, wyboru terminu, widoku pracownika i historii po zwrocie. Tabele stanów wypożyczenia i wyników testów.
- **Dodatek A.** Na podstawie `README.md`, `requirements.txt` i `.env.example` opisać konfigurację PostgreSQL, zależności, migracje, `seed_demo`, `seed_rental_demo`, tworzenie administratora, start i próbę zakupu oraz wypożyczenia. Odnotować faktyczny wynik próby instalacji. Wykluczyć sekrety, lokalne konta i prywatne dane.

## Wymagania z ODT i LaTeX

- Zachować stronę tytułową i spis treści. Uzupełnić tytuł, autorów, rok studiów, semestr, grupę IT, prowadzącego z tytułem, Gliwice i datę. W LaTeX służą do tego makra w `main.tex`. Usunąć tekst instruktażowy i przykładowe źródła.
- Krótkie wprowadzenie, cel i zakres około 1–2 stron, plan zatwierdzony i wykonanie z uzasadnieniem zmian. Rozdział techniczny około 12–20 stron, sama implementacja minimum 10. Nazwy i układ podrozdziałów można dostosować. Wolno wykorzystać własne raporty cząstkowe.
- Objaśnić technologie, narzędzia, działanie i testy. Każdy rysunek podpisać pod nim, każdą tabelę nad nią. Do każdego elementu odwołać się w tekście i wyjaśnić, co pokazuje. Krótkie fragmenty kodu są opcjonalne.
- Zakończyć oceną realizacji planu i kierunkami rozwoju. Cytować źródła w tekście, np. [1], i zebrać w bibliografii. Dla stron podać tytuł, URL i datę dostępu. Uwzględnić zapożyczone grafiki, teksty i kod. Sprawdzić [źródła katalogu](CATALOG_SOURCES.md).
- Oddać elektronicznie raport, pełny kod, potrzebne dane i pliki pomocnicze oraz wymagania i instrukcję pozwalającą na instalację testową. Nietypowe zależności wyjaśnić i uzasadnić.

## Co warto przejąć z przykładu probat.io

Na 22 stronach autorzy zestawili dwa harmonogramy (s. 5), pokazali problem, alternatywy i architekturę (s. 6–7), a następnie przeprowadzili czytelnika przez działanie aplikacji i testy (s. 8–19). W tabeli testów wskazali również niepowodzenia i powiązali je z opisem problemów (s. 19–20). Na końcu opisali ograniczenia, źródła i instalację (s. 21–22). W Szronie warto tak prześledzić zakup i wypożyczenie tego samego modelu, pokazując różne skutki dla magazynu. Liczba stron przykładu i osobna sekcja o AI nie są wymaganiami tych szablonów.

## Przed połączeniem części

1. Potwierdzić dane tytułowe i pierwotny harmonogram. Sprawdzić, czy rozszerzenie wypożyczalni o sprzedaż zostało zaakceptowane. Nie przenosić terminów ani danych grupy z probat.io.
2. Odróżnić demonstracyjne zakupy od realnych płatności i wysyłki. Zwrot wypożyczonego sprzętu działa. Zakładka zwrotów zakupów ma charakter informacyjny. Zweryfikować realizację planowanego doboru według wzrostu i wagi oraz raportów finansowych przed opisaniem wyników.
3. Każdy przekazuje tekst ze wskazaniem sekcji, ilustracje bez danych prywatnych, podpisy, odwołania i wykaz źródeł. Oznaczyć materiały prefiksem A lub B. Po scaleniu sprawdzić numerację, zgodność wniosków z zakresem i komplet plików do oddania.
