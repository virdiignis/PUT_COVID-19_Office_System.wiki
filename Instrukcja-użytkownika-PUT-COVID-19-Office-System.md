# Instrukcja użytkownika PUT COVID-19 Office System

## Spis treści
* [Dashboard](#dashboard)
* [Przypomnienia](#przypomnienia)
* [Działania](#działania)
* [Sprawy](#sprawy)
* [Pokoje izolacji](#pokoje-izolacji)
* [Raporty](#raporty)
* [Dodawanie nowych elementów do list rozwijanych](#dodawanie-nowych-elementów-do-list-rozwijanych)
* [Za co jest odpowiedzialny operator systemu?](#za-co-jest-odpowiedzialny-operator-systemu)


## Dashboard
Dashboard składa się z pięciu ramek, wyświetlających skrótowe informacje ze wszystkich części systemu.
Dashboard jako jedyne miejsce w platformie automatycznie aktualizuje — co minutę — wyświetlane informacje.
Bezpośrednio z niego można przejść do wyświetlanych informacji szczegółowych. Pozostałe części systemu zostaną omówione
w kolejności wyświetlania w ramkach dashboardu.

## Przypomnienia
Przypomnienia to krótkie informacje/akcje do wykonania dla innych użytkowników systemu.
Bieżące przypomnienia są wyświetlane w górnej części dashboardu.
Data i czas przypomnienia to **deadline** do którego należy wykonać daną akcję.

### Kolory
W zależności od czasu pozostałego do deadline'u przypomnienia wyświetlane są w różnych kolorach:
* powyżej godziny do deadline'u: kolor biały,
* poniżej godziny do deadline'u: kolor błękitny,
* poniżej 10 minut do deadline'u: kolor żółty,
* po deadline: kolor czerwony,


Potwierdzić wykonanie przypomnienia można z poziomu dashboardu lub dedykowanej zakładki przypomnień.
Aby usunąć przypomnienie bez wykonywania
(np. kiedy zostało błędnie utworzone lub jest nieaktualne ze względu na zmianę sytuacji)
należy udać się do zakładki *Przypomnienia*.

### Przypomnienia automatyczne
W systemie okresowo powstają przypomnienia automatyczne – tworzone przez system, a nie użytkowników. Są to:
* **Przypomnienia o przejęciu zmiany**

    Przypomnienia o przejęciu zmiany powstają automatycznie na 20 minut przed każdą zmianą,
    z deadlinem ustawionym na 10 minut po godzinie zmiany.
    Każdorazowo powstają dwa takie powiadomienia, po jednym dla każdej z osób na zmianie.
    Należy je wykonać w celu oznaczenia swojej obecności na zmianie.

* **Przypomnienia o zakończeniu izolacji**

    Codziennie o 6:00 rano system analizuje, czy poprzedni dzień był ostatnim dniem dla jakichś izolacji wprowadzonych w platformę.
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
Jeśli się nie pojawiło, [<ins>to wiedz, że coś się dzieje</ins>.](https://github.com/virdiignis/PUT_COVID-19_Office_System/issues)

## Działania
Zakładka „Działania” służy do przeglądania wszystkich pojedynczych działań wykonanych
w ramach *przypomnień*, *spraw* oraz *działań* własnych, a także dodawania *działań niezwiązanych*.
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
- **Opis działania*** – w tym polu wpisać należy działania podjęte w związku z treścią zgłoszenia.
Jest to główne pole wyświetlane w raportach, więc powinno zawierać sensowny opis sytuacji;
- Notatki – w tym polu można wpisać dodatkowe notatki, informacje wewnętrzne biura.

Po uzupełnieniu powyższych pól należy kliknąć „Dodaj”.
Działanie pojawi się na liście działań, a także na liście w zakładce „Dashboard”.
Jeśli się nie pojawiło, [<ins>to wiedz, że coś się dzieje</ins>.](https://github.com/virdiignis/PUT_COVID-19_Office_System/issues)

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

Widok składa się z poniższych sekcji:

#### Dotyczy osób
- **Dotyczy osób*** - po naciśnięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiednią osobę,
obsługuje ona wyszukiwanie po imieniu albo nazwisku;
jeśli osoby nie ma na liście wybieramy „Nowa” i postępujemy zgodnie z instrukcją [dodania osoby](#dodawanie-nowych-elementów-do-list-rozwijanych).
Po dodaniu nowej osoby autmatycznie pojawi się ona w polu.

#### Izolacje w sprawie
Jak wspomniano, jedynym sposobem dodania izolacji do systemu jest dodanie jej w sprawie.
Aby dodać izolację do *sprawy*, należy najpierw kliknąć przycisk „Edytuj” w prawym górnym rogu strony.
To przenosi do widoku aktualizacji sprawy.
Następnie należy wybrać „Dodaj izolację”.

Pojawią się następujące pola do wypełnienia:
- **Osoba** – po naciśnięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiednią osobę;
- **Nałożona przez*** – po naciśnięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiedni podmiot wydający orzeczenie o izolacji; w przypadku braku informacji
w kontakcie:
  * jeśli to izolacja związana z pozytywnym wynikiem testu – Rozporządzenie RM,
  * jeśli to izolacja związana ze skierowaniem na test – Lekarz,
  * jeśli to samoizolacja z powodu objawów – Rozporządzenie Rektora,
  * jeśli to izolacja po kontakcie z osobą zarażoną, która nie jest domownikiem – SANEPID,
  * jeśli to kwarantanna przez dodatni wynik domownika – Rozporządzenie RM.

- **Data nałożenia*** - należy wprowadzić datę nałożenia kwarantanny (niekoniecznie jest to data pokrywająca się z jej początkiem);
- **Data początku*** - należy wprowadzić datę rozpoczęcia kwarantanny;
- **Data końca*** - należy wprowadzić datę zakończenia kwarantanny (ostatni dzień, w którym osoba jest zobowiązana do przebywania w izolacji);
jeżeli nie jest znana lub zależy od wyniku testu należy wprowadzić datę końca na 10 dni od daty rozpoczęcia
i ustawić przypomnienie aby zaktualizować *sprawę* kiedy przyjdzie odpowiedź;
po ustawieniu daty w dniu zakończenia izolacji pojawi się przypomnienie o sprawdzeniu i ewentualnym zamknięciu *sprawy*;
- **Miejsce przebywania*** - po kliknięciu na to pole pojawi się lista rozwijalna,
z której należy wybrać odpowiednie miejsce odbywania izolacji;
- **Powód*** - po kliknięciu na to pole pojawi się lista rozwijalna,
z której należy wybrać powód przebywania na izolacji;
przypadki nietypowe:
jeżeli u współmałżonka/dziecka danej osoby wykryto chorobę należy wybrać „Pozytywny wynik testu współlokatora”;
jeżeli dziecko danej osoby musi przebywać na izolacji i wymaga opieki,
ale nie ma informacji o pozytywnym wyniku testu dziecka – „Pozytywny wynik w szkole dziecka”.

#### Działania
Ta karta dotyczy działań wykonanych w sprawie.
Wszystkie działania zawiązane ze sprawą powinny być dodawane wyłącznie w tym miejscu.

Po utworzeniu *sprawy* automatycznie pojawi się pierwsze działanie.
Należy wtedy uzupełnić je o pole „Informacje z kontaktu”,
do którego należy wkleić treść maila ze zgłoszeniem lub wpisać istotne informacje wynikające z rozmowy telefonicznej.

W przypadku nowych działań w sprawie należy kliknąć przycisk „Dodaj działanie”,
pojawią się wtedy następujące pola do wypełnienia:
- **Data i czas*** - należy ustawić datę i czas wykonania działania;
- **Wykonane przez*** - po naciśnięciu na to pole pojawi się lista rozwijalna z aktualnymi pracownikami biura,
należy wybrać osobę, która obsługiwała dane zdarzenie;
- **Na podstawie*** – po naciśnięciu na to pole pojawi się lista rozwijalna z trzema opcjami do wyboru – „Telefon”,
„E-mail” oraz  „Działanie własne”.
Należy wybrać to, które odpowiada formie kontaktu z osobą zainteresowaną;
- Kontaktujący się – po naciśnięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiednią osobę.
jeśli nie ma jej na liście możemy ją dodać w sekcji „Dotyczy osób”, klikając „Nowa” i postępując wg. [instrukcji](#dodawanie-nowych-elementów-do-list-rozwijanych);
- Informacje z kontaktu – w tym polu wkleić należy treść zgłoszenia - maila lub powód kontaktu telefonicznego;
jeśli działanie nie jest oparte na kontakcie z zewnątrz, to pole można pozostawić puste;
- **Opis działania*** – w tym polu wpisać należy działania podjęte w związku z treścią zgłoszenia.
Jest to główne pole wyświetlane w raportach, więc powinno zawierać sensowny opis sytuacji;
- Notatki – w tym polu można wpisać dodatkowe notatki, informacje wewnętrzne biura.

#### Dokumenty
Jeżeli osoba, której została założona *sprawa* prześle dokument potwierdzający wynik testu/konieczność izolacji itp.,
należy załączyć to do dokumentacji.
Aby to zrobić należy kliknąć przycisk „Dodaj dokument”,
wybrać odpowiedni plik z komputera oraz uzupełnić pole **„Nazwa”** jako np.: „Poświadczenie izolacji”, „Wynik testu” itp.


#### Zapis zmian
Po uzupełnieniu powyższych pól należy kliknąć „Zapisz”, znajdujące się na górze strony,
po prawej stronie. Sprawa zaktualizuje się. Jeśli się nie zaktualizowała to <ins>wiedz, że coś się dzieje</ins>.

> Uwaga: Przycisk *„Zamknij sprawę”* nie służy do zapisywania zmian. Jeśli naciśniesz go po wprowadzeniu zmian w formularzu,
zostaną one utracone!

## Pokoje izolacji
W zakładce „Pokoje izolacji” znajduje się spis wszystkich pokoi przeznaczonych na izolację w DS4.
Na czerwono oznaczone są pokoje zajęte, na żółto pokoje niezamieszkałe, ale nieposprzątane, na zielono pokoje dostępne.
Zakładka ta zawiera informacje jedynie o sytuacji aktualnej, nie o historii.
Na operatorze ciąży odpowiedzialnosć za aktualizowanie danych w tej zakładce.
Aby zaktualizować stan pokoi należy kliknąć „Edytuj” w prawym górnym rogu strony.
Pojawią się następujące pola:
- Numer – należy odszukać z listy numer pokoju, który chcemy edytować (pole niezmienne);
- Mieszkaniec – po kliknięciu na to pole pojawi się lista rozwijalna,
z której należy wybrać osobę aktualnie przypisaną do danego pokoju. Lista obsługuje wyszukiwanie.
Jeżeli nie znajduje się ona na liście należy przed przypisaniem jej do pokoju założyć *sprawę* i dodać osobę, patrz [sprawy](#sprawy);
- Posprzątany – jeżeli pokój jest posprzątany, należy zaznaczyć checkbox,
jeżeli pokój jest zamieszkany lub jeszcze nie został zdezynfekowany/posprzątany, należy odznaczyć checkbox.

Po uzupełnieniu powyższych pól należy kliknąć „Zapisz”, znajdujące się na górze strony,
po prawej stronie. Pokoje izolacji zaktualizują się. Jeśli się nie zaktualizowały, [<ins>to wiedz, że coś się dzieje</ins>](https://github.com/virdiignis/PUT_COVID-19_Office_System/issues).

## Raporty
W zakładce „Raporty” istnieje możliwość natychmiastowego wygenerowania raportu z interesującego nas okresu.
Należy wybrać datę początku oraz datę końca oraz kliknąć „Generuj”.
W prawym górnym rogu widoku pojawi się link do pobrania raportu za dany okres w formacie *xlsx*.
> Raporty wysyłają się automatycznie na adres covid.head[at]put.poznan.pl.
> Dzienne co ranek o 7:00, tygodniowe w każdy poniedziałek o 00:00, miesięczne w każdy 1. dzień miesiąca o 00:00.
> **Nie istnieje konieczność wysyłania ich manualnie**.


## Dodawanie nowych elementów do list rozwijanych
### Dodawanie osób
**Przed dodaniem nowej osoby należy 2 razy sprawdzić, czy na pewno nie została już dodana.**
W przypadku konieczności dodania nowej osoby do listy rozwijalnej pojawi się formularz,
w którym należy uzupełnić następujące pola:
- **Tytuł*** - po kliknięciu na to pole pojawi się lista rozwijalna,z której należy wybrać odpowiedni tytuł.
Jeżeli w mailu nie zostało podane jaki stopień naukowy posiada podmiot należy wejść na stronę
https://info.put.poznan.pl/informator i sprawdzić;
jeżeli dana osoba nie posiada tytułu, ponieważ jest to np. pracownik techniczny lub student, wtedy należy wybrać „Pan”/”Pani”;
- **Imi**ę*;
- Drugie imię – należy wprowadzić drugie imię, ale tylko w przypadku, kiedy ktoś je poda, nie jest to pole obowiązkowe;
- **Nazwisko***;
- **Rola** - po kliknięciu na to pole pojawi się lista rozwijalna, z której należy wybrać odpowiedni status danej osoby;
**doktorant jest studentem**;
- **E-mail / Numer telefonu** * – jedno (wybrane) z tych pól jest polem obowiązkowym;
- DS – jeżeli jest to mieszkaniec osiedla studenckiego należy wybrać numer z listy rozwijalnej,
jeśli nie – należy zostawić pole puste;
- Jednostka organizacyjna - po kliknięciu na to pole pojawi się lista rozwijalna,
z której należy wybrać odpowiednią jednostkę, w której pracuje lub uczy się dana osoba. Dla pracowników wybieramy instytut,
dla studentów wydział. Aby dodać nową jednostkę organizacyjną, spójrz w punkt kolejny.
- **Stan zdrowia*** - po kliknięciu na to pole pojawi się lista rozwijalna,
z której należy wybrać odpowiedni opis stanu zdrowia danej osoby;
**uwaga: dodanie osoby ze statusem (pozytywny wynik testu) zlicza zakażenie do raportu**
(i nie wystarczy zmienić statusu osoby na zdrowy, żeby to odwołać).

Po uzupełnieniu powyższych pól należy kliknąć „Dodaj”. Lista zaktualizuje się.
Jeśli się nie zaktualizowała, [<ins>to wiedz, że coś się dzieje</ins>](https://github.com/virdiignis/PUT_COVID-19_Office_System/issues).

### Dodawanie jednostki organizacyjnej
Jednostką organizacyjną dotyczącą studenta jest wydział,
dotyczącą doktoranta lub pracownika – instytut.
Jednostki dodajemy z nazwą oficjalną, jak w informatorze, bez niczego więcej oprócz tej nazwy.
Mail do zgłaszania studentów – w przypadku wydziału to mail do dziekanatu, w przypadku instytutu do sekretariatu.
Mail do zgłaszania pracowników – mail do szefa jednostki – dziekana lub kierownika instytutu.
Zawsze wypełniamy oba pola – raz chodzi o studenta, następnym razem dodamy do tej jednostki pracownika –
oba pola mają być wypełnione przy tworzeniu.
Przed dodaniem nowej jednostki należy 2 razy sprawdzić, czy na pewno nie została już dodana.

W przypadku konieczności dodania nowej jednostki organizacyjnej pojawi się formularz,
w którym należy uzupełnić następujące pola:
- **Nazwa*** – należy wprowadzić nazwę jednostki, do której należy dana osoba; jeżeli jest to student – należy wpisać wydział;
jeżeli jest to pracownik – należy wejść na stronę https://info.put.poznan.pl/informator i wpisać odpowiedni instytut.
- **Email do zgłaszania studentów*** – mail do dziekanatu wydziału lub sekretariatu instytutu;
- **Email do zgłaszania pracowników*** – mail do kierownika danej jednostki np. e-mail do kierownika instytutu;
jeśli jest to pracownik, który nie przynależy do żadnego instytutu należy sprawdzić, kto jest jego przełożonym, przykład:
przełożonym pracowników DS’ów jest kierownik Zbigniew Jończyk;
przykład 2: przełożonym pracowników ochrony jest mgr Andrzej Tadych.
Więcej informacji można znaleźć pod linkiem https://bip.put.poznan.pl/pl/struktura-organizacyjna.

Po uzupełnieniu powyższych pól należy kliknąć „Dodaj”. Lista zaktualizuje się.
Jeśli się nie zaktualizowała [<ins>to wiedz, że coś się dzieje</ins>](https://github.com/virdiignis/PUT_COVID-19_Office_System/issues).


## Za co jest odpowiedzialny operator systemu?
System ma na celu ustruktouryzować informacje przetwarzane przez biuro i ułatwić raportowanie.
W pewnym stopniu automatyzuje niektóre zadania, i zbiera w jedno miejsce wiele narzędzi,
wcześniej porozrzucanych po różnych miejscach.
Niemniej, **najważniejszy w systemie jest operator**.
Ze względu na to, że zbyt generalne założenia przy automatyzacji mogą powodować pojawienie się w raportach błędnych danych
bez wiedzy operatora, część zadań, które można poddać automatyzacji, celowo pozostawiono w gestii operatora.  
Są to przede wszystkim:
* **Aktualizacje stanu zdrowia** – każda osoba posiada *stan zdrowia* widoczny w wielu miejscach platformy.
System w niektórych przypadkach przypomnia o takiej konieczności, jednak **obowiązkiem operatora jest ustalanie i aktualizowanie tego stanu**.
W szczególności należy z dużą uwagą ustawiać stan początkowy, w razie potrzeby prosić o uzupełnienie informacji o tym stanie i aktualizować go w późniejszym czasie,
a także dowiadywać się po zakończonych izolacjach o obecny status objętych nimi osób, i ich stan zdrowia aktualizować.

* **Stan pokoi izolacji w DS4** – ponieważ dane w tej części platformy mają odzwierciedlać stan faktyczny,
lokatorzy nie są automatycznie „wyprowadzani” z DS4 po zakończeniu izolacji. **To operator musi zaktualizować stan osobowy**,
kiedy osoba po zakończonej izolacji faktycznie zmieni miejsce pobytu. Podobnie ma się sprawa z osobami wprowadzanymi do DS,
i ze stanem czystości pokoi.

* **Wprowadzanie działań** – część działań, np. dotyczących przejęcia zmian, a także tworzenia, zamykania spraw,
dodawania osób itp. tworzy się automatycznie. Jednak wszystkie działania wykonane w rzeczywistym świecie należy do platformy
wprowadzić ręcznie. Podobnie należy odnotować emaile i telefony dotyczące danych spraw.

