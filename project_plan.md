# Prosjektplan: Sammenligning av Norgespris vs Spotpris for norske husholdninger


## 1. Prosjektmål

Målet med dette prosjektet er å **estimere og sammenligne historiske strømkostnader for en norsk husholdning under prismodellene "Norgespris" og "Spotpris"**, basert på tydelig definerte forutsetninger. Hensikten er å gi en *indikativ og overordnet sammenligning* som kan illustrere under hvilke betingelser den ene prismodellen kan fremstå som mer fordelaktig enn den andre.

Prosjektet er ment som et læringsprosjekt med todelt fokus:

* Dataanalyse
* Øving på strukturert prosjektplanlegging og dokumentasjon

Resultatene er ikke ment å representere nøyaktige eller faktiske strømregninger for enkeltstående husholdninger.



## 2. Prosjektomfang

### Innenfor omfanget

* Historisk sammenligning av Norgespris og Spotpris basert på **månedlige gjennomsnittspriser på strøm**. Norgespris har kun eksistert siden oktober, og omfanget av analysene er derfor begrenset i tid. 
* Kostnadsberegninger som inkluderer:

  * Energipris
  * Strømstøtte
  * Nettleie, basert på en forenklet modell
* Regionale prisområder
* Visualiseringer og en skriftlig konklusjon som oppsummerer funnene
* Leveranse i form av én Jupyter-notatbok som inneholder datainnhenting, beregninger, analyse og visualiseringer

### Utenfor omfanget

* Modellering av timebaserte strømpriser
* Time- eller atferdsbaserte forbruksmønstre
* Modellering av effekttopper for nettleie
* Sanntids- eller prognosebaserte priser
* Webapplikasjon eller interaktivt dashboard



## 3. Forutsetninger

Analysen bygger på følgende forutsetninger:

1. Strømforbruket er **jevnt fordelt over alle timer i løpet av en måned**.
2. Månedlige gjennomsnittlige spotpriser er tilstrekkelige for å representere prisnivået.
3. Husholdningsforbruket gis som forhåndsdefinerte månedlige verdier som representerer lavt, middels og høyt forbruk.
4. Nettleie beregnes ved hjelp av en forenklet modell som antar ingen effekttopper og ignorerer maksimal daglig effekt.
5. Strømstøtte beregnes i henhold til offentlig tilgjengelige regler og anvendes likt for alle scenarier.
6. Resultatene skal tolkes som **indikative estimater**, ikke eksakte faktureringsbeløp.



## 4. Datakilder

| Data                                  | Kilde                           | Kommentar                                   |
| ------------------------------------- | ------------------------------- | ------------------------------------------- |
| Historiske spotpriser                 | Fortum – historiske strømpriser | Månedlige gjennomsnitt beregnes             |
| Forbruksintervaller for husholdninger | Statistisk sentralbyrå (SSB)    | Brukes til å definere realistiske scenarier |
| Regler for nettleie                   | Elvia                           | Forenklet beregningsmodell                  |

Lenker til datakilder vil dokumenteres i prosjektets README og refereres i notatboken.




## 5. Teknisk tilnærming

* Programmeringsspråk: Python
* Analyseverktøy: Jupyter Notebook
* Datainnhenting: Webskraping av publiserte historiske priser
* Databehandling: Transformasjoner og beregninger basert på Pandas
* Visualisering: Standard Python-biblioteker for visualisering



## 6. Risikoer og begrensninger

### Identifiserte risikoer

* Endringer i nettsidenes struktur kan føre til at webskraping slutter å fungere
* Historiske data kan være ufullstendige eller inkonsistente
* Forenklede antakelser rundt nettleie kan føre til over- eller underestimering av faktiske kostnader

### Begrensninger

* Månedlige gjennomsnitt fanger ikke opp variasjoner innen døgnet
* Antakelsen om jevnt forbruk tar ikke hensyn til faktisk husholdningsatferd
* Resultatene bør ikke brukes som beslutningsgrunnlag for individuelle økonomiske valg



## 7. Leveranser

* Én Jupyter-notatbok som inneholder:

  * Datainnhenting
  * Kostnadsberegninger
  * Visualiseringer
  * Analyse og konklusjon
* En README-fil som beskriver:

  * Prosjektets hensikt
  * Forutsetninger
  * Datakilder
  * Hvordan analysen kjøres



## 8. Ferdigstillelseskriterier (Definition of Done)

Prosjektet anses som ferdigstilt når:

* Notatboken kan kjøres fra start til slutt uten feil
* Flere forbruksscenarier er evaluert
* Visualiseringene gir en tydelig sammenligning mellom Norgespris og Spotpris
* Forutsetninger og begrensninger er tydelig dokumentert
* Repositoriet er klart for offentlig deling på GitHub



## 9. Videre arbeid

Mulige utvidelser utover nåværende omfang inkluderer:

* Modellering av timebaserte priser og forbruk
* Sensitivitetsanalyse for ulike forbruksmønstre
* Mer detaljert modellering av nettleie med effekttopper
* Videreutvikling av notatboken til en gjenbrukbar datapipeline
