# C# Module 2 – Modern C# & .NET

Eight independent .NET 8 console projects, each with source code and a topic README.

| Folder | Topics |
|---|---|
| LINQ | Filtering, projection, sorting, aggregation, grouping, query syntax, deferred execution |
| AsyncProgramming | Task, async/await, parallel tasks, cancellation |
| ExtensionMethods | Extension methods and generic extension methods |
| DotNetPlatform | .NET runtime, CLR concepts, reflection, environment |
| NuGetAndAssemblies | NuGet package management, assemblies, reflection |
| FileHandling | Text files, JSON serialization/deserialization |
| Configuration | appsettings.json and environment-variable override |
| AIIntegration | AI abstraction, mock provider, HttpClient structure, security notes |

## Requirements
Visual Studio 2022+ and .NET 8 SDK (or newer). Check with `dotnet --version`.

## Open
Open `CSharp-Module2-Modern-CSharp-DotNet.sln` in Visual Studio. Choose a project as Startup Project and press Ctrl+F5.

## Run from terminal
```bash
dotnet run --project LINQ/LINQ.csproj
dotnet run --project AsyncProgramming/AsyncProgramming.csproj
dotnet run --project ExtensionMethods/ExtensionMethods.csproj
dotnet run --project DotNetPlatform/DotNetPlatform.csproj
dotnet run --project NuGetAndAssemblies/NuGetAndAssemblies.csproj
dotnet run --project FileHandling/FileHandling.csproj
dotnet run --project Configuration/Configuration.csproj
dotnet run --project AIIntegration/AIIntegration.csproj
```

Build all: `dotnet build CSharp-Module2-Modern-CSharp-DotNet.sln`

## Important
The projects are independent. FileHandling writes sample files under its output folder. AIIntegration uses a mock response by default, so it runs offline and needs no API key. Never commit secrets to GitHub.

## GitHub upload
Create a GitHub repository named `CSharp-Module2-Modern-CSharp-DotNet`, then run these commands from this folder:
```bash
git init
git add .
git commit -m "Add Module 2 Modern C# and .NET projects"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/CSharp-Module2-Modern-CSharp-DotNet.git
git push -u origin main
```
Replace YOUR-USERNAME with your GitHub username.
