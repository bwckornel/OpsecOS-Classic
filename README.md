<div align="center">

# OpsecOS Classic

**Polska konsola na Alpine Linux · VirtualBox · x86_64**

[![Pobierz OpsecOS Classic v0.7.1](https://img.shields.io/badge/POBIERZ-v0.7.1-20b899?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/bwckornel/OpsecOS-Classic/releases/tag/v0.7.1)
[![Status wersji](https://img.shields.io/badge/STATUS-PUBLIC_BETA-f4ac57?style=for-the-badge)](#ograniczenia)
[![Alpine Linux](https://img.shields.io/badge/ALPINE-3.25-3975cf?style=for-the-badge&logo=alpinelinux&logoColor=white)](https://alpinelinux.org/)

[Instalacja](#instalacja) · [Pierwsza sesja](#pierwsza-sesja) · [Aplikacje](#aplikacje) · [Mullvad VPN](#mullvad-vpn) · [Komendy](#komendy) · [Pomoc techniczna](#pomoc-techniczna)

![Przykładowy ekran neofetch z kretem OpsecOS i parametrami maszyny](docs/neofetch.svg)

<sub>Oryginalny znak z pliku kret.txt. Parametry maszyny w podglądzie są przykładowe.</sub>

</div>

**OpsecOS Classic** to terminalowa edycja OpsecOS. Po starcie trafiasz prosto do polskiej konsoli. Możesz otworzyć dwupanelowy menedżer plików, prowadzić notatki, sprawdzić obciążenie maszyny albo uruchomić graficzną aplikację. Gdy zamkniesz aplikację i jej okno startowe, wracasz do konsoli.

System startuje z ISO. Mały dysk przechowuje dokumenty i ustawienia, a drugi mieści aplikacje i ich profile. Dzięki temu możesz wymienić obraz systemu i zachować swoje dane. Przed zmianą wersji zrób kopię obu dysków przy wyłączonej maszynie.

> [!WARNING]
> To eksperymentalna wersja do testów. Konsola loguje się automatycznie jako `root`. Dyski VHD i VDI nie są szyfrowane. Każdy, kto ma dostęp do uruchomionej maszyny lub kopii dysków, może uzyskać dostęp do danych. Do pierwszych prób użyj przykładowych plików.

## Instalacja

### 1. Pobierz trzy pliki

Otwórz **[wydanie v0.7.1](https://github.com/bwckornel/OpsecOS-Classic/releases/tag/v0.7.1)** i rozwiń **Assets**. Zapisz trzy pliki w jednym katalogu. Automatyczne archiwa GitHuba `Source code` nie są obrazami maszyny.

| Plik | Pobierasz | Rola w VirtualBoxie |
| --- | ---: | --- |
| `OpsecOS-0.7.1-x86_64.iso` | 68,5 MiB | Napęd optyczny. Zostaw ISO podłączone także po restarcie. |
| `OpsecOS-Dane.vhd` | 32 MiB | Dysk danych. Zawiera przygotowaną partycję FAT16 z etykietą `OPSECOSDATA`. |
| `OpsecOS-Programy-6GiB.vdi` | 4 MiB na początku | Dynamiczny dysk programów. Rośnie wraz z instalacjami do pojemności 6 GiB. |

<details>
<summary><b>Sprawdź pliki przed pierwszym uruchomieniem · SHA-256</b></summary>

W folderze z pobranymi plikami uruchom PowerShell i wpisz

```powershell
Get-FileHash -Algorithm SHA256 -Path .\OpsecOS-*
```

Na Linuksie możesz użyć `sha256sum OpsecOS-*`. Sumy poniżej dotyczą czystego zestawu beta. Po pierwszym zapisie zawartość dysków ulegnie zmianie.

```text
3d9b33c805b33757036bbcf2e4fc90f516cae65dfd4cdab9222ebdd351a40b8f  OpsecOS-0.7.1-x86_64.iso
aee07b2b6597effadfff24cd44b5385619a016265e297ca5de25341c4ef15fe2  OpsecOS-Dane.vhd
f1ba3bf460ec249eae5fc720a40819aeb9679c3b5fa4eb48566c8cb57d8cca1e  OpsecOS-Programy-6GiB.vdi
```

Jeśli suma świeżo pobranego pliku się różni, sprawdź wersję i źródło pobrania przed jego użyciem.

</details>

### 2. Utwórz maszynę w [VirtualBoxie](https://www.virtualbox.org/)

Wybierz **Nowa**, nazwij maszynę `OpsecOS Classic` i wybierz Linux 64-bit. Pomiń instalację nienadzorowaną oraz tworzenie dodatkowego pustego dysku. Poniżej znajdziesz proponowane ustawienia startowe.

| Ustawienie | Wartość |
| --- | --- |
| Pamięć | 4096 MB RAM |
| Procesor | 2 wirtualne rdzenie |
| Ekran | VMSVGA, na początek bez akceleracji 3D |
| Sieć | Karta 1 w trybie NAT, domyślna podsieć, zaznaczone „Kabel podłączony” |
| Rozruch | Napęd optyczny przed dyskiem twardym |

W **Ustawienia → Pamięć masowa** podłącz ISO jako płytę. Przy kontrolerze SATA wybierz dwukrotnie **Dodaj dysk twardy → Wybierz istniejący dysk**. Podłącz VHD do portu 0, a VDI do portu 1. Przed startem powinny być widoczne dwa dyski i jeden napęd optyczny.

### 3. Przygotuj dysk programów

Uruchom maszynę. Gdy pojawi się znak `#`, wpisz poniższe polecenia bez znaku zachęty.

```sh
sesja
dyski
programy status
```

Jeżeli system pokazuje **„Programy i profile: zapis trwały”**, dysk jest już gotowy. Przejdź do [pierwszej sesji](#pierwsza-sesja).

> [!IMPORTANT]
> Tylko przy pierwszym uruchomieniu z nowym VDI wpisz `programy dysk`. Polecenie formatuje oznaczoną pustą partycję jako ext4. Sprawdź, czy widzisz właściwy dysk 6 GiB. Potwierdź słowem `TAK`, poczekaj na komunikat o zakończeniu i wpisz `reboot`. Nie formatuj VHD z danymi.

Po restarcie uruchom ponownie `sesja` i `programy status`. Sprawdź osobno zapis katalogu `Moje` i zapis programów. Działający VHD nie oznacza jeszcze, że działa VDI.

## Pierwsza sesja

**Masz minutę?** Wypróbuj poniższe polecenia po kolei. Z menu i monitora wrócisz klawiszem <kbd>q</kbd>.

```sh
neofetch
menu
pomoc siec
programy test
monitor
```

**Sprawdź zapis po restarcie.** Dodaj przykładową notatkę, ustaw motyw i zapisz preferencje.

```sh
notatki dodaj Pierwszy start OpsecOS
motyw grafit
akcent blekit jasnoszary
zapisz ustawienia
reboot
```

Po uruchomieniu wpisz `notatki lista`. Jeśli brakuje wpisu, sprawdź wynik `sesja` przed zapisaniem kolejnych danych.

| Miejsce | Co się tam znajduje | Co dzieje się po wyłączeniu |
| --- | --- | --- |
| `~/Moje` | Dokumenty, notatki, zadania, kosz, kopie i raporty | Pozostają przy podłączonym VHD. W sesji RAM znikają. |
| `/mnt/opsecos/Ustawienia` | Zapisane preferencje, zakładki i skróty | Wracają po `zapisz ustawienia` i starcie z tym samym VHD. |
| `/mnt/opsecos-apps` | Pakiety, biblioteki i profile aplikacji użytkownika `opweb` | Pozostają na przygotowanym VDI. |
| `/tmp` i `/run` | Pliki tymczasowe, schowek sesji, bieżący stan usług | Znikają po pełnym wyłączeniu maszyny. |

## Aplikacje

Przy pierwszym uruchomieniu potrzebujesz internetu. System pobiera brakujące pakiety z repozytoriów Alpine, a w przypadku aplikacji Flatpak także z Flathuba. Przed dużą instalacją sprawdź wolne miejsce przez `programy status`.

| Uruchomienie | Co się wydarzy |
| --- | --- |
| `firefox` lub `programy firefox` | Uruchamia Firefox ESR lub Firefox w sesji X11 z Openboxem. Skrót `firefox` działa w interaktywnej konsoli OpsecOS. |
| `telegram` lub `programy telegram` | Szuka natywnego Telegram Desktop. Jeśli nie znajdzie wykonywalnego programu po instalacji, próbuje wersji Flatpak. |
| `programy tor` | Przygotowuje Tor Browser Launcher przez Flatpak. Pobieranie zależności widać w konsoli, a komunikaty startowe w osobnym oknie. |
| `programy python` lub `programy sudo` | Obie wersje sprawdzają i w razie potrzeby instalują razem Python 3 i sudo. |
| `mullvad` lub `programy mullvad` | Otwiera tekstowy wybór serwera Mullvad przez WireGuard. |

**Przykład z Pythonem** — przejdź do swojego katalogu i sprawdź interpreter.

```sh
programy python
moje
python3 --version
python3 -c 'print("Witaj w OpsecOS!")'
```

Własny skrypt zapisany w tym katalogu uruchomisz przez `python3 plik.py`. Konsola działa jako administrator, a aplikacje graficzne otwierają się na koncie `opweb`.

## Mullvad VPN

OpsecOS ma własne tekstowe menu do obsługi konta Mullvad i tunelu WireGuard. Do połączenia potrzebujesz aktywnego konta Mullvad. Integracja nie jest oficjalną aplikacją dostawcy.

![Przykład menu Mullvad w OpsecOS z wyborem Warszawy i listą serwerów](docs/mullvad.svg)

<sub>Rekonstrukcja menu z wersji 0.7.1. Lista serwerów jest pobierana na żywo, więc numery pozycji mogą się zmienić.</sub>

1. Wpisz `mullvad`. Numer konta podaj dopiero w ukrytym polu, gdy program o niego poprosi.
2. Jeśli pojawi się pytanie o rejestrację nowego urządzenia, przeczytaj je przed potwierdzeniem. Zapis klucza na VHD jest opcjonalny.
3. Wybierz kolejno kraj, miasto i serwer. Wpisz numer widoczny przy danej pozycji. Klawisz `q` przerywa wybór.
4. Poczekaj na potwierdzenie serwera. Polecenie `mullvad status` pokazuje czas ostatniej wymiany kluczy w sekundach epoki Unix. Wartość `0` oznacza brak potwierdzonej wymiany.
5. Zakończ połączenie przez `mullvad rozlacz`.

> [!CAUTION]
> Jeśli zgodzisz się na zapis klucza urządzenia, pozostanie on na **niezaszyfrowanym VHD**. Nie udostępniaj używanych dysków, plików `.conf`, numeru konta ani kluczy. Samo otwarcie programu lub utworzenie interfejsu nie potwierdza połączenia. Wersja beta nie gwarantuje blokady ruchu po awarii tunelu.

## Komendy

Katalog obejmuje wszystkie **65 haseł z `pomoc`** w obrazie 0.7.1, dodatkowe nazwy, funkcje powłoki i warianty uruchamiania. Wpisuj nazwy bez polskich znaków. Wielkie litery w przykładach, takie jak `PLIK`, `ID` czy `NUMER`, zastąp własną wartością.

[Obsługa](#obsluga) · [Wygląd](#wyglad) · [Programy](#programy) · [Sieć](#siec) · [VPN](#vpn) · [Pliki](#pliki) · [Notatki](#notatki) · [Pakiety](#pakiety) · [System](#system) · [Dodatki](#zabawa)

<a id="obsluga"></a>

### Konsola i pomoc

| Polecenie | Działanie |
| --- | --- |
| `menu` | Otwiera menu. Użyj strzałek, <kbd>Enter</kbd> i <kbd>q</kbd>. |
| `ustawienia` | Otwiera panel wyglądu, klawiatury i zapisu preferencji. |
| `pomoc` · `pomoc siec` | Wyświetla pełny katalog lub przykład użycia wybranej komendy. |
| `literowka pomco` | Szuka najbardziej podobnej nazwy w katalogu. |
| `samouczek` | Prowadzi przez trzy ćwiczenia w katalogu tymczasowym. Wpisz `q`, aby wyjść. |
| `komenda-dnia` | Pokazuje przykład dobrany według dnia roku. |
| `historia` · `historia wylacz` · `historia wlacz` | Pokazuje składnię lub przełącza historię i edycję w bieżącej powłoce. Wyłączenie nie usuwa wcześniejszych wpisów. |
| `ostatnie wget` | Wyszukuje fragment tekstu w historii bieżącej powłoki. |
| `skrot ll ls -l` | Zapisuje nazwę i argumenty programu. Uruchom przez `ll` albo `skrot ll`. Skrót `ll Moje` dopisze argument. |
| `zakladka dodaj praca` · `zakladka praca` | Zapamiętuje aktualny katalog, a następnie pozwala do niego wrócić. |

Nazwy skrótów i zakładek zaczynaj literą. Dalej możesz użyć liter ASCII, cyfr, `_` i `-`. Po zmianach wykonaj `zapisz ustawienia`, jeśli chcesz zachować je na VHD.

<a id="wyglad"></a>

### Wygląd i klawiatura

| Polecenie | Dostępne wartości |
| --- | --- |
| `motyw grafit` | Zestaw kolorów konsoli. Wybierz `grafit`, `czarny` lub `jasny`. |
| `akcent blekit szary` | Pierwsza wartość zmienia nazwę użytkownika (`bialy`, `blekit`, `czarny`, `domyslny`). Druga zmienia linie (`szary`, `jasnoszary`, `grafit`, `domyslny`). |
| `font duzy` | Wybiera `maly` lub `duzy` i wyświetla próbkę znaków. |
| `prompt dwa` | Znak zachęty w jednym lub dwóch wierszach. Opcje `jeden` i `dwa`. |
| `powitanie Witaj ponownie` | Ustawia tekst wyświetlany po zalogowaniu. |
| `kontrast tak` · `kontrast nie` | Włącza lub wyłącza większy krój pisma i jaśniejsze linie. |
| `klawiatura pl` · `klawiatura us` | Zmienia układ klawiatury lokalnej konsoli tekstowej. |

<a id="programy"></a>

### Programy i instalator

| Polecenie | Działanie |
| --- | --- |
| `programy` · `programy status` | Pokazuje tryb zapisu, zajętość dysku, wykryte aplikacje i stan instalacji Pythona. |
| `programy dysk` | Przygotowuje nową oznaczoną partycję VDI po potwierdzeniu `TAK`. Wymaga restartu. |
| `programy test` | Pokazuje trasę IPv4, DNS i wynik aktualizacji indeksów APK. |
| `programy wejscie` | Wyświetla urządzenia wejściowe jądra i ostatnią listę urządzeń X11, jeżeli jest dostępna. |
| `programy python` · `programy sudo` | Przygotowuje oba narzędzia. Poczekaj na zakończenie instalacji startowej. |
| `programy firefox` · `firefox` | Otwiera przeglądarkę. |
| `programy telegram` · `telegram` | Otwiera komunikator. |
| `programy tor` | Uruchamia launcher i Tor Browser. Nie zamykaj okna startowego podczas pracy. |
| `programy mullvad` | Otwiera menu opisane w [sekcji VPN](#vpn). |
| `programy start` | Operacja startowa systemu. Przygotowuje sieć i uruchamia konfigurację Pythona oraz sudo. |

<a id="siec"></a>

### Sieć i prywatność

| Polecenie | Działanie |
| --- | --- |
| `siec` | Sprawdza kartę, adres IPv4, trasę domyślną, DNS i HTTP do `example.com`. |
| `polacz` · `online` | Podnosi fizyczne interfejsy widoczne w maszynie i restartuje usługę `dhcpcd`. |
| `offline` | Zatrzymuje `dhcpcd` i wyłącza wykryte karty. Połączenia zostaną przerwane. |
| `adres` | Pokazuje adresy IPv4 maszyny i publiczny IPv4 odczytany z `api4.ipify.org`. |
| `dns sprawdz example.com` | Pyta resolver o domenę. Bez nazwy używa `example.com`. |
| `transfer` | Wyświetla liczniki odebranych i wysłanych bajtów dla każdej karty. |
| `ipv6 sprawdz` | Próbuje pobrać publiczny adres przez `api6.ipify.org`. |
| `vpn sprawdz 203.0.113.10` | Porównuje publiczny IPv4 z podanym adresem. Zastąp przykładowy adres oczekiwanym adresem wyjścia. |
| `prywatnosc` | Wyjaśnia, które testy wysyłają zapytania do usług zewnętrznych. |

<a id="vpn"></a>

### Mullvad i WireGuard

| Polecenie | Działanie |
| --- | --- |
| `mullvad` · `mullvad menu` | Używa bieżącej sesji lub prosi o zalogowanie, a potem wyświetla wybór serwera. |
| `mullvad zaloguj` | Rozpoczyna ponowne logowanie. Numer konta podaj tylko w ukrytym polu. |
| `mullvad serwer` | Otwiera wybór lokalizacji i pozwala zmienić serwer bieżącego profilu. |
| `mullvad status` | Sprawdza interfejs `opmullvad` i pokazuje ostatnią wymianę kluczy. |
| `mullvad rozlacz` | Wyłącza tunel przez `wg-quick`. |
| `programy mullvad polacz PLIK.conf` | Wczytuje własny standardowy profil WireGuard. Skrypt odrzuca m.in. dyrektywy `PreUp`, `PostUp`, `PreDown`, `PostDown` i `SaveConfig`. |

Równoważne dłuższe formy to `programy mullvad menu`, `programy mullvad zaloguj`, `programy mullvad serwer`, `programy mullvad status` i `programy mullvad rozlacz`. Import pliku wymaga formy `programy mullvad polacz`.

<a id="pliki"></a>

### Pliki, kopie i zapis

| Polecenie | Działanie |
| --- | --- |
| `sesja` | Sprawdza zapis danych i programów oraz wskazuje, co jest w RAM. |
| `moje` | Przechodzi do osobistego katalogu `Moje`. |
| `zapisz ustawienia` | Kopiuje preferencje bieżącej sesji na podłączony VHD. |
| `pliki` | Otwiera bieżący katalog i `Moje` w dwóch panelach. |
| `szukaj nazwa raport .` | Szuka fragmentu nazwy bez rozróżniania wielkości liter. Kropka oznacza bieżący katalog. |
| `szukaj tresc "ważny tekst" .` | Wyszukuje dosłowny tekst w plikach i wypisuje numery wierszy. Oba tryby domyślnie przeszukują bieżący katalog. |
| `podglad tekst.txt` | Pokazuje plik stronami. Wyjdź przez `q`. |
| `miejsce .` | Pokazuje użycie systemu plików i największe pozycje w katalogu. Możesz pominąć ścieżkę. |
| `kosz dodaj PLIK` | Przenosi zwykły plik do `Moje/.Kosz` i zwraca identyfikator. |
| `kosz` · `kosz lista` | Wypisuje identyfikatory i pierwotne ścieżki. |
| `kosz odzyskaj ID` | Przywraca plik, jeżeli istnieje katalog docelowy i nazwa jest wolna. |
| `kopia dokument.txt` | Pakuje plik lub katalog do `Moje/Kopie`. Obsługuje zwykłe pliki i katalogi. |
| `przywroc PLIK.tar.gz` | Sprawdza wpisy archiwum, wyświetla listę i po potwierdzeniu rozpakowuje do nowego katalogu w `Moje`. |

**Sterowanie w `pliki`** — <kbd>Tab</kbd> zmienia panel, <kbd>o</kbd> otwiera, <kbd>c</kbd> kopiuje plik, <kbd>k</kbd> przenosi do kosza, <kbd>u</kbd> przechodzi wyżej, <kbd>l</kbd> pokazuje pełną listę, <kbd>q</kbd> kończy.

> [!TIP]
> Kopia w `Moje/Kopie` znajduje się na tym samym dysku co dokumenty. Aby zabezpieczyć się na wypadek utraty VHD, przechowuj osobną kopię poza maszyną.

<a id="notatki"></a>

### Notatki, zadania i narzędzia

| Polecenie | Działanie |
| --- | --- |
| `notatki dodaj Kup kabel` | Dopisuje tekst z datą i godziną do `Moje/notatki.txt`. |
| `notatki` · `notatki lista` | Pokazuje ponumerowane wpisy. |
| `todo dodaj Sprawdzić kopię` | Tworzy zadanie w `Moje/todo.txt`. |
| `todo` · `todo lista` | Wyświetla zadania wraz z numerami. |
| `todo zrob 2` | Oznacza drugą pozycję jako ukończoną. |
| `schowek ustaw tekst` | Zapisuje tekst w schowku sesji. Bez tekstu czyta standardowe wejście. |
| `schowek` · `schowek pokaz` | Odczytuje schowek OpsecOS, niezależny od schowka hosta. |
| `kalk 12 x 4` | Dwa argumenty liczbowe i operator ze spacjami. Dostępne `+`, `-`, `x`, `'*'`, `/` i `%`. Ułamki zapisuj z kropką. |
| `timer 30s` · `timer 10m` · `timer 1h` | Odlicza czas i wysyła sygnał terminala. Liczba bez jednostki oznacza sekundy. |

<a id="pakiety"></a>

### Pobieranie i pakiety APK

| Polecenie | Działanie |
| --- | --- |
| `pobierz https://example.com/ strona.html` | Pobiera plik przez HTTP lub HTTPS. Odmawia nadpisania istniejącego celu. |
| `suma obraz.iso` | Wyświetla sumę SHA-256 pliku. |
| `suma obraz.iso OCZEKIWANA_SUMA` | Porównuje wynik z podaną sumą. |
| `pakiety szukaj nano` | Szuka pasujących pakietów Alpine. |
| `rozmiar nano` | Symuluje instalację i pokazuje rozmiary nowych pakietów, jeśli są dostępne. Możesz podać kilka nazw. |
| `dodatki edytor` | Pokazuje plan i po potwierdzeniu instaluje `nano`. |
| `dodatki archiwa` | Instaluje `zip` i `unzip` po potwierdzeniu. |

<a id="system"></a>

### System i VirtualBox

| Polecenie | Działanie |
| --- | --- |
| `neofetch` | Wyświetla kreta, wersję systemu, jądro, czas pracy, liczbę pakietów, CPU, RAM i tryb zapisu. |
| `info` | Podaje wersję systemu, procesor, pamięć i czas pracy. |
| `monitor` | Pokazuje paski CPU, RAM, swapu i dysku aplikacji oraz GPU, gdy sterownik dostarcza odczyt. Wyjdź przez `q`. |
| `startlog` | Wyświetla komunikaty jądra od startu systemu. |
| `uslugi` | Pokazuje stan usług OpenRC i opis najważniejszych z nich. |
| `raport` | Zapisuje w `Moje` informacje o systemie, sesji, adresach, trasach i usługach. Przejrzyj treść przed udostępnieniem. |
| `dyski` | Wypisuje napędy ISO, dyski, partycje, rozmiary w sektorach i zamontowane systemy plików. |
| `zrzut-terminala` | Zapisuje widoczny tekst lokalnej konsoli w pliku `Moje/ekran-…`. Nie przechwytuje okien graficznych. |
| `wymiana NazwaUdzialu` | Montuje skonfigurowany udział VirtualBox w `/mnt/wymiana`. Wymaga sterownika `vboxsf`. Udostępniaj tylko potrzebny folder. |
| `rozdzielczosc` | Pokazuje liczbę wierszy i kolumn oraz tryby zgłaszane przez sterownik obrazu. |
| `wylacz` | Pokazuje stan sesji, ostrzega o plikach tymczasowych i prosi o potwierdzenie wyłączenia. |

<a id="zabawa"></a>

### Zegar, gry i efekty

| Polecenie | Działanie |
| --- | --- |
| `logo` | Wyświetla tekstowy znak OpsecOS. Kolorowego kreta zobaczysz w `neofetch`. |
| `zegar` | Duży zegar terminalowy. Zatrzymaj przez <kbd>Ctrl</kbd> + <kbd>C</kbd>. |
| `snake` | Gra w węża. Użyj strzałek lub WASD, wyjdź przez `q`. |
| `pisanie` | Sprawdza czas i dokładność przepisywania zdania. |
| `matrix` | Wyświetla zielony deszcz znaków. Klawisz `q` kończy pokaz. |

<details>
<summary><b>Skróty, literówki i polecenia wewnętrzne</b></summary>

| Nazwa | Do czego służy |
| --- | --- |
| `pomco` · `pomo` · `notaki` · `ustawenia` · `seic` | Rozpoznawane literówki. Uruchamiają mechanizm podpowiedzi. Wpisz poprawną nazwę, aby wykonać operację. |
| `op` · `op menu` · `op info` | Główny skrypt obsługujący polecenia konsoli. Bez argumentów otwiera menu. |
| `op wykonaj-skrot NAZWA` | Wewnętrzna obsługa zapisanego skrótu. Dodatkowe argumenty trafiają na koniec polecenia. |
| `op moje` · `op zakladka NAZWA` | Wypisują ścieżkę. Użyj `moje` lub `zakladka NAZWA`, aby zmienić katalog interaktywnej powłoki. |
| `apk-online` · `apk-online PAKIET` | Pomocnik aktualizujący indeksy APK i instalujący wskazane pakiety. Tryby `--boot` i `--dns` obsługują start sieci oraz DNS. |
| `konsola` | Skrypt uruchamiany przez system do automatycznego logowania administratora na pierwszej konsoli. |

Wbudowane narzędzia Linuksa też są dostępne. `pwd` pokazuje katalog, `ls` wyświetla zawartość, `mkdir test` tworzy katalog, `top` pokazuje procesy, `reboot` restartuje maszynę, a `poweroff` wyłącza ją bez dodatkowego pytania OpsecOS.

</details>

## Pomoc techniczna

<details>
<summary><b>Po restarcie zniknęły notatki lub programy</b></summary>

Uruchom `sesja`, `dyski` i `programy status`. Sprawdź, czy podłączone są te same pliki VHD i VDI, których używano wcześniej. Jeśli pliki są jeszcze widoczne w sesji RAM, skopiuj je przed wyłączeniem. Świeży dysk z wydania nie zawiera poprzednich danych.

</details>

<details>
<summary><b>APK zgłasza DNS: transient error albo no such package</b></summary>

Uruchom kolejno `siec`, `dns sprawdz dl-cdn.alpinelinux.org` i `programy test`. Jeśli nie ma trasy, sprawdź kartę 1 i połączenie kabla, a następnie wpisz `online`. Obraz beta rozpoznaje domyślny prefiks MAC VirtualBoxa i korzysta z typowej konfiguracji NAT z bramą `10.0.2.2` i DNS `10.0.2.3`. Sieć mostkowana lub inna podsieć może wymagać zmian konfiguracji.

</details>

<details>
<summary><b>Aplikacja graficzna nie reaguje na klawiaturę lub mysz</b></summary>

Kliknij okno maszyny. Domyślny klawisz hosta w VirtualBoxie na Windows to prawy <kbd>Ctrl</kbd>. Po powrocie do konsoli wpisz `programy wejscie`. Sprawdź, czy na liście widać klawiaturę i urządzenie wskazujące. Przy błędzie dotyczącym `/lib/modules` sprawdź, czy maszyna startuje z właściwego ISO.

</details>

<details>
<summary><b>Tor Browser pokazuje czarny ekran lub proces Tora się zatrzymał</b></summary>

Przy pierwszej instalacji poczekaj na zakończenie pobierania w konsoli. Zostaw otwarte okno „Tor Browser – start”. Po zakończeniu procesu odczytaj kod i naciśnij Enter. Sprawdź `ip addr show lo`, obecność `127.0.0.1` oraz wolne miejsce przez `programy status`. Otwarte okno przeglądarki nie oznacza aktywnego połączenia z siecią Tor.

</details>

<details>
<summary><b>Mullvad nie potwierdza połączenia</b></summary>

Sprawdź `mullvad status` i komunikat bezpośrednio przed błędem. Jeśli tunel nie jest aktywny, sprawdź `siec` i `programy test`. Przy zgłoszeniu podaj etap awarii, np. wybór serwera albo konfiguracja DNS. Usuń z komunikatów dane konta, adresy i identyfikatory urządzenia.

</details>

## Ograniczenia

- System jest przeznaczony do testowania w VirtualBoxie na x86_64. Konfiguracja sieci zakłada domyślny NAT.
- Start może automatycznie pobrać Python i sudo. Pierwsze otwarcie programu graficznego pobiera zależności. Zostaw wolne miejsce na hoście i na VDI.
- Stan zapisanej maszyny i migawki mogą zawierać pamięć sesji. Przed przekazaniem komuś systemu użyj czystych obrazów wydania.
- Włączenie VPN lub Tor Browser nie daje gwarancji anonimowości. Sprawdź stan połączenia przed rozpoczęciem pracy.

## Zgłaszanie błędów

[Otwórz zgłoszenie](https://github.com/bwckornel/OpsecOS-Classic/issues/new) i dodaj wersję ISO, wersję VirtualBoxa, ustawienia RAM i grafiki, wpisaną komendę oraz oczekiwany i faktyczny wynik. Wklej tylko potrzebne wiersze z komunikatu błędu. Usuń dane prywatne z raportów i zrzutów ekranu.

---

<div align="center">

**OpsecOS Classic** · v0.7.1 · Public Beta

[Wydania](https://github.com/bwckornel/OpsecOS-Classic/releases) · [Lista komend](#komendy) · [Wróć na górę](#opsecos-classic)

</div>
