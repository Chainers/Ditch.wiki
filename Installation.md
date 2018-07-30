### Install with a Package Manager

To work with Steem  blockchain, install [Ditch.Steem:](https://www.nuget.org/packages/Ditch.Steem)
>PM> `Install-Package Ditch.Steem`

To work with Golos  blockchain, install [Ditch.Golos:](https://www.nuget.org/packages/Ditch.Golos)
>PM> `Install-Package Ditch.Golos`

To work with EOS  blockchain, install [Ditch.EOS:](https://www.nuget.org/packages/Ditch.EOS)
>PM> `Install-Package Ditch.EOS`

### Build and installation from source code

Ditch is open source library. You may download the latest version from [github](https://github.com/Chainers/Ditch.git).

Then:

Open **Ditch.sln** in Visual Studio 2017 and build it (F5) (.net core 2.0 or higher needed). 

or

open **Automation** directory and run **build_solution.cmd** (Used [dotnet build](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-build?tabs=netcore2x))

or

open [**CMD**](https://ru.wikipedia.org/wiki/Cmd.exe) and type `dotnet build *set path to Ditch*\Sources\Ditch.sln`
