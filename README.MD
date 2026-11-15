## CI/CD — GitHub Actions

Pipeline znajduje się w pliku `.github/workflows/ci-cd.yml` i składa się z dwóch jobów:

- **Test** — budowanie obrazu testowego, sprawdzenie konfiguracji Django i uruchomienie testów.
- **Build and push** — ponowne zbudowanie obrazu Docker i opublikowanie go w GHCR.

Job `build` zależy od pomyślnego zakończenia joba `test`, dzięki czemu nie jest możliwe opublikowanie obrazu, jeśli testy zakończą się błędem.

### Uruchamianie pipeline'u

Pipeline jest uruchamiany w następujących sytuacjach:

| Zdarzenie | Test | Build and push |
|---|---|---|
| Push na `master` | Tak | Tak |
| Pull Request do `master` | Tak | Nie |
| Push taga `v*` | Tak | Tak |
| Ręczne uruchomienie (`workflow_dispatch`) | Tak | Tak |

Ręczne uruchomienie jest dostępne w zakładce **Actions** repozytorium GitHub poprzez opcję **Run workflow**.

### Job — Test

Pierwszy job odpowiada za weryfikację poprawności działania aplikacji. W pierwszej kolejności następuje pobranie najnowszych zmian z repozytorium. Wykorzystano do tego predefiniowaną akcje `checkout` z repozytorium [actions](https://github.com/actions/checkout). Jest to [standard](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) wykorzystywany przy tworzeniu CI/CD na github.

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
```

W drugim kroku Docker buduje obraz aplikacji na podstawie pliku `Dockerfile` i nadaje mu lokalny tag `polls-test-image`.

```yaml
- name: Build test image
  run: docker build --tag polls-test-image .
```

Następnie uruchamiany jest tymczasowy kontener wykonujący polecenie:

```bash
python manage.py check
```

Polecenie sprawdza konfigurację projektu Django i wykrywa potencjalne problemy zgłaszane przez system kontroli Django. Do kontenera przekazywany jest przykładowy klucz `DJANGO_SECRET_KEY`, wykorzystywany wyłącznie podczas testowania.

```yaml
- name: Static code analysis
  run: docker run --rm -e DJANGO_SECRET_KEY=ci-only-not-for-production polls-test-image python manage.py check
```

Uruchamiane są testy aplikacji `polls`, zdefiniowane w `polls/tests.py`. Parametr `--verbosity 2` zapewnia bardziej szczegółowe informacje o przebiegu testów. Jeżeli sprawdzenie konfiguracji lub testy zakończą się błędem, job otrzyma status `failed`, a zależny od niego job budowania i publikacji nie zostanie uruchomiony.


```yaml
- name: Run tests
  run: docker run --rm -e DJANGO_SECRET_KEY=ci-only-not-for-production polls-test-image python manage.py test polls --verbosity 2
```


### Job — Build and push

Drugi job odpowiada za zbudowanie obrazu aplikacji i opublikowanie go w GitHub Container Registry. Job posiada następującą konfigurację:

```yaml
needs: test
if: (github.event_name == 'push' && github.ref == 'refs/heads/master') || github.event_name == 'workflow_dispatch' || (github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v'))
```

`needs: test` wymusza pomyślne zakończenie testów przed rozpoczęciem budowania. Warunek `if` ogranicza uruchomienie joba do pushy na gałąź `master`, pushy tagów z przedrostkiem `v*` oraz ręcznego uruchomienia workflow.

Obraz jest budowany ponownie, ponieważ każdy job GitHub Actions korzysta z osobnego środowiska wykonawczego. Obraz przygotowany w jobie `test` nie jest automatycznie dostępny w jobie `build`.

```yaml
- name: Build Docker image
  run: docker build --tag polls-image .
```

Do uwierzytelniania wykorzystywany jest token `GITHUB_TOKEN`, automatycznie udostępniany przez GitHub Actions [\[Źródło\]](https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions?utm_source=chatgpt.com#upgrading-a-workflow-that-accesses-a-registry-using-a-personal-access-token).

```bash
echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
```

Job posiada uprawnienia:

```yaml
permissions:
  contents: read
  packages: write
```

`packages: write` umożliwia publikowanie pakietów w GitHub Container Registry, pod warunkiem że repozytorium posiada odpowiednie uprawnienia do docelowego pakietu.

W kolejnym kroku następuje ostateczne tagowanie zbudowanego obrazu, który zostanie wypchnięty do rejestru kontenerów. Zmienna `GITHUB_REPOSITORY` zawiera nazwę właściciela i repozytorium, a składnia `,,` zamienia ją na małe litery wymagane w nazwie obrazu.

Przykładowy adres publikowanego obrazu:

```text
ghcr.io/firax666/django-tutorial:latest
```

Obraz jest publikowany z tagiem `latest`, który wskazuje ostatnią pomyślnie opublikowaną wersję.


```bash
IMAGE="ghcr.io/${GITHUB_REPOSITORY,,}:latest"
docker tag polls-image "$IMAGE"
docker push "$IMAGE"
```

## Docker

Aplikacja jest konteneryzowana przy użyciu pliku `Dockerfile`. Obraz bazowy to `python:3.6.15-slim-buster` który został dobrany tak aby odpowiadał wersji django w której została stworzona aplikacja, oraz ostatniej kompatybilnej z tą wersją django wersją python. Następnie Docker instaluje zależności z `requirements.txt` i kopiuje kod aplikacji do katalogu `/app`. Tworzony jest również katalog `/app/data`, przeznaczony do przechowywania pliku bazy danych SQLite, jeżeli odpowiednio skonfigurowano `DB_NAME`. Aplikacja uruchamiana jest jako użytkownik `django`, bez uprawnień administratora systemu. Kontener udostępnia port `8000`.

Przy uruchomieniu wykonywane jest polecenie:

```bash
python manage.py migrate --noinput && \
gunicorn mysite.wsgi:application \
  --bind 0.0.0.0:8000 \
  --workers 2 \
  --access-logfile -
```

Najpierw wykonywane są migracje bazy danych. Po ich pomyślnym zakończeniu aplikacja uruchamiana jest przez serwer Gunicorn.

## Konfiguracja aplikacji

Konfiguracja projektu została przeniesiona z wartości wpisanych bezpośrednio w `mysite/settings.py` do **zmiennych środowiskowych**. Pozwala to wykorzystywać ten sam obraz Docker w różnych środowiskach bez modyfikowania kodu źródłowego.

### Klucz bezpieczeństwa Django

Wcześniej `SECRET_KEY` znajdował się bezpośrednio w kodzie aplikacji.

Obecnie:

```python
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
if not SECRET_KEY:
    raise RuntimeError('DJANGO_SECRET_KEY environment variable must be set')
```

Klucz jest obowiązkowy i musi zostać przekazany podczas uruchamiania aplikacji. Nie należy umieszczać produkcyjnego klucza w repozytorium ani w obrazie Docker. Ponieważ poprzedni klucz był zapisany w kodzie, należy wygenerować nowy. Usunięcie go z bieżącej wersji pliku nie usuwa go z historii Git.

### Debug i dozwolone hosty

Tryb debugowania jest domyślnie wyłączony:

```python
DEBUG = os.environ.get('DJANGO_DEBUG', 'False').strip().lower() == 'true'
```

Można go włączyć przez ustawienie:

```dotenv
DJANGO_DEBUG=True
```

Lista dozwolonych hostów również jest konfigurowana poprzez zmienną środowiskową:

```dotenv
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
```

W środowisku docelowym należy podać rzeczywiste nazwy domen lub adresy IP, pod którymi aplikacja będzie dostępna.

### Konfiguracja bazy danych

Konfiguracja połączenia z bazą została przeniesiona do zmiennych środowiskowych.

| Zmienna | Opis |
|---|---|
| `DB_ENGINE` | Silnik bazy danych |
| `DB_NAME` | Nazwa bazy lub ścieżka do pliku SQLite |
| `DB_USER` | Użytkownik bazy danych |
| `DB_PASSWORD` | Hasło użytkownika |
| `DB_HOST` | Adres serwera bazy |
| `DB_PORT` | Port serwera bazy |

Domyślnie aplikacja nadal korzysta z SQLite. Możliwe jest skonfigurowanie zewnętrznej bazy danych, jednak może to wymagać zainstalowania dodatkowego sterownika zgodnego z używaną wersją Pythona i Django.

### Język i strefa czasowa

Ustawienia języka i strefy czasowej również zostały przeniesione do zmiennych środowiskowych:

```python
LANGUAGE_CODE = os.environ.get('DJANGO_LANGUAGE_CODE', 'en-us')

TIME_ZONE = os.environ.get('DJANGO_TIME_ZONE', 'America/Sao_Paulo')
```

Domyślne wartości pozostają zgodne z oryginalną konfiguracją aplikacji.

## Lokalne uruchomienie

### Przygotowanie konfiguracji

Należy utworzyć plik `.env` zawierający konfigurację aplikacji. Można wykorzystać przygotowany plik `.env.example` jako wzór.

Przykładowa konfiguracja:

```dotenv
DJANGO_SECRET_KEY=replace-with-generated-secret
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_LANGUAGE_CODE=en-us
DJANGO_TIME_ZONE=America/Sao_Paulo

DB_ENGINE=django.db.backends.sqlite3
DB_NAME=/app/data/db.sqlite3
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=
```

Wartość `DJANGO_SECRET_KEY` należy zastąpić bezpiecznie wygenerowanym kluczem. Plik `.env` nie powinien być dodawany do repozytorium.

### Budowanie obrazu

```bash
docker build --tag polls:latest .
```

### Sprawdzenie konfiguracji Django

```bash
docker run --rm --env-file .env polls:latest python manage.py check
```

### Uruchomienie testów

```bash
docker run --rm --env-file .env polls:latest python manage.py test polls --verbosity 2
```

### Uruchomienie aplikacji

Najpierw tworzymy wolumen przechowujący bazę SQLite:

```bash
docker volume create django-polls-data
```

Następnie uruchamiamy kontener z podmontowanym wolumenem:

```bash
docker run --rm -p 8000:8000 \
  --env-file .env \
  -v django-polls-data:/app/data \
  polls:latest
```

Lub montujemy baze sqlite bezpośrednio w naszym systemie plików:

```bash
docker run --rm -p 8000:8000 \
  --env-file .env \
  -v /home/example/polls-app/data:/app/data \
  polls:latest
```

Aplikacja będzie dostępna pod adresem:

http://localhost:8000/polls/

Podmontowanie wolumenu/katalogu w lokalnym systemie plików zapewnia zachowanie pliku bazy SQLite pomiędzy kolejnymi uruchomieniami kontenera, pod warunkiem że `DB_NAME` wskazuje ścieżkę `/app/data/db.sqlite3`.
