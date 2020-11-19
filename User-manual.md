# Instrukcja użytkownika PUT COVID-19 Office System

## Spis treści
* [Dashboard](#dashboard)
* [Przypomnienia](#przypomnienia)
* [Działania](#działania)
* [Sprawy](#sprawy)
* [Pokoje izolacji](#pokoje-izolacji)
* [Raporty](#raporty)
* [Dodawanie nowych elementów do list rozwijanych](#dodawanie-nowych-elementow-do-list-rozwijanych)


## Dashboard
Dashboard składa się z pięciu ramek, wyświetlających skrótowe informacje ze wszystkich części systemu.
Dashboard jako jedyne miejsce w platformie automatycznie aktualizuje — co minutę — wyświetlane informacje.
Bezpośrednio z niego można przejść do wyświetlanych informacji szczegółowych. Pozostałe części systemu zostaną omówione
w kolejności wyświetlania w ramkach dashboardu.

## Przypomnienia
Przypomnienia to krótkie informacje/akcje do wykonania dla innych użytkowników systemu.
Bieżące przypomnienia są wyświetlane w górnej części dashboardu.
Data i czas przypomnienia to **deadline** do którego należy wykonać daną akcję.
Potwierdzić wykonanie przypomnienia można z poziomu dashboardu lub dedykowanej zakładki przypomnień.
Aby usunąć przypomnienie bez wykonywania
(np. kiedy zostało błędnie utworzone lub jest nieaktualne ze względu na zmianę sytuacji)
należy udać się do zakładki *Przypomnienia*.

### Przypomnienia automatyczne
W systemie okresowo powstają przypomnienia autmoatyczne – tworzone przez system, a nie użytkowników. Są to:
* **Przypomnienia o przejęciu zmiany**

    Przypomnienia o przejęciu zmiany powstają automatycznie na 20 minut przed każdą zmianą,
    z deadlinem ustawionym na 10 minut po godzinie zmiany.
    Każdorazowo powstają dwa takie powiadomienia, po jednym dla każdej z osób na zmianie.
    Należy je wykonać w celu oznaczenia swojej obecności na zmianie.

* **Przypomnienia o zakończeniu izolacji**

    Codziennie o 6:00 rano system analizuje, czy poprzedni dzień był ostatnim dniem dla jakichś izolacji wprowadzonych w system.
    Jeśli tak, dla każdej z takich izolacji tworzy przypomnienie o zaktualizowaniu stanu zdrowia osoby, której dotyczy,
     zgodnie z najlepszą wiedzą operatora.
     Dla osób odbywających izolację w DS4 przypomina także o zaktualizowaniu stanu osobowego w zakładce [Pokoje izolacji](#pokoje-izolacji).

### Dodawanie przypomnienia
Aby dodać przypomniene należy udać się do zakładki *Przypomnienia* i kliknąć przycisk „Nowe przypomnienie”,
znajdujący się po prawej stronie.
Pojawi się wtedy modal, w którym należy uzupełnić pola:
- **Data i czas*** – chwila wygaśnięcia przypomnienia – dla wygody, automatycznie jako data ustawiony jest moment
utworzenia nowego przypomnienia, **należy ją zmienić**;
najlepiej ustawić jego ważność do wtedy, do kiedy maksymalnie powinno się wykonać przypominaną czynność.
Nie ustawiamy przypomnień tak, żeby od razu były po terminie.
Ma być tak, że jak przypomnienie jest czerwone, to znaczy, że coś jest *bardzo zepsute*,
i ktoś właśnie biega, żeby jak najszybciej je odkliknąć.
- **Tytuł*** – w tytule należy wpisać czynności do wykonania. Tylko tytuł jest uwzględniany w logach,
więc dobrze, aby dość dokładnie określał o co chodziło, i co zostało zrobione. Nie bójcie się długich tytułów;
- Notatki – w notatkach należy wpisać ewentualne szczegóły lub dodatkowe informacje, wyjaśnienia potrzebne do wykonania czynności.

Po uzupełnieniu powyższych pól należy kliknąć „Dodaj”.
Powiadomienie pojawi się na liście powiadomień, a także na górze zakładki „Dashboard”.
Jeśli się nie pojawiło, <ins>to wiedz, że coś się dzieje.</ins>

## Działania
Zakładka „Działania” służy do przeglądania wszystkich pojedynczych działań wykonanych
w ramach Przypomnień, Spraw oraz działań własnych, a także dodawania *działań niezwiązanych*.
Aktualizuje się ona po dodaniu nowego działania z jej poziomu.

Jeśli wystąpi zdarzenie jednorazowe, do którego niewymagane jest założenie sprawy,
na przykład telefon z DS4 w celu udzielenia aktualnej informacji o stanie liczbowym osób przebywających na izolacji,
należy utworzyć zdarzenie przy pomocy przycisku „Nowe działanie niezwiązane” znajdującego się po prawej stronie.

Pojawi się wtedy modal, w którym należy uzupełnić pola:
- **Data i czas*** – automatycznie ustawiony jest moment utworzenia nowego działania, można
je zmienić, jeśli zdarzenie miało miejsce w czasie znacznie odbiegającym od ustawień automatycznych,
w innym wypadku można zostawić wartość domyślną;
- **Wykonane przez*** – po naciśnięciu na to pole pojawi się lista rozwijalna z aktualnymi pracownikami biura,
należy wybrać osobę, która obsługiwała dane zdarzenie;
- **Na podstawie*** – po naciśnięciu na to pole pojawi się lista rozwijalna z trzema opcjami do wyboru –
„Telefon”, „E-mail” oraz  „Działanie własne”.
Należy wybrać to, które odpowiada formie kontaktu z osobą zainteresowaną;
- Kontaktujący się – po naciśnięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiednią osobę.
Jeśli nie ma jej na liście, wybieramy „Nowa” i postępujemy zgodnie z instrukcją zawartą w pkt. 7.
Jeśli działanie nie było oparte na kontakcie z zewnątrz (*działanie własne*), pole może pozostać puste;
- Informacje z kontaktu – w tym polu wkleić należy treść zgłoszenia – maila lub streszczenie kontaktu telefonicznego;
- Opis działania* – w tym polu wpisać należy działania podjęte w związku z treścią zgłoszenia.
Jest to główne pole wyświetlane w raportach, więc powinno zawierać sensowny opis sytuacji;
- Notatki – w tym polu można wpisać dodatkowe notatki, informacje wewnętrzne biura.

Po uzupełnieniu powyższych pól należy kliknąć „Dodaj”.
Działanie pojawi się na liście działań, a także na liście w zakładce „Dashboard”.
Jeśli się nie pojawiło, <ins>to wiedz, że coś się dzieje.</ins>

## Sprawy
Wokół *spraw* powinna obracać się większość działań w platformie.
Sprawa jest jedynym miejscem w którym można dodać izolację, agreguje osoby których dotyczą działania,
ma porządkować chronologię działań związanych z danymi osobami i sytuacjami.

Zakładka „Sprawy” służy do wyszukiwania i wprowadzania wszystkich dłuższych kontaktów,
które obejmują więcej niż jedną osobę lub izolację/wynik testu/dłuższą korespondencję.
Wyposażona jest ona w wyszukiwarkę i możliwość ustawienia widoczności spraw według ich statusu.
Domyślnie widoczne są wszystkie sprawy w kolejności od ostatnio otwartej.

Jeśli wystąpi zdarzenie, które wymaga założenia nowej sprawy,
należy utworzyć ją przy pomocy przycisku „Otwórz nową” znajdującego się po prawej stronie.
Pojawi się wtedy modal, w którym należy uzupełnić pole:
-  **Tytuł*** – wpisujemy zwięzły tytuł, dobrze charakteryzujący sprawę – np. „Izolacja domowa pani Iksińskiej”,
„Praca zdalna pana Nowaka”, „Izolacja Pawła Kapusty i współlokatora”.
Następnie klikamy „Dodaj”. Sprawa zostanie utworzona, a użytkownik zostanie przenisiony do *widoku aktualizacji sprawy*.

### Widok aktualizacji sprawy
To widok umożliwiający przeprowadzenie większości najważniejszych działań w platformie.
Do tego widoku przenosi utworzenie nowej sprawy, jak i edycja już istniejącej.


## Pokoje izolacji

## Raporty

## Dodawanie nowyc elementów do list rozwijanych