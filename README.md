# Suomen lääkeuudistus – lausuntoaineisto 2025

**VN/14214/2025 · STM044:00/2025 · HE 111/2025**

Avoin katsaus 96 viralliseen Lausuntopalvelun vastausriviin. Myyntikanavan täydentävä tarkistus sekä kolme rajattua lisäluokittelua. Katso tarkistus.html ja muutosloki.csv. Muut vastauskentät ovat edelleen vain täyttötilahavaintoja. Ei virallinen STM-yhteenveto eikä vertaisarvioitu tutkimus.

## Valmistelu yksityisesti ja julkaiseminen GitHub Pagesissa

1. Luo Laakepolitiikka-organisaatioon yksityinen repository nimellä `laakepolitiikka.github.io`.
2. Pura ZIP ja lataa kaikki sen **sisällä** olevat tiedostot repositoryn juureen (Add file → Upload files → Commit changes). Pidä myös piilotettu .nojekyll mukana.
3. Pidä repository yksityisenä, kunnes olet valmis julkaisemaan. Älä ota Pagesia vielä käyttöön. Voit tarkistaa sisällön paikallisesti avaamalla index.html.
4. Kun haluat julkaista, muuta repository julkiseksi (Settings → General → Danger Zone → Change visibility). Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
5. Odotettu osoite: https://laakepolitiikka.github.io/
6. Tarkista julkinen sivu ja ilmoita sitemap.xml Google Search Consoleen ja Bing Webmaster Toolsiin. Indeksointia tai tekoälyhakujen lähdevalintaa ei taata. Julkisten commitien tekijätiedot saattavat näkyä GitHubissa.

## Tiedostot

- index.html: etusivu
- analyysi.html: havainnot
- lausunnot.html: suodatettava rekisteri (staattiset HTML-rivit myös ilman JavaScriptiä)
- menetelma.html: menetelmä ja tarkistus
- lahteet.html: lähdeviitteet
- lausunnot.xlsx / lausunnot.csv / lausunnot.json: samat 96 riviä
- style.css, filter.js: paikalliset tyylit ja haku
- sitemap.xml, robots.txt, .nojekyll: staattinen julkaisu

## Aineiston alkuperä

https://www.lausuntopalvelu.fi/FI/Proposal/ShowAllProposalAnswers?proposalId=a5ca1111-1456-4519-af42-6a43ab1628a4

Excel-vienti 27.12.2026. Aiemmat 92 rivin PDF-yhteenvedot eivät ole samat kuin 96 palvelun riviä. Niiden prosentteja ei julkaista varmennettuina. Linkit osoittavat viralliseen koko lausuntokierrokseen; lähderivi on yksilöity viennin Excel-rivinumerolla. Yksityishenkilöiden nimet ja yhteyshenkilöt on jätetty pääosin pois. 

Kannan luokittelu vaatii edelleen täydentävän riippumattoman tarkistuksen. Korjauksista GitHub Issues: LP-tunniste ja alkuperäislähde. Älä sisällytä tarpeettomia henkilötietoja.

## Versio 2 (27.12.2026)

18 myyntikanavan luokkamuutosta. Lääkemääräyksen, veropohjan ja sivuapteekkivähennyksen rajatut tarkistukset. Katso tarkistus.html.

## Versio 3 (27.12.2026)

96 lausuntoriviä ryhmitelty 18 toimijaryhmään. Katso toimijaryhmat.html, ryhmäjakaumat CSV/JSON ja Excel. Aiemman version myyntikanavakantoja ei muutettu.

## Versio 4 (27.12.2026)

Lisätty apteekkiverkosto.html ja verkosto.js sekä erilliset apteekkiverkosto.csv ja apteekkiverkosto.json (96 riviä, 67 alustavaa verkostohavaintoa, lähdesolut ja perustelut). Uusi CSV on Excel-yhteensopiva; aiemman lausunnot.xlsx-tiedoston ja myyntikanavakoodauksen sisältö jätetty ennalleen. Lääkehuollon rahoitus, farmaseuttisen työn arvo ja arvioiden rajat on dokumentoitu lähteineen. Uusi sivu lisätty sivukarttaan ja valikkoon.

## Versio 5 (27.12.2026)

Lisätty eduskuntakasittely.html (HE 111/2025 vp): perustuslakivaliokunnan huomautus, valiokuntien ratkaisut, palautusäänestys ja osapuolten perustelut lähteineen. Navigaatio ja sivustokartta päivitetty. Lausuntoaineisto ja sen luokittelu säilytetty ennallaan.
