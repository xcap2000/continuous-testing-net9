# Continuous Testing .Net 9

The purpose of this exercise is to setup continuous testing on .Net 9.

## Steps to create the solution

1 - Create the global.json file:

```powershell
PS> dotnet new globaljson
```

2 - Make sure global.json have the following structure:

```json
{
  "sdk": {
    "version": "9.0.100",
    "rollForward": "minor"
  },
  "projects": [
    "src",
    "test"
  ]
}
```

3 - Create src and test folders:

```powershell
PS> New-Item -Path src -ItemType Directory
PS> New-Item -Path test -ItemType Directory
```

4 - Create solution:

```powershell
PS> dotnet new sln -n ContinuousTestingNet9
```

5 - Create console project:

```powershell
PS> New-Item -Path src\ContinuousTestingNet9 -ItemType Directory
PS> dotnet new console -n ContinuousTestingNet9 -o src/ContinuousTestingNet9
```

6 - Create the unit test project:

```powershell
PS> New-Item -Path test\ContinuousTestingNet9.Tests -ItemType Directory
PS> dotnet new xunit -n ContinuousTestingNet9.Tests -o test/ContinuousTestingNet9.Tests
```

7 - Add projects to the solution:

```powershell
PS> dotnet sln ContinuousTestingNet9.sln add src/ContinuousTestingNet9/ContinuousTestingNet9.csproj
PS> dotnet sln ContinuousTestingNet9.sln add test/ContinuousTestingNet9.Tests/ContinuousTestingNet9.Tests.csproj
```

8 - Setup the unit test:

```csharp
// UnitTest1.cs
namespace ContinuousTestingNet9.Tests;

public class UnitTest1
{
    [Fact]
    public void Test1()
    {
        Assert.True(true);
        // Assert.True(false);
    }
}
```

9 - Run the watch test:

```powershell
PS> Set-Location -Path test\ContinuousTestingNet9.Tests
PS> dotnet watch test
```

10 - Make the test fail by uncommenting line 10 and save the UnitTest1.cs file.

11 - Make the test pass by commenting line 10 and save the UnitTest1.cs file.

12 - You can comment and uncomment the line as many times you want and the "dotnet watch test" will keep rerunning the tests without any problems.