# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a full NuGet package restore to ensure all dependencies are resolved correctly:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages targeting older frameworks.

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types or obsolete APIs, as these may indicate areas that need attention.

---

## 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected after migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test output carefully. Any failing tests should be investigated before proceeding, as they may indicate behavioral regressions introduced during the transformation.

---

## 4. Verify Runtime Behavior of the Web Project

Run the web application locally to confirm it starts and operates correctly:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:

- The application starts without exceptions.
- Key pages and routes load correctly.
- Any database connections (via `Bookstore.Data`) are functioning as expected.
- Authentication or session handling, if present, works correctly.

---

## 5. Validate Data Layer

If `Bookstore.Data` uses Entity Framework Core or another ORM, confirm that:

- The database connection string is correctly configured for the target environment.
- Any pending migrations are applied:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

- Data reads and writes function correctly through the application.

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Review it to ensure:

- Any environment-specific configuration values (e.g., region, account IDs, resource names) are correctly set for the target deployment environment.
- The CDK project builds and synthesizes without errors:

```bash
dotnet build app/Bookstore.Cdk/Bookstore.Cdk.csproj --configuration Release
```

---

## 7. Review Target Framework Consistency

Confirm that all projects are targeting the same or compatible .NET versions by inspecting each `.csproj` file for the `<TargetFramework>` element. Inconsistent target frameworks can cause runtime issues even when the build succeeds.

---

## 8. Check for Removed or Changed APIs

Cross-platform .NET removes certain APIs that were available in .NET Framework. Perform a review of the following areas if they are used in the project:

- `System.Web` dependencies — these are not available in .NET Core/.NET 5+.
- Windows-specific APIs (e.g., registry access, certain cryptography APIs).
- Any third-party libraries that may still target .NET Framework only.

The [.NET Upgrade Assistant compatibility analyzer](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview) can assist in identifying remaining compatibility concerns.