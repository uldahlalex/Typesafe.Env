# Typesafe.Env

Generates a typed `Env` class from your `.env` file. Use `env.PGHOST` instead of `configuration["PGHOST"]`, and a
removed or renamed key breaks the build.

## Setup

### 1. Add this repository as a git submodule

From the root of your repository:

```bash
git submodule add https://github.com/uldahlalex/Typesafe.Env external/Typesafe.Env
```

The generator is built from this source as part of your build, so there is nothing to download or install.

### 2. Add a `.env` next to your `.csproj`

```bash
PGHOST=localhost
PGPORT=5432
```

### 3. Reference it from your `.csproj`

```bash
dotnet add package DotNetEnv
```

Then add this inside `<Project>`, with the path from your `.csproj` to the submodule:

```xml
<Import Project="../external/Typesafe.Env/build/Typesafe.Env.targets" />
```

### 4. Use it in `Program.cs`

```csharp
DotNetEnv.Env.NoClobber().TraversePath().Load();

var builder = WebApplication.CreateBuilder(args);
var env = new Env(builder.Configuration); // throws at startup if a value is missing
builder.Services.AddSingleton(env);

var app = builder.Build();
app.MapGet("/", (Env env) => $"{env.PGHOST}:{env.PGPORT}");
app.Run();
```

Don't add `using DotNetEnv;`. It also has a class named `Env`, which clashes with the generated one.

### 5. Run

```bash
dotnet run
```

## Types

| `.env` | Property |
|---|---|
| `PGPORT=5432` | `int PGPORT` |
| `PGHOST=localhost` | `string PGHOST` |
| `SENTRY_DSN=` | `string? SENTRY_DSN` (optional) |
| `Jwt__Secret=abc` | `string Jwt__Secret` (configuration key `Jwt:Secret`) |

Real environment variables override `.env`, so set production values as environment variables. The `.env` must exist
wherever the app is built, including CI and Docker.

## Versions

Your repository records the exact commit of the submodule, so every build uses the generator version you committed.

| To | Run |
|---|---|
| Update to the latest commit | `git submodule update --remote external/Typesafe.Env` |
| Pin a tag or commit | `git -C external/Typesafe.Env checkout v1.1` (or a commit hash) |
| Follow another branch | `git submodule set-branch -b dev external/Typesafe.Env`, then update |

Then commit the submodule change in your repository.

Clones and CI need the submodule too: `git clone --recurse-submodules`, or `git submodule update --init` in an
existing clone (in GitHub Actions: `actions/checkout` with `submodules: true`). A Docker build must copy the
`external/` folder along with the project.

Versions are git tags (`git tag v1.1 && git push --tags`); there is no release step.
