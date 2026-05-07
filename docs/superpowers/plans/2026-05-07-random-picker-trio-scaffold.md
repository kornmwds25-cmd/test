# Random-Picker-Trio Scaffold Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a clean Blazor Server / Razor Components scaffold with MudBlazor and three placeholder mini-tool components.

**Architecture:** Rename and move the existing Blazor project into `src/RandomPickerTrio`, wire MudBlazor in `Program.cs`, `_Imports.razor`, `App.razor`, and `MainLayout.razor`, then add focused placeholder components used by `Home.razor`. Keep the app intentionally simple for beginners and future branch work.

**Tech Stack:** .NET Blazor Server / Razor Components, C#, MudBlazor, Git.

---

## File Structure

- Create/overwrite: `.gitignore` — ignore .NET build outputs, IDE files, local companion state.
- Create/overwrite: `README.md` — project overview and Git workflow.
- Rename/create: `RandomPickerTrio.sln` — solution referencing the app project.
- Move/rename: `gittestapp/` to `src/RandomPickerTrio/`.
- Rename: `src/RandomPickerTrio/gittestapp.csproj` to `src/RandomPickerTrio/RandomPickerTrio.csproj`.
- Modify: `src/RandomPickerTrio/Program.cs` — register MudBlazor and correct namespaces.
- Modify: `src/RandomPickerTrio/Components/_Imports.razor` — add MudBlazor and project namespaces.
- Modify: `src/RandomPickerTrio/Components/App.razor` — add MudBlazor styles/scripts.
- Modify: `src/RandomPickerTrio/Components/Layout/MainLayout.razor` — add providers and simple layout.
- Create/overwrite: `src/RandomPickerTrio/Components/Pages/Home.razor` — responsive three-column home page.
- Create: `src/RandomPickerTrio/Components/RandomTools/CoinFlipComponent.razor` — placeholder card.
- Create: `src/RandomPickerTrio/Components/RandomTools/DiceComponent.razor` — placeholder card.
- Create: `src/RandomPickerTrio/Components/RandomTools/SchereSteinPapierComponent.razor` — placeholder card.

## Tasks

### Task 1: Restructure and project metadata

- [ ] Move `gittestapp` to `src/RandomPickerTrio`.
- [ ] Rename `gittestapp.csproj` to `RandomPickerTrio.csproj`.
- [ ] Create `RandomPickerTrio.sln` that references `src/RandomPickerTrio/RandomPickerTrio.csproj`.
- [ ] Add the MudBlazor NuGet package.
- [ ] Commit with `chore: restructure random picker trio project`.

### Task 2: Wire MudBlazor and app layout

- [ ] Update `Program.cs` with `using MudBlazor.Services;` and `builder.Services.AddMudServices();`.
- [ ] Update `_Imports.razor` with `@using MudBlazor` and RandomPickerTrio namespaces.
- [ ] Update `App.razor` with MudBlazor CSS and script references.
- [ ] Update `MainLayout.razor` with MudBlazor providers and a simple page container.
- [ ] Commit with `feat: wire mudblazor layout`.

### Task 3: Add random tool placeholder components

- [ ] Create `CoinFlipComponent.razor` as a beginner-friendly placeholder with `MudCard`, `MudText`, and `MudButton`.
- [ ] Create `DiceComponent.razor` as a beginner-friendly placeholder with `MudCard`, `MudText`, and `MudButton`.
- [ ] Create `SchereSteinPapierComponent.razor` as a beginner-friendly placeholder with `MudCard`, `MudButtonGroup`, `MudButton`, and `MudAlert`.
- [ ] Commit with `feat: add random tool placeholders`.

### Task 4: Add home page, README, and ignore rules

- [ ] Update `Home.razor` to show all three components in a responsive `MudGrid`.
- [ ] Write `.gitignore` for Blazor/.NET projects.
- [ ] Write `README.md` with team split, branch names, commands, and no-direct-main-push rule.
- [ ] Run `dotnet restore RandomPickerTrio.sln`.
- [ ] Run `dotnet build RandomPickerTrio.sln`.
- [ ] Commit with `docs: add project workflow documentation`.
