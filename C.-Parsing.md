# Begreper

<dl>

<dt>Dokument ( fra latin documentum 'belærende eksempel, bevis')</dt>
<dd>
<ul>
<li>ifølge ("Dokument," n.d.) 1  skriftlig fremstilling som kan brukes til å bevitne eller fastlegge en sak, et fenomen, en fremgangsmåte ; papir  | jf. skriftstykke, aktstykke; 2  IT  elektronisk tekst som kan lagres, redigeres og gjenfinnes</li>
<li>ifølge Briet (1951) "any concrete or symbolic indication, preserved or recorded, for reconstructing or for proving a phenomenon, whether physical or mental." </li>
</ul>
</dd>

<dt>HTML or XML document (en.)</dt>
<dd>Each document has an associated encoding (an encoding), content type (a string), URL (a URL), origin (an origin), type ("xml" or "html"), and mode ("no-quirks", "quirks", or "limited-quirks") (https://dom.spec.whatwg.org/#concept-document-encoding)</dd>

<dt>Kompilator</dt>
<dd>I følge ("Kompilere," n.d.) er det et program som oversetter program fra kildekode til maskinkode</dd>

<dt>Kildekode</dt>
<dd>IT  tekst med kommandoer skrevet i et bestemt programmeringsspråk, brukt som kilde til utførelsen av et dataprogram ; koden til et dataprogram ("Kildekode," n.d,)</dd>

<dt>Parse (verb)</dt>
<dd>
<ul>
<li>1  IT  analysere et datamateriale etter bestemte kriterier, ofte for å undersøke om det overholder en bestemt syntaks
SITAT
vi lastet ned html-sider og pdf-dokumenter fra finansdepartementets nettsted. Så parset (analyserte) vi dem og la dem inn i en database  (voxpublica.no 06.10.2010)</li>
<li>2  IT, SPRÅK  datamaskinelt analysere (og annotere) språklige uttrykk (setninger, tekst) syntaktisk</li>
<li>OBS! Jeg kommer til å bruke deriverte ord som "parsing" (substantiv) og "parser" (substantiv) i konteksten av dette emne. "Parsing" vil da beskrive parse-prosessen og "parser" vil betegne et program, skrevet på et spesifikt programmeringsspråk, som implementerer alle instruksjonene, som er nødvendige for å kunne parse.</li>
</ul>
</dd>

<dt>Tegn</dt>
<dd>4  SPRÅKVITENSKAP  meningsbærende (lydlig) enhet i språk ("Tegn," n.d.)</dd>

<dt>Token (en.)</dt>
<dd>f. Semiotics, etc. A particular and individual sign, as opposed to the type of which it is an instance. Quotation: "1971   J. B. Carroll et al. Word Frequency Bk. p. xix   A type is a particular word, counted just once, regardless of how many times it occurs; a token is any of the individual occurrences of the type." ("Token," n.d.). En mulig oversettelse til norsk er "et spesielt og individuelt tegn, i motsetning til typen som det er en instans av".</dd>

</dl>

# Om parsing av HTML

## Hva en parser?
En parser er et dataprogram, som oversetter fra en representasjon av spesifikke data til en annen representasjon av de samme dataene. For eksempel, en HTML parser er et program som oversetter fra en tekst som følger HTML spesifikasjonen (syntaks osv.) til en representasjon, som kalles for "DOM-tree" (DOM - Document Object Model). Programmer som kalles for kompilatorer har også en fase som heter "parsing". En kompilator oversetter fra en kildekode til en representasjon, som kan utføres på et spesifikt platform, som består av et operativsystem (inneholder forskjellige programmer) og maskinvare arkitektur (for eksempel, x86 eller arm).

## Hvordan er en HTML parser implementert?
* "markup" "går inn" (er INNDATA) i PARSER og et "tre med noder" "kommer ut" (er UTDATA)
* Eksempel INNDATA: <!DOCTYPE html><html></html> "går inn" i PARSER og et "tre med noder" "kommer ut": 
```
DOCTYPE: html
HTML
  HEAD
  BODY
    #text: DOM
```
* "Code point" https://infra.spec.whatwg.org/#code-point

# Referanser
Dokument. (n.d.) In Det Norske Akademis Ordbok. Retrieved July 20, 2021, from https://naob.no/ordbok/dokument

HTML. (n.d.) Living Standard. Retrieved July 21, 2021, from https://html.spec.whatwg.org/multipage/

Kildekode https://naob.no/ordbok/kildekode

Kompilere. (n.d.). In Det Norske Akademis Ordbok. Retrieved July 20, 2021, from https://naob.no/ordbok/kompilere

Mogensen, T., Æ. (n.d.). Basics of Compiler Design. Anniversary edition. Retrieved July 20, 2021, from http://hjemmesider.diku.dk/~torbenm/Basics/basics_lulu2.pdf

Pike, R. (Aug 30, 2011). Lexical Parsing in Go. Retrieved July 20, 2021, from https://www.youtube.com/watch?v=HxaD_trXwRE

Token. (n.d.). In Oxford English Dictionary. Retrieved July 20, 2021, from https://www.oed.com/view/Entry/202947