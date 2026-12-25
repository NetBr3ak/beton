# BETON

[![tests](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml/badge.svg)](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[English](README.md)

BETON to wtyczka open source do Claude Code. Po każdej edycji uruchamia linter, kontrolę typów i powiązane testy, a błędy przekazuje modelowi Claude. Dzięki temu pomyłka wychodzi na jaw, gdy zmiana jest jeszcze niewielka. BETON odrzuca też typowe obejścia, takie jak `# noqa`, `@ts-ignore` i pomijanie testów, zanim trafią do pliku.

Obsługuje języki Python, TypeScript, JavaScript, Rust i Go. Nie każdy z nich ma wszystkie trzy kontrole: zobacz [tabelę](#kontrole).

Wersja 0.3.2, wydana 26 listopada 2026 r. ([opisy wydań](https://github.com/NetBr3ak/beton/releases), po angielsku).

Ograniczenia, które warto znać przed instalacją:

- Kontrola działa po edycji. Nie cofa zapisanej zmiany.
- Obejmuje narzędzia `Write`, `Edit` i `MultiEdit`. Nie sprawdza plików zapisanych przez Bash.
- Jeśli narzędzie nie jest dostępne w `PATH`, jego kontrola jest pomijana bez komunikatu i liczy się jako zaliczona. Wyjątkiem są testy JavaScriptu i TypeScriptu: gdy brakuje narzędzia bun, BETON wywołuje Vitest przez `npx`, a brak Vitest zgłasza jako błąd.
- Domyślne limity czasu to 4 sekundy na linter, 5 na kontrolę typów i 8 na testy. Dłuższa kontrola liczy się jako błąd. [Limity można zwiększyć](#konfiguracja).
- BETON nie jest zabezpieczeniem ani izolowanym środowiskiem i nie dowodzi, że zmiana jest poprawna. Pełny zestaw testów uruchamiaj w CI.

## Instalacja

Potrzebne są: Claude Code z obsługą wtyczek, Bash, Python 3.11 lub nowszy i Node.js.

```bash
claude plugin marketplace add https://github.com/NetBr3ak/beton
claude plugin install beton@beton
```

Po instalacji uruchom Claude Code ponownie. Lintery, narzędzia do kontroli typów i testów zainstaluj osobno, bo BETON ich nie pobiera. Polecenie `/beton` pokazuje, czy ruff, mypy, pytest, eslint, tsc, bun i vitest są dostępne w `PATH`.

W lokalnym klonie użyj `claude plugin marketplace add "$PWD"` zamiast adresu URL. Zobacz [instrukcję wtyczek Claude Code](https://code.claude.com/docs/en/discover-plugins). Wtyczki nie można zainstalować w czacie Claude ani w Cowork, bo ma pliki wykonywalne w głównym katalogu `bin/`. Zobacz [obsługę wtyczek w aplikacjach](https://claude.com/docs/plugins/platform-support).

## Przykład

W tym projekcie `test_checkout.py` testuje `checkout.py`, który importuje `pricing.py`. Edycja zmienia cenę w `pricing.py` z 1 na 2. W Pythonie BETON sprawdza importy, więc uruchamia `test_checkout.py` i przekazuje błąd modelowi Claude (wynik skrócony, ścieżki względne):

```text
src/shop/pricing.py: verifier errors. Fix before proceeding.
tests/test_checkout.py:3: in test_total
    assert price() == 1
E   assert 2 == 1
1 failed in 0.01s
```

Obejścia odrzuca osobna kontrola. Gdy Claude próbuje dodać `# noqa`, edycja nie dochodzi do skutku (komunikat skrócony, ścieżka względna):

```text
BETON BYPASS REFUSED: 'noqa' pattern in src/shop/pricing.py. Fix the underlying error rather than suppressing it.
```

Kolejność kontroli:

```mermaid
flowchart LR
    A[Planowana edycja] --> B{Znane obejście?}
    B -->|tak| C[Odmowa przed wykonaniem]
    B -->|nie| D[Zapis pliku]
    D --> E[Linter]
    E -->|sukces| F[Kontrola typów]
    F -->|sukces| G[Powiązane testy]
    E -->|błąd| H[Zwrot błędu do Claude]
    F -->|błąd| H
    G -->|błąd| H
```

## Kontrole

| Język | Linter | Kontrola typów | Testy |
|---|---|---|---|
| Python | ruff, a gdy go nie ma, flake8 | mypy, a gdy go nie ma, pyright | pytest |
| TypeScript | eslint | tsc z pobliskim tsconfig.json | bun test, a gdy go nie ma, lokalny vitest |
| JavaScript | eslint | Brak | bun test, a gdy go nie ma, lokalny vitest |
| Rust | cargo clippy, gdy Cargo.toml jest w głównym katalogu repozytorium | W ramach clippy | cargo test, gdy są pasujące pliki testów |
| Go | staticcheck | go vet | Brak |

W Pythonie zacznij od `python3 -m pip install ruff mypy pytest`. W TypeScripcie i JavaScripcie BETON szuka poleceń `eslint` i `tsc` w `PATH`, a nie w `node_modules/.bin`. Możesz je zainstalować przez `npm install -g eslint typescript`. Ich pliki konfiguracyjne i Vitest trzymaj w projekcie. Błędna konfiguracja zainstalowanego narzędzia jest zgłaszana jako błąd. ESLint działa tylko wtedy, gdy w katalogu edytowanego pliku lub wyżej istnieje plik `eslint.config.*` albo `.eslintrc*`. tsc sprawdza cały projekt, ale BETON zgłasza tylko błędy w edytowanym pliku, rozpoznanym po pełnej ścieżce. Błędy w innych plikach wykryją testy i CI.

W Pythonie BETON śledzi importy bezpośrednie i pośrednie, także w plikach `conftest.py`. Nie rozpoznaje importów dynamicznych ani własnych reguł nazewnictwa pytest.

BETON dobiera też testy według nazw: `test_NAME.EXT`, `NAME_test.EXT`, `NAME.test.EXT` lub `NAME.spec.EXT`. Po edycji takiego pliku uruchamia właśnie ten plik. Wyszukiwanie kończy się na najbliższym pliku projektu, na przykład `pyproject.toml`, albo na głównym katalogu Git. Testy działają tylko w katalogu roboczym Git. BETON nie uruchamia całego zestawu po każdej edycji.

## Ochrona testów i usuwanie kodu

Kontrola szuka w nowym tekście komentarzy wyciszających błędy oraz znaczników, które pomijają testy lub uruchamiają tylko wybrane. Sprawdza też polecenia Bash, które usuwają lub przenoszą pliki o typowych nazwach testów. Analizuje tylko tekst i składnię, więc nie daje pełnej ochrony przed agentem, który celowo omija reguły.

Usuwanie testów Pythona ma wąski wyjątek:

- Proste polecenie `rm source.py test_source.py` jest dozwolone, gdy każdy test w pliku używa usuwanego kodu. Usunięcie niepowiązanego kodu nie wystarcza. Test, który sięga też do pozostawionego kodu lokalnego, jest nadal chroniony. Dotyczy to użycia bezpośredniego oraz przez funkcje pomocnicze, stałe i fixture'y modułu albo klasę testową.
- Aby usunąć funkcję testową, najpierw usuń definicję, którą ten test bezpośrednio importuje. Kontrola porównuje definicje z Git `HEAD`. Potem usuń test przez `Edit`, `Write` lub `MultiEdit` w tej samej niezatwierdzonej zmianie.
- Usunięcie samego testu lub zmiana jego nazwy bez usunięcia testowanego kodu są odrzucane.

Wyjątek rozpoznaje `from module import symbol` oraz `import module` dla modułów i plików `__init__.py` pakietów obok testu, w głównym katalogu projektu lub w `src/`. Obejmuje funkcje i metody Pythona o nazwach `test_*`. Test jest nadal chroniony, gdy używa importu względnego, fixture'a z `conftest.py`, pytest lub wtyczki albo lokalnego pakietu, którego kontrola nie potrafi przypisać do pliku. Inne języki i złożone polecenia usuwania nie są rozpoznawane. Takie przypadki sprawdź samodzielnie, zanim wyłączysz ochronę.

Aby wyłączyć tylko ochronę przed obejściami na czas sesji Claude Code:

```bash
BETON_BYPASS_GUARD=off claude
```

`BETON_MODE=off claude` wyłącza obie kontrole. Wyłączone kontrole nie zapisują decyzji. Komentarz wyciszający błędy, zapisany w kodzie jako zwykły tekst, może wywołać fałszywy alarm. Pliki dokumentacji i danych testowych są pomijane na podstawie rozszerzenia.

## Konfiguracja

| Zmienna środowiskowa | Domyślnie | Znaczenie |
|---|---|---|
| `BETON_MODE` | `strict` | `strict` lub `off` |
| `BETON_BYPASS_GUARD` | `on` | `off` wyłącza kontrolę przed edycją |
| `BETON_LINT_TIMEOUT` | `4` | Limit czasu lintera w sekundach |
| `BETON_TC_TIMEOUT` | `5` | Limit czasu kontroli typów w sekundach |
| `BETON_TEST_TIMEOUT` | `8` | Limit czasu testów w sekundach |
| `BETON_VERIFY_TIMEOUT` | `8` | Starsza nazwa limitu testów, używana, gdy nie ma `BETON_TEST_TIMEOUT` |
| `BETON_PAYLOAD_BUDGET` | `2400` | Maksymalna długość opisu błędu w znakach. Dłuższy opis jest skracany w środku. |

Wartości domyślne pochodzą z `hooks/post-tool-verify.sh`. Całą kontrolę ogranicza też limit czasu ustawiony w Claude Code, więc samo zwiększenie powyższych limitów go nie wydłuży. Każdy niezerowy kod wyjścia narzędzia, także po przekroczeniu czasu, jest błędem, nawet bez komunikatu. Komunikat o przekroczeniu czasu podaje etap, limit w sekundach i zmienną, która go zwiększa.

Tryb można też zapisać w `$XDG_CONFIG_HOME/beton/config.json` lub `~/.config/beton/config.json` jako `{"mode":"off"}`. Poprawna wartość zmiennej środowiskowej ma pierwszeństwo.

## Odinstalowanie

Aby usunąć wtyczkę zainstalowaną w domyślnym zakresie użytkownika:

```bash
claude plugin uninstall beton@beton
claude plugin marketplace remove beton
```

Jeśli wtyczka była zainstalowana w zakresie projektu lub lokalnym, podaj ten sam `--scope`. Liczniki i stan ostatniego pliku w `~/.claude/` pozostają. Ręczną konfigurację paska stanu usuń osobno. Instalacja i odinstalowanie nie zmieniają plików źródłowych projektu.

## Osobne polecenie

Z wyszukiwania powiązanych testów Pythona można korzystać bez Claude Code. To polecenie nie instaluje wtyczki ani jej hooków, czyli skryptów, które uruchamia Claude Code. Zainstaluj pakiet z [wydania v0.3.2](https://github.com/NetBr3ak/beton/releases/tag/v0.3.2):

```sh
pip install https://github.com/NetBr3ak/beton/releases/download/v0.3.2/beton_checks-0.3.2-py3-none-any.whl
beton affected ścieżka/do/pliku.py
```

Polecenie wymaga Pythona 3.11 lub nowszego i wypisuje po jednej ścieżce testu w wierszu. Pakietu nie ma w PyPI, npm ani crates.io, więc `pip install beton-checks` nie zadziała.

Wydanie zawiera też archiwum npm, które wymaga Node.js 22.13 lub nowszego i ma w sobie wtyczkę do uruchomienia przez `claude --plugin-dir`. Zobacz [instalację, sumy kontrolne i ograniczenia](packaging/README.md#install-from-the-github-release) (po angielsku).

## Umiejętności i narzędzia

`beton-swebench` prosi Claude o znalezienie błędu, odtworzenie go, naprawę i sprawdzenie wyniku. Wtyczka dołącza treść tej instrukcji na początku każdej sesji Claude Code, chyba że [tryb](#konfiguracja) ma wartość `off`. Instrukcja kieruje modelem, ale hooki nie dowodzą, że Claude wykonał te kroki. `localize` i `repo-map` to opcjonalni agenci pomocniczy.

W lokalnym klonie możesz też uruchomić:

```bash
bash bin/repo-map . --budget 1800
python3 bin/beton-session-stats --project "$PWD"
python3 bin/beton-stats summary
```

`beton-session-stats` podaje zużycie tokenów z lokalnych logów Claude Code. To nie jest rachunek dostawcy. Udział trafień w pamięci podręcznej to liczba tokenów odczytanych z tej pamięci podzielona przez wszystkie tokeny wejściowe.

`hooks/statusline.sh` pokazuje wynik ostatniej kontroli i liczniki dzienne. Liczniki zerują się o północy czasu lokalnego, a nie po 24 godzinach. Ten opcjonalny pasek stanu trzeba skonfigurować ręcznie w ustawieniach użytkownika Claude Code, bo wtyczka tego nie robi. Jeśli masz już pasek stanu, nie nadpisuj go. [Dokumentacja paska stanu](https://code.claude.com/docs/en/statusline) opisuje, jak złożyć polecenie ze stałą ścieżką do klonu.

## Demo i testy

[Demo Flask](examples/buggy-flask/README.md) zawiera jeden celowy błąd: przyjmuje token, który wygasa w bieżącej sekundzie. To nie jest benchmark. Instrukcja (po angielsku) pokazuje, jak dodać test, który wykrywa błąd, i jak go naprawić.

Kontrole bez wywołań API uruchomisz w nowym klonie:

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install ruff mypy pytest pyyaml
bash scripts/check.sh
```

Potrzebny jest Node.js. ESLint i TypeScript włączają dodatkowe testy. CI instaluje je i uruchamia to samo polecenie. Skrypt kończy się błędem, gdy dowolna kontrola się nie powiedzie. Układ testów opisuje [CONTRIBUTING.md](CONTRIBUTING.md).

[Skrypty pomiarowe](evals/README.md) obejmują syntetyczne błędy i opcjonalne eksperymenty z API. Repozytorium nie zawiera odpowiedzi modeli ani żadnych danych o ich zmierzonej jakości. Próba bez API sprawdza tylko, czy testy wzorcowe wykrywają celowe błędy. Nie mierzy skuteczności modeli. Eksperymenty z API wymagają osobnej instalacji SDK, a dostawca pobiera za nie opłaty. CI nie wywołuje API modeli.

## Źródła i licencja

Sposób szukania błędów opiera się na pracy [Agentless (Xia i inni, 2024)](https://arxiv.org/abs/2407.01489). Hooki są zgodne z [dokumentacją Anthropic](https://code.claude.com/docs/en/hooks).

Kod, syntetyczne scenariusze i dokumentacja są na [licencji MIT](LICENSE).
