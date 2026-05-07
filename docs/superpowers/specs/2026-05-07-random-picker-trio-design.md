# Design: Random-Picker-Trio Grundgerüst

## Ziel

Die App `RandomPickerTrio` ist ein Blazor Server / Razor Components Projekt für die Vorlesung „Fortgeschrittene Informatik“. Sie dient als Git-Hands-On für ein 3er-Team. Die Startseite zeigt drei vorbereitete Mini-Tools nebeneinander, die später auf getrennten Feature-Branches erweitert werden.

## Gewählter Ansatz

Das vorhandene Projekt `gittestapp` wird sauber in die Zielstruktur `src/RandomPickerTrio` überführt. Projektdatei, Solution und Namespace werden auf `RandomPickerTrio` ausgerichtet.

## Architektur

- Root-Dateien: `README.md`, `.gitignore`, `RandomPickerTrio.sln`
- App-Projekt: `src/RandomPickerTrio/RandomPickerTrio.csproj`
- Razor Components unter `src/RandomPickerTrio/Components`
- Startseite: `Components/Pages/Home.razor`
- Mini-Tool-Komponenten: `Components/RandomTools/*Component.razor`
- Layout: `Components/Layout/MainLayout.razor`

## MudBlazor-Einbindung

MudBlazor wird per NuGet-Paket eingebunden. `_Imports.razor` enthält `@using MudBlazor`. `Program.cs` registriert `builder.Services.AddMudServices()`. Im Layout werden `MudThemeProvider`, `MudPopoverProvider`, `MudDialogProvider` und `MudSnackbarProvider` eingebunden.

## Startseite

`Home.razor` nutzt ein einfaches responsive MudBlazor-Grid. Auf breiten Bildschirmen stehen drei Karten nebeneinander. Auf kleinen Bildschirmen werden sie untereinander dargestellt.

## Komponenten

- `CoinFlipComponent`: Platzhalter für Person A / Branch `feat/coinflip`
- `DiceComponent`: Platzhalter für Person B / Branch `feat/dice`
- `SchereSteinPapierComponent`: Platzhalter für Person C / Branch `feat/schere-stein-papier`

Die Komponenten sind minimal lauffähig, aber nicht vollständig implementiert. Sie enthalten bewusst einfache Platzhalter-Logik und Hinweise für die spätere Erweiterung.

## Git-Workflow

Niemand pusht direkt auf `main`. Änderungen erfolgen über Feature-Branches und Pull Requests. Die README dokumentiert Clone, Branch-Erstellung, Commit, Push und Pull Request.

## Test und Verifikation

Nach der Umsetzung werden mindestens `dotnet restore` und `dotnet build RandomPickerTrio.sln` ausgeführt. Binär- und Build-Ausgaben werden durch `.gitignore` ausgeschlossen.
