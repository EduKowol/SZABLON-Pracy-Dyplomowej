# Profesjonalny szablon pracy dyplomowej (LaTeX)

Szablon obsługuje prace inżynierskie, magisterskie i doktorskie, pisane po polsku lub angielsku. Dane autora, język i typ pracy konfiguruje się wyłącznie w `config/metadata.tex`.

Rozbudowana dokumentacja dla studenta znajduje się w katalogu `docs/`:
[poradnik](docs/poradnik-studenta.md), [przykłady LaTeX-a](docs/latex-przyklady.md)
i [lista kontrolna](docs/lista-kontrolna.md).

## Spis treści

- [Powiązany szablon prezentacji](#powiązany-szablon-prezentacji)
- [Szybki start](#szybki-start)
- [Tryb elektroniczny i druk dwustronny](#tryb-elektroniczny-i-druk-dwustronny)
- [Opcjonalne wykazy](#opcjonalne-wykazy)
- [Opcjonalne strony i oświadczenia](#opcjonalne-strony-i-oświadczenia)
- [Kompilacja i porządek w katalogu](#kompilacja-i-porządek-w-katalogu)
  - [Ponowna kompilacja po usunięciu błędu](#ponowna-kompilacja-po-usunięciu-błędu)
- [Czysta paczka startowa](#czysta-paczka-startowa)
  - [TeXstudio](#texstudio)
- [Struktura i utrzymanie](#struktura-i-utrzymanie)
- [Duże elementy i strony poziome](#duże-elementy-i-strony-poziome)
- [Kod i listingi](#kod-i-listingi)
- [Walidacja przed oddaniem pracy](#walidacja-przed-oddaniem-pracy)

## Powiązany szablon prezentacji

Do przygotowania prezentacji na obronę pracy można wykorzystać powiązany
szablon LaTeX Beamer: [EduKowol/SZABLON-Prezentacji](https://github.com/EduKowol/SZABLON-Prezentacji.git).

## Szybki start

Do zalecanej kompilacji lokalnej na Windows potrzebne są **MiKTeX oraz Perl**,
ponieważ używany przez szablon program `latexmk` jest skryptem napisanym w
Perlu. Można zainstalować np. [Strawberry Perl](https://strawberryperl.com/),
a następnie ponownie uruchomić terminal. Overleaf nie wymaga instalowania
Perla na komputerze użytkownika.

1. Uzupełnij `config/metadata.tex`.
2. Ustaw `\thesislanguage` na `polish` albo `english`.
3. Ustaw `\thesistype` na `engineering`, `master` albo `doctoral`.
4. Zastąp teksty instruktażowe w `chapters/` własną treścią.
5. Dodawaj źródła do `bibliografia.bib` i cytuj je przez `\cite{klucz}`.
6. Uruchom `latexmk main.tex`. Gotowy dokument oraz wszystkie pliki pomocnicze znajdą się w katalogu `build/`.

## Tryb elektroniczny i druk dwustronny

Ustawienie `\thesisprintmode` w `config/metadata.tex` przyjmuje jedną z wartości:

- `digital` — domyślny PDF z równymi marginesami bocznymi 2,5 cm;
- `print` — druk dwustronny z marginesem wewnętrznym 3 cm i zewnętrznym 2 cm.

W trybie `print` rozdziały zaczynają się na stronach nieparzystych. Szablon może
więc dodać puste strony; jest to zamierzone i potrzebne przy druku dwustronnym.
Suma marginesów bocznych w obu trybach wynosi 5 cm, dlatego szerokość pola
tekstu i łamanie wierszy pozostają takie same.

## Opcjonalne wykazy

W pliku `config/metadata.tex` można niezależnie włączyć automatyczny spis
rysunków, spis tabel, spis listingów, wykaz skrótów oraz wykaz oznaczeń,
zmieniając odpowiednie wartości z
`false` na `true`:

```tex
\newcommand{\showlistoffigures}{true}
\newcommand{\showlistoftables}{true}
\newcommand{\showlistoflistings}{true}
\newcommand{\showabbreviationlist}{true}
\newcommand{\showsymbollist}{true}
```

Spisy rysunków i tabel powstają automatycznie z poleceń `\caption`, a spis
listingów z podpisów `caption` środowiska `lstlisting`. Symbole,
ich opisy i jednostki należy uzupełnić w `frontmatter/symbols.tex`, a skróty
w `frontmatter/abbreviations.tex`.

## Opcjonalne strony i oświadczenia

W `config/metadata.tex` można niezależnie włączyć dedykację, deklarację użycia
AI, podziękowania, informację o finansowaniu oraz dostępności danych i kodu:

```tex
\newcommand{\showdedication}{true}
\newcommand{\showaideclaration}{true}
\newcommand{\showacknowledgements}{true}
\newcommand{\showfundingstatement}{true}
\newcommand{\showavailabilitystatement}{true}
```

Treść należy uzupełnić w odpowiednich plikach katalogów `frontmatter/` i
`backmatter/`. Przykładowe oświadczenia trzeba zawsze dostosować do regulaminu
uczelni, zasad finansującego oraz warunków repozytorium danych lub kodu.

### Oświadczenie o wykorzystaniu AI w Politechnice Opolskiej

Zgodnie z § 7 ust. 5 zasad uczelni do pracy dyplomowej i rozprawy doktorskiej
dołącza się formularz 2B. W formularzu zaznacz odpowiedź TAK lub NIE.
Jeśli użycie AI wymaga ujawnienia, opisz je także w treści pracy i omów
z promotorem lub opiekunem naukowym.

W `config/metadata.tex` ustaw `\showaideclaration` na `true` i pozostaw
`\aideclarationpdf` puste, aby użyć wersji edytowalnej. Dane pracy są pobierane
z metadanych. Odpowiedź TAK lub NIE oraz pozostałe pola uzupełnij na początku
`frontmatter/ai-declaration-editable.tex`. Na liście zastosowań zmień `0` na
`1` przy każdej wybranej pozycji `\aicheck`. Sprawdź również miejsca na podpis
autora i potwierdzenie promotora lub opiekuna.

Oryginalny polski wzór jest w `frontmatter/ai-declaration-2b.pdf`. Jeśli składasz
oryginalny formularz, uzupełnij osobną kopię PDF i wskaż ją w
`\aideclarationpdf`. Sprawdź w końcowym dokumencie, czy widać wszystkie wpisy
i podpisy. Dołączenie stron do pracy nie przenosi weryfikowalnego podpisu
cyfrowego z pliku źródłowego. Zachowaj podpisany oryginał osobno.

#### Osobny PDF oświadczenia AI

Plik `oswiadczenie-ai.tex` w obu paczkach korzysta z tych samych metadanych
i tego samego formularza co praca. Generuje wyłącznie oświadczenie, także gdy
`\showaideclaration` jest wyłączone w pracy.

- **Paczka podstawowa i TeXstudio.** Otwórz `oswiadczenie-ai.tex` i uruchom
  **LuaLaTeX**. PDF znajdziesz obok pliku źródłowego.
- **Overleaf.** Ustaw `oswiadczenie-ai.tex` jako dokument główny, skompiluj
  przez **LuaLaTeX** i pobierz PDF. Aby wrócić do pracy, wybierz `main.tex`.
- **LatexMk.** W katalogu projektu uruchom `latexmk oswiadczenie-ai.tex`.
  Wynik znajdziesz w `build/oswiadczenie-ai.pdf`.

## Kompilacja i porządek w katalogu

### Który sposób kompilacji wybrać?

- **Paczka `basic` w TeXstudio.** Otwórz `main.tex` i wybierz **LuaLaTeX** jako
  kompilator. Po dodaniu lub zmianie cytowań wykonaj kolejno **LuaLaTeX → Biber
  → LuaLaTeX → LuaLaTeX**. Pierwsze uruchomienie LuaLaTeX tworzy plik
  `main.bcf`, którego potrzebuje Biber. Przy domyślnej konfiguracji plik
  `main.pdf` znajdziesz obok `main.tex`.
- **Paczka `latexmk` lub pełny szablon.** W terminalu uruchom
  `latexmk main.tex` albo użyj **Kompiluj i wyświetl** po skonfigurowaniu
  TeXstudio zgodnie z instrukcją poniżej. LatexMk sam uruchamia LuaLaTeX i Biber
  tyle razy, ile potrzeba. Otwórz `build/main.pdf`. W tym wariancie pomiń
  osobne uruchamianie bibliografii przez **F8**.
- **Overleaf — zalecana paczka `basic`.** Prześlij archiwum
  `szablon-pracy-dyplomowej-basic.zip`, wybierz `main.tex` jako dokument główny
  i **LuaLaTeX** jako kompilator. Overleaf sam uruchamia potrzebne przebiegi,
  w tym Biber. Przy ręcznym przenoszeniu projektu pomiń lokalny plik
  `latexmkrc` i katalog `build/`.

  Przy komunikacie **Compile Timeout** skorzystaj z instrukcji w załączniku A
  („Przekroczony czas kompilacji w Overleaf”) lub z [pomocy Overleaf](https://docs.overleaf.com/troubleshooting-and-support/fixing-and-preventing-compile-timeouts).

Poniższa instrukcja pracy z katalogiem `build/` dotyczy wariantu z LatexMk.

Konfiguracja `latexmkrc` kieruje PDF, logi, bibliografię i wszystkie pliki pomocnicze do katalogu `build/`. Katalog główny pozostaje dzięki temu czysty.

Przed pierwszą kompilacją lokalną w Windows sprawdź wymagane programy:

```text
perl --version
latexmk -v
lualatex --version
biber --version
```

Jeżeli `latexmk` zgłasza brak interpretera Perl albo polecenie `perl` nie jest
rozpoznawane, zainstaluj Perl (np. Strawberry Perl), zamknij i ponownie otwórz
terminal oraz TeXstudio, a potem powtórz sprawdzenie. Sam LuaLaTeX nie wymaga
Perla, ale zalecany w tym projekcie `latexmk` wymaga go do automatycznego
wykonywania wszystkich przebiegów LuaLaTeX i Bibera.

```text
latexmk main.tex       # kompilacja
latexmk -C main.tex    # usunięcie wszystkich artefaktów kompilacji
```

Gotowy dokument po kompilacji: `build/main.pdf`.

### Ponowna kompilacja po usunięciu błędu

Po nieudanej kompilacji `latexmk` może zachować informację o błędzie w swojej
bazie zależności. Jeżeli przyczyna została już usunięta — na przykład zamknięto
przeglądarkę blokującą `build/main.pdf` — ale zwykłe `latexmk main.tex` zgłasza,
że nie ma nic do wykonania, należy wymusić pełne przeliczenie projektu:

```text
latexmk -g main.tex
```

Taka sytuacja nie oznacza, że błąd nadal znajduje się w źródłach. Opcja `-g`
nakazuje ponownie wykonać reguły kompilacji bez usuwania plików pomocniczych.
Opcja `-C` ma inne zastosowanie: usuwa artefakty kompilacji i nie jest potrzebna
do zwykłego ponownego zbudowania dokumentu.

## Czysta paczka startowa

Pełny projekt zawiera rozdziały i załączniki demonstracyjne. Minimalną paczkę
dla nowej pracy, zawierającą jeden krótki rozdział i bez artefaktów kompilacji,
tworzy polecenie:

```text
python tools/create_release.py
```

Generator wymaga Pythona 3. Uruchom go z katalogu głównego repozytorium lub
skorzystaj z gotowego archiwum w `dist/`.

- `basic` (domyślny) tworzy `dist/szablon-pracy-dyplomowej-basic.zip` bez
  `latexmkrc`. To **zalecana paczka na początek**, zarówno do lokalnej pracy
  z LuaLaTeX (np. w TeXstudio), jak i do pracy w Overleaf.
- `latexmk` tworzy `dist/szablon-pracy-dyplomowej-latexmk.zip` z plikiem
  `latexmkrc` do automatycznej kompilacji lokalnej.

W skrypcie lub automatyzacji wybór można podać bez pytania:

```text
python tools/create_release.py --target basic
python tools/create_release.py --target latexmk
python tools/create_release.py --target basic --output dist/moj-szablon.zip
```

Wcześniejsze wartości `online` i `local` nadal działają jako aliasy
odpowiednio dla `basic` i `latexmk`.

Oba warianty zawierają ten sam styl i te same źródła pracy. Wariant
`basic` wskazuje LuaLaTeX w nagłówku `main.tex`, a `latexmk` korzysta
z dyrektywy dla LatexMk i dołącza plik `latexmkrc`. Deklaracja
`\documentclass` znajduje się bezpośrednio w `main.tex`, dzięki czemu edytory
internetowe, w tym Overleaf, mogą poprawnie wykryć dokument główny.

Katalog `dist/` nie jest wykluczony przez `.gitignore`. Obie gotowe paczki ZIP
mogą dzięki temu być przechowywane w repozytorium i udostępniane użytkownikom
bez konieczności lokalnego uruchamiania generatora. Po każdej zmianie plików
wchodzących w skład wydania należy ponownie wygenerować oba warianty i zapisać
zaktualizowane archiwa w repozytorium.

### TeXstudio

Poniższa konfiguracja powoduje, że TeXstudio uruchamia program `latexmk` w
katalogu projektu. Program automatycznie odczytuje znajdujący się tam plik
`latexmkrc`, który wybiera LuaLaTeX, uruchamia Biber w razie potrzeby i zapisuje
PDF oraz pliki pomocnicze w katalogu `build/`.

Przed konfiguracją należy zainstalować MiKTeX i Perl, ponownie uruchomić
TeXstudio, a następnie otworzyć w nim plik `main.tex`. Aby skonfigurować
budowanie projektu:

1. Otwórz **Opcje → Konfiguruj TeXstudio** i po lewej stronie wybierz
   **Zbuduj**.
2. Zaznacz znajdującą się na dole okna opcję **Pokaż opcje zaawansowane**.
3. W polu **Kompilator domyślny** wybierz `txs:///latexmk`.
4. W sekcji **Polecenia użytkownika** kliknij **+ Dodaj**.
5. W polu nazwy polecenia wpisz `user0:Latexmk LuaLaTeX`.
6. W polu polecenia wpisz dokładnie:

   ```text
   latexmk.exe -synctex=1 -interaction=nonstopmode -file-line-error %.tex
   ```

7. W sekcji **Opcje budowania → Dodatkowe ścieżki wyszukiwania**, w polu
   **Plik PDF**, wpisz:

   ```text
   build;
   ```

8. Zatwierdź konfigurację przyciskiem **OK**.

![Konfiguracja TeXstudio do kompilacji projektu przez LatexMk](docs/images/Ustawienia_TeXstudio.png)

Wartość `%.tex` oznacza aktualnie kompilowany dokument. Nie należy dopisywać do
polecenia opcji `-pdf` ani `-lualatex`: właściwy silnik i katalog wyjściowy są
ustawione centralnie w projektowym pliku `latexmkrc`. Wpis `build;` wskazuje
TeXstudio dodatkowe miejsce, w którym ma szukać utworzonego PDF-u. Średnik jest
separatorem ścieżek używanym w tym polu w systemie Windows.

Po zapisaniu ustawień otwórz `main.tex` i uruchom kompilację. Gotowy dokument
powinien pojawić się jako `build/main.pdf`. Jeśli TeXstudio przy pierwszym
otwarciu dokumentu poprosi o zgodę na zastosowanie projektowej dyrektywy
kompilacji, wybierz zgodę tylko dla tego dokumentu. Dyrektywa usuwa z
wbudowanego polecenia wyłącznie opcję `-pdf`, aby nie wymuszać pdfLaTeX;
pozostałe ustawienia przejmuje `latexmkrc`.

Jeśli pliku `bibliografia.bib` nie widać w panelu **Struktura** pod
**Bibliografia**, przejdź do **Opcje → Konfiguruj TeXstudio → Uzupełnianie**,
zaznacz `biblatex.cwl`, kliknij **OK** i ponownie otwórz `main.tex`.
To ustawienie pomaga edytorowi rozpoznać plik bibliografii. Podczas kompilacji
bibliografię przetwarza Biber uruchamiany przez LatexMk.

> **Uwaga dla użytkowników LatexMk.** Po zmianie `bibliografia.bib` użyj
> polecenia **Kompiluj i wyświetl**. LatexMk sam uruchamia Bibera, gdy jest
> potrzebny. Osobne polecenie **Bibliografia** (`F8` przy domyślnych skrótach)
> uruchamia Bibera niezależnie i może zwrócić błąd `Cannot find 'main.bcf'!`,
> ponieważ w tym szablonie plik pomocniczy znajduje się w katalogu `build/`.

## Struktura i utrzymanie

- `main.tex` — kolejność elementów;
- `config/metadata.tex` — dane i ustawienia pracy;
- `config/thesis-style.sty` — typografia, marginesy i lokalizacja;
- `frontmatter/` — oświadczenie i streszczenia PL/EN;
- `chapters/` — treść rozdziałów;
- `chapters/<nazwa-rozdziału>/` — rysunki, ich pliki źródłowe, dane, kod,
  skrypty MATLAB/Python i duże tabele danego rozdziału; szczegóły opisano w
  `chapters/README.md`;
- `tools/create_chapter.py` — bezpieczne tworzenie pliku i struktury nowego
  rozdziału;
- `assets/branding/` — logo uczelni i inne elementy identyfikacji wizualnej;
- `bibliografia.bib` — jedna baza bibliografii;
- `legacy/` — zachowana wersja pierwotna.

Zmiany wizualne wprowadzaj centralnie w `config/thesis-style.sty`. Nie wpisuj danych autora do `main.tex`, nie twórz bibliografii ręcznie i używaj `\label`, `\cref`, `\Cref` oraz `\cite`. Przed oddaniem pracy zawsze sprawdź aktualne wymagania uczelni.

Do zapisu liczb i jednostek używaj `siunitx`, np. `\qty{230}{\volt}`,
`\qty{50}{\hertz}`, `\num{1.25e-3}` i `\qtyrange{10}{20}{\milli\ampere}`.
Separator dziesiętny jest automatycznie dopasowywany do języka pracy.
Odwołania twórz przez `\cref{fig:etykieta}` lub `\Cref{fig:etykieta}`;
rodzaj elementu i jego polska albo angielska nazwa zostaną dobrane automatycznie.

Akapity oddzielaj pustym wierszem wyłącznie w kodzie źródłowym LaTeX-a.
W dokumencie akapit jest oznaczany wcięciem `0,75 cm`, bez dodatkowego odstępu
pionowego; pierwszy akapit po nagłówku nie ma wcięcia. Nie dodawaj ręcznie
`\\`, `\vspace` ani kilku pustych wierszy między zwykłymi akapitami.
Jeżeli również pierwszy akapit po nagłówku ma być wcięty, ustaw w
`config/metadata.tex` wartość `\indentfirstparagraph` na `true`.

## Duże elementy i strony poziome

Duże rysunki wstawiaj przez `\thesisgraphic`, które zachowuje proporcje i
ogranicza grafikę do szerokości oraz wysokości pola tekstowego:

```tex
\begin{figure}[htbp]
  \centering
  \thesisgraphic{chapters/05-implementacja-badania/figures/schemat.pdf}
  \caption{Schemat badanego systemu}
  \label{fig:schemat-systemu}
\end{figure}
```

Szerokie tabele `tabular` można objąć środowiskiem `thesiswidetable`.
Tabel `longtable` nie należy skalować, ponieważ są przeznaczone do podziału
między stronami. Dla pełnej strony poziomej użyj `thesislandscape`:

```tex
\begin{thesislandscape}
  \begin{figure}[p]
    \centering
    \thesisgraphic[max height=0.72\textheight]{sciezka/do/schematu.pdf}
    \caption{Rozbudowany schemat systemu}
    \label{fig:schemat-poziomy}
  \end{figure}
\end{thesislandscape}
```

Polecenie `\FloatBarrier` zatrzymuje wcześniejsze rysunki i tabele przed
przejściem do kolejnej części tekstu. Stosuj je tylko na logicznych granicach;
nie wymuszaj powszechnie położenia elementów opcją `[H]`.

## Kod i listingi

Kod przechowuj w katalogu `code/` danego rozdziału i wczytuj bez kopiowania:

```tex
\lstinputlisting[
  style=thesis-python,
  caption={Implementacja regulatora},
  label={lst:regulator}
]{chapters/05-implementacja-badania/code/regulator.py}
```

Dostępne style to `thesis-python`, `thesis-matlab`, `thesis-c`, `thesis-cpp`
i `thesis-shell`. Wybrany fragment pliku można ograniczyć opcjami
`firstline` i `lastline`. Listing otrzymuje numer rozdziałowy, trafia do
opcjonalnego spisu listingów i może być przywołany przez `\cref{lst:regulator}`.

Krótki przykład można umieścić bezpośrednio:

```tex
\begin{lstlisting}[
  style=thesis-matlab,
  caption={Wyznaczenie charakterystyki},
  label={lst:charakterystyka}
]
f = linspace(0, 1000, 500);
H = freqresp(sys, 2*pi*f);
\end{lstlisting}
```

Długich listingów nie ustawiaj jako elementów pływających: bez opcji `float`
mogą naturalnie dzielić się między stronami. Pełne programy lepiej udostępnić
w repozytorium lub dodatku, a w treści pokazywać tylko analizowane fragmenty.

## Walidacja przed oddaniem pracy

Podczas pisania pozostaw w `config/metadata.tex`:

```tex
\newcommand{\thesisstatus}{draft}
```

W tym trybie przykładowe dane powodują ostrzeżenia. Przed oddaniem ustaw
`final`; nieuzupełnione podstawowe metadane spowodują wtedy błąd kompilacji.
Pełną kontrolę treści zastępczych i plików uruchom poleceniem:

```text
python tools/validate_project.py --strict
```

Bez `--strict` skrypt drukuje raport, ale zwraca kod powodzenia, co jest wygodne
w trakcie pisania. Walidacja nie zastępuje sprawdzenia aktualnych wymagań
uczelni ani korekty merytorycznej i językowej.
