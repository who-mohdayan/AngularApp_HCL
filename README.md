# AngularApp1

A basic Angular and ASP.NET Core application. The Angular client displays weather forecasts returned by an ASP.NET Core API.

## Technologies

- Angular 22
- ASP.NET Core 10
- TypeScript
- .NET CLI and npm

## Prerequisites

- .NET 10 SDK
- Node.js and npm

## Run the application

From the repository root, start the server project:

```powershell
dotnet run --project AngularApp1.Server
```

The ASP.NET Core server uses the SPA proxy to start the Angular development server. Open the application at `https://localhost:7171`.

To run the Angular client separately:

```powershell
cd angularapp1.client
npm install
npm start
```

The client runs at `https://localhost:4200` and proxies `/weatherforecast` requests to the ASP.NET Core server.

## Build

Build the Angular client:

```powershell
cd angularapp1.client
npm run build
```

Build the server and solution:

```powershell
dotnet build AngularApp1.sln
```

## Tests

Run the Angular unit tests:

```powershell
cd angularapp1.client
npm test
```

## Project structure

- `angularapp1.client/` - Angular client application
- `AngularApp1.Server/` - ASP.NET Core API and SPA host
- `AngularApp1.sln` - Visual Studio solution
