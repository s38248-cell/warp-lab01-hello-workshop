Github Actions, previously HelloWorkshop

## Continuous Integration

Workflow `Build .NET project` jest zdefiniowany w `.github/workflows/build.yml`.
Uruchamia się po pushu na gałąź `main`, przy otwarciu lub aktualizacji Pull Requesta
skierowanego do `main` oraz ręcznie przez `workflow_dispatch` w zakładce Actions.

Job `build` działa na `ubuntu-latest` i sprawdza projekt `./GithubActions.csproj`
przy użyciu .NET SDK `10.0.x`. Wykonuje kolejno:

- Potwierdzenie gotowości runnera i pobranie repozytorium.
- Kontrolę struktury przez `scripts/check-repository.sh`: sprawdzenie, czy podano
  ścieżkę projektu, plik projektu istnieje, a `README.md` istnieje i nie jest pusty.
- Instalację SDK oraz przywrócenie zależności (`dotnet restore`).
- Budowanie projektu w konfiguracji Release (`dotnet build`).
- Publikację projektu do `./artifacts/app` (`dotnet publish`).
- Wysłanie artefaktu `app-<sha>`, gdzie `<sha>` to pełny identyfikator commita.
  Artefakt jest przechowywany przez 7 dni; brak plików powoduje błąd kroku.
- Uruchomienie projektu w konfiguracji Release (`dotnet run`).

Logi można znaleźć na GitHubie w zakładce **Actions**: wybierz uruchomienie workflow,
otwórz job **build** i rozwiń odpowiedni krok. Kontrole są też dostępne w zakładce
**Checks** Pull Requesta. Aby pobrać artefakt, otwórz stronę podsumowania
uruchomienia i w sekcji **Artifacts** wybierz `app-<sha>`. Po pobraniu rozpakuj
archiwum i sprawdź, czy zawiera pliki opublikowanej aplikacji.
