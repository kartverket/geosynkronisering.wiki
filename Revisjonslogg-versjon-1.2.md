## Nye metoder:
* GetPrecision:
  Returnerer antall desimaler, toleransen og EPSG-koden til koordinatene for gjeldende datasett
* GetDatasetVersion:
  Spør etter datasettets versjon.Gjør at abonnenten kan finne ut om den må tømme og starte på nytt.
* OrderChangelog2:
  Bestiller endringslogg for et datasett med datasetVersion. Returnerer -1 ved feil datasetVersion.
* SendReport:
  Send rapport fra abonnent til tilbyder dersom det oppstår en feil på abonnenten

## Utviklingsverktøy:
* Visual Studio 2017
* .NET Framevork 4.6.2 (for å støtte TLS 1.2)