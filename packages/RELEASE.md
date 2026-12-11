# Pakke og publisere Vince Tiles-oppdateringer

Denne oppskriften ligger ved `catalog.json`. **Dagens to pakker er kandidater, ikke kundereleaser.** Eksemplet under beskriver oppdateringsformatet; ikke aktiver en katalogoppføring før akkurat den pakken er verifisert med installeren.

1. **Velg hva som skal oppdateres.** Bruk samme faste ressurs-ID som ved forrige release. Øk versjonsnummeret for ressursene du faktisk endrer. Versjonen i pakken er ikke det samme som appens v1/v2 i kundens Vince Live. Pakk gjensidig avhengige endringer, som Host og Customer History, sammen hvis de ikke kan oppdateres uavhengig.
2. **Bygg ZIP-en.** Bruk pakkeformatet installeren støtter for denne endringen. Behold forventet rotmappe, manifest, filstier og `SHA256SUMS`. Manifestet skal gjøre det tydelig hvilke ressurser og versjoner pakken endrer. Ikke ta med kundedata, nøkler, tokens eller miljøspesifikke bindinger. Behold kundens egne innstillinger, tilkoblinger og Context Manager-rader.
3. **Last opp ZIP-en først.** Legg den på en ny versjonert sti under `packages/` i dette repoet. Ikke erstatt en ZIP som allerede er publisert. Noter ZIP-committen, bytes og SHA-256: på Windows kan du bruke `(Get-Item .\pakke.zip).Length` og `Get-FileHash .\pakke.zip -Algorithm SHA256`.
4. **Kjør én relevant test i Playground.** For en oppdatering: velg pakken i installeren, bekreft at bare valgte ressurser endres, og åpne installeren på nytt. Ny versjon skal vises først etter bekreftet installasjon; pakken skal da ikke lenger tilbys. Kontroller at «Install all» bare tilbyr gjenværende tilgjengelige pakker. Bruk ikke en manuell filoverføring som bevis på at installeren virker.
5. **Oppdater katalogen sist.** Skriv korte endringsnotater per ressurs. Angi bare reelle pakkeavhengigheter; ikke bruk avhengigheter for endringer som bør ligge i samme ZIP. Sett pakken som frigitt først etter bestått test. La kandidatoppføringene stå uendret dersom de ikke er verifisert.

## Eksempel på én ny oppføring

Kun eksempel. Bytt ut ID, filsti, commit, størrelse, hash, ressursversjoner og endringsnotater med faktiske verdier før publisering.

```json
{
  "id": "example-guide-2",
  "path": "packages/example-guide-2/example.zip",
  "status": "released",
  "installable": true,
  "customerInstallVerified": true,
  "sizeBytes": 1234,
  "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "commit": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "dependencies": [],
  "resources": [
    {"id": "example-program-guide", "version": 2, "notes": "Oppdatert veiledning for et M3-program."}
  ]
}
```
