# Random-Picker-Trio

Eine Blazor Server / Razor Components App mit MudBlazor für das Git-Hands-On in der Vorlesung **Fortgeschrittene Informatik**.

Die Startseite zeigt drei vorbereitete Mini-Tools. Die Komponenten sind absichtlich nur Platzhalter, damit jede Person auf einem eigenen Branch weiterarbeiten kann.

## Team-Aufteilung

| Person | Komponente | Branch |
| --- | --- | --- |
| Person A | `CoinFlipComponent` | `feat/coinflip` |
| Person B | `DiceComponent` | `feat/dice` |
| Person C | `SchereSteinPapierComponent` | `feat/schere-stein-papier` |

## Projektstruktur

```text
my-repo/
├── README.md
├── .gitignore
├── RandomPickerTrio.sln
└── src/
    └── RandomPickerTrio/
        ├── Program.cs
        ├── RandomPickerTrio.csproj
        ├── Components/
        │   ├── Pages/
        │   │   └── Home.razor
        │   ├── RandomTools/
        │   │   ├── CoinFlipComponent.razor
        │   │   ├── DiceComponent.razor
        │   │   └── SchereSteinPapierComponent.razor
        │   └── Layout/
        │       └── MainLayout.razor
        └── Components/_Imports.razor
```

## App lokal starten

```bash
dotnet restore RandomPickerTrio.sln
dotnet run --project src/RandomPickerTrio/RandomPickerTrio.csproj
```

## Git-Workflow

Wichtig: **Niemand pusht direkt auf `main`.**

Alle arbeiten auf eigenen Feature-Branches. Danach wird ein Pull Request erstellt.

### Repository klonen

```bash
git clone <repository-url>
cd <repository-name>
```

### Aktuellen Stand holen

```bash
git checkout main
git pull origin main
```

### Branch erstellen

Person A:

```bash
git checkout -b feat/coinflip
```

Person B:

```bash
git checkout -b feat/dice
```

Person C:

```bash
git checkout -b feat/schere-stein-papier
```

### Änderungen committen

```bash
git status
git add .
git commit -m "feat: implementiere meine komponente"
```

### Branch pushen

```bash
git push -u origin <branch-name>
```

Beispiele:

```bash
git push -u origin feat/coinflip
git push -u origin feat/dice
git push -u origin feat/schere-stein-papier
```

### Pull Request erstellen

1. Auf GitHub/GitLab/Bitbucket den eigenen Branch öffnen.
2. Pull Request von `feat/...` nach `main` erstellen.
3. Kurz beschreiben, was geändert wurde.
4. Eine andere Person reviewt den Pull Request.
5. Erst nach Review wird gemergt.

## Hinweise für die Zusammenarbeit

- Vor Arbeitsbeginn immer `main` aktualisieren.
- Häufig kleine Commits machen.
- Keine Dateien aus `bin/` oder `obj/` committen.
- Bei Konflikten ruhig bleiben: Dateien öffnen, Konfliktstellen prüfen, gemeinsam entscheiden.
