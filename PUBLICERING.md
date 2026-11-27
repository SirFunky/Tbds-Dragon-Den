# Publicering av TBD's Dragon Den

## Kanoniska webbadresser

Packa upp `uppdatering-kanoniska-adresser.zip` i domänens webbrot hos Inleed.
Ta med den dolda filen `.htaccess`, som skickar direkta anrop till
`/index.html` vidare till startsidan med HTTP 301. Om webbhotellet redan
har en `.htaccess` i webbroten, lägg till reglerna i den befintliga filen.

Öppna domänens inställningar i DirectAdmin. Aktivera **Force SSL with https
redirect** och välj **non-www** under **Force Redirect**. Kontrollera sedan
att `http://tbddragonden.com/<sida>` och
`https://www.tbddragonden.com/<sida>` leder till samma sökväg över HTTPS
utan `www`. Kontrollera även att `/index.html?test=1` leder till `/?test=1`
och att äldre adresser till Eldritch Shadows fortfarande omdirigeras.

## Eldritch Shadows — version 1.0

Introduktionskampanjen använder nu `eldritch-shadows/adventures/Into_the_Fog_v1.0.pdf`, den engelska spelledarutgåvan v1.0 (50 sidor). Sidans nedladdningslänk och versionsmärkning är uppdaterade. Båda äldre DOCX-adresser omdirigeras till PDF-filen. ZIP-paketet innehåller hela den nya kampanj-PDF:en och båda befintliga regelboks-PDF:erna, verifierade mot originalfilerna. De gamla DOCX-filerna behålls lokalt men används inte i den aktuella nedladdningen. Ladda även upp `eldritch-shadows/adventures/.htaccess` för omdirigeringen från den tidigare rena DOCX-adressen.

Packa upp `uppdatering-eldritch-shadows-1.0.zip` och ladda upp innehållet till webbplatsens rot. Behåll mappstrukturen och ersätt motsvarande filer. Sidans nya adress är `https://tbddragonden.com/eldritch-shadows/`. Hela spelsektionen, karaktärssidor, formulär och nedladdningar ligger under `eldritch-shadows/`; regelboken heter nu `eldritch-shadows/rulebook.pdf` och är exakt den senast tillhandahållna PDF-filen. Startsidan och kontaktsidan länkar till den nya adressen. Sidan visar version 1.0 och har uppdaterade regelöversikter, initiativ, hotkategorier och läshänvisningar. Samma filer finns i `publicering/`.

Paketet innehåller även omdirigeringssidor och den dolda filen `Eldritch shadows/.htaccess`. Ladda upp även den dolda filen för permanenta 301-omdirigeringar på Apache/LiteSpeed. HTML-sidorna har en reservlösning som fungerar utan serverkonfiguration och behåller frågeparametrar och avsnittslänkar. De gamla adresserna ska inte längre användas i navigeringen. Karaktärernas och frågeformulärets befintliga webbläsarsparning behålls på samma domän.

Kör `prepare-eldritch-shadows.py --package` för att kontrollera sökvägar och omdirigeringar, förnya PDF-länkarnas cacheparameter samt uppdatera publiceringskopiorna och ZIP-filen. Redigera fortsättningsvis de aktuella webbsidorna i `eldritch-shadows/`. Äldre källmaterial och delade logotypfiler i `Eldritch shadows/` behålls. Den senaste PDF-filen visar nu v1.0 även inne i dokumentet. Regelbokens 151 sidor, regeltext och sidreferenser är oförändrade.

Den tillhandahållna regelboken ska ligga kvar som `Eldritch shadows/EldritchShadows.pdf`. Packageraren kopierar automatiskt den filen till `eldritch-shadows/rulebook.pdf`. ZIP-filen innehåller båda sökvägarna, och båda posterna kontrolleras mot exakt samma källbytes. Originalposten får inte utelämnas vid framtida uppdateringar.

Lokala länkar, ankare, filnamnens skiftläge, PDF-sidantal, publiceringskopior och ZIP-innehåll är kontrollerade. Karaktärs-PDF:ernas 15 sidor har renderats och granskats. Webbläsarförhandsvisningen fick anslutningstimeout; sidlayouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.

## Eldritch Shadows — GDA Questionnaire

Packa upp `uppdatering-eldritch-shadows-questionnaire.zip` och ladda upp innehållet till domänens webbrot hos Inleed. Behåll mappstrukturen och ersätt motsvarande filer. Detta är en uppdatering av den befintliga webbplatsen: ZIP-filen innehåller den uppdaterade Eldritch Shadows-sidan, frågeformulärets HTML/CSS/JavaScript, gemensam sidhuvudsstilmall och logotyp (sex filer). Alla 21 frågor ingår med expanderande detaljfält, flervalsfrågor, dynamisk fråga 16, lokal webbläsarsparning, textsvarsnedladdning och utskrift. Inga svar skickas till en server. Samma filer finns i `publicering/`. Beteende, lokala länkar, ankare, filnamn, publiceringskopior och ZIP-innehåll är kontrollerade. Webbläsarförhandsvisningen kunde inte ansluta; layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.

Efter uppladdning: öppna Eldritch Shadows och klicka på GDA Questionnaire. Kontrollera att frågeformuläret öppnas och att valen i fråga 15 uppdaterar fråga 16.

## Slay the Gray — T’au Battlesuit Team

Packa upp senaste `uppdatering-slay-the-gray-photos.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Tolv ytterligare originalbilder finns i ett eget bildspel, T’au Battlesuit Team, med samlingsbilder och flera vinklar av stridsdräkterna. Alla tidigare bilder finns kvar och ingår också i ZIP-filen tillsammans med sidans stilmallar och logotyp. Arbetsfiler och `publicering/` är uppdaterade. Lokala länkar, bildmått, originalkopior, publiceringskopior och ZIP-innehåll är kontrollerade. Layouten är inte visuellt verifierad i webbläsare. Inga filer har laddats upp till Inleed.


## Gunpla

Packa upp `uppdatering-gunpla.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Paketet innehåller nya `gunpla.html`, uppdaterad `miniatures.html` med länk till sidan, gemensamma stilmallar och logotyp samt mappen `gunpla/`. Alla fem bifogade originalbilder finns med tillsammans med fem optimerade webbilder, CSS och galleriskript. Klicka för förstoring; knappar eller piltangenter bläddrar och Escape stänger. Samma webbfiler finns i `publicering/`. Webbplatsens 703 nåbara filer, lokala länkar, originalkopior, JavaScript-syntax, publiceringskopior och ZIP-innehåll är kontrollerade. Webbläsarförhandsvisningen fick anslutningstimeout; layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.

## Slay the Gray — T’au och Necron Warriors

Packa upp `uppdatering-slay-the-gray-photos.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Alla tolv nya originalbilder finns i tre separata bildspel: T’au Battlesuit & Drones, T’au Heavy Battlesuit och Necron Warriors — Purple & Blue. Sidan använder befintliga knappar och piltangenter för bläddring; bilderna länkar till originalen. Paketet innehåller hela sidans bildsamling, inklusive tidigare Necron Overlord, samt sidans stilmallar och logotyp. Arbetsfiler och `publicering/` är uppdaterade. Lokala länkar, bildmått, originalkopior, publiceringskopior och ZIP-innehåll är kontrollerade. Layouten är inte visuellt verifierad i webbläsare. Inga filer har laddats upp till Inleed.


## Iron Stars

Packa upp `uppdatering-iron-stars.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Paketet innehåller den nya sidan `iron-stars.html`, uppdaterade `index.html` och `miniatures.html` med länkar till sidan, gemensamma stilmallar och logotyp samt mappen `iron-stars/`. Alla femton bifogade originalbilder finns med tillsammans med optimerade webbilder, CSS och galleriskript. Galleriet innehåller nu femton bilder, inklusive de fyra senaste vyerna av mechsamlingen och terrängen med flod, bro och klippformationer. Klicka för förstoring; knappar eller piltangenter bläddrar och Escape stänger. Samma webbfiler finns i `publicering/`. Lokala länkar, originalkopior, JavaScript-syntax, publiceringskopior och ZIP-innehåll är kontrollerade. Lokal webbläsarförhandsvisning blockerades av socketbehörigheter och anslutningstimeout; layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.

## Robotech Minitech

Packa upp `uppdatering-robotech-minitech.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Paketet innehåller den uppdaterade sidan `robotech-minitech.html`, `miniatures.html`, gemensamma stilmallar och logotyp, samt alla 25 originalbilder och 25 optimerade webbilder i `robotech-minitech/`. De tidigare 13 bilderna finns kvar. Tolv nya bilder av den röda, vita och blå miniatyren har en egen sektion med länk från sidans inledning. Alla bilder kan förstoras och bläddras med knappar eller piltangenter; Escape stänger. Samma filer finns i `publicering/`. Lokala länkar, de tolv nya originalkopiorna, JavaScript-syntax, publiceringskopior och ZIP-innehåll är kontrollerade. Layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.


## Necron Overlord — Slay the Gray

Packa upp `uppdatering-necron-overlord.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Paketet innehåller uppdaterad `slay-the-gray.html` och fyra bifogade originalbilder i `slay-the-gray/`. Necron Overlord har ett eget bildspel direkt efter Necrons, med bildtexter och länkar till originalbilderna. Samma filer finns i `publicering/`. Lokala länkar, filnamnens stora och små bokstäver, originalkopior och ZIP-innehåll är kontrollerade. Inga filer har laddats upp till Inleed.


## Self-made Terrain — Warhammer 40K

Packa upp `uppdatering-self-made-terrain.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Den nya sidan `self-made-terrain.html` länkas från `warhammer-40k.html` och innehåller alla sex bifogade originalbilder med förstoring och bläddring. Samma webbfiler finns i `publicering/`. Inga filer har laddats upp till Inleed.


## Warbands — tabletop photographs

Packa upp `uppdatering-warband-foton.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Tre bifogade originalbilder visas under warbandlänkarna på `age-of-sigmar.html`, i ett responsivt galleri med förstoring och bläddring. Samma filer finns i `publicering/`. Inga filer har laddats upp till Inleed.

## Drepur’s Wraithcreepers — Warhammer Underworlds

Separat privat Sites-version publicerad: https://drepurs-wraithcreepers-dragon-den.tbd83.chatgpt.site

Packa upp `uppdatering-drepurs-wraithcreepers.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappen `drepurs-wraithcreepers/`. Paketet innehåller den separata warbandsidan, uppdaterad `age-of-sigmar.html`, CSS, galleriskript, alla 18 originalbilder från blogginlägget den 29 september 2024 samt optimerade webbilder. Sidan visar Viceroy Drepur, The Patrician, Sir Haqfel och Grodrig the Lance med fyra vinklar vardera, plus två samlingsbilder. Bilder kan förstoras och bläddras med knappar eller piltangenter; Escape stänger visningen. Lokala filer, länkar, ankare, JavaScript-syntax och ZIP-innehåll är kontrollerade. Lokal webbläsarförhandsvisning kunde inte ansluta; layouten är inte visuellt verifierad. Samma webbfiler finns i `publicering/`. Inga filer har laddats upp till Inleed.

## Age of Sigmar warbands — Stormcast Eternals

Packa upp `uppdatering-age-of-sigmar.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappen `stormcast-eternals/`. Paketet innehåller warbandöversikten `age-of-sigmar.html`, den separata sidan `stormcast-eternals.html`, `age-of-sigmar.css`, galleriskriptet, alla 19 originalbilder samt `miniatures.html` med en länk till Age of Sigmar. Samma filer finns i `publicering/`. Stormcast-sidan presenterar Death Knight-inspirationen från World of Warcraft och grupperar bilderna i sex warbandvyer och tretton närbilder. Bilder kan förstoras och bläddras med knappar eller piltangenter; Escape stänger visningen. Inga färgrecept eller spelvärden har hittats på. Alla länkar, ankare, originalkopior och ZIP-innehåll är kontrollerade. Lokal webbläsarförhandsvisning fick timeout och är inte visuellt verifierad. Inga filer har laddats upp till Inleed. Den separata privata Sites-versionen finns förberedd i `sigmar-warbands-site/`, men publiceringen är blockerad av automatisk godkännandegranskning och väntar på användarens uttryckliga godkännande att överföra bilder och sidor till Sites.

## Return to Kappa-9 — The Rematch

Packa upp `uppdatering-return-to-kappa-9.zip` och ladda upp innehållet till webbroten hos Inleed. Paketet innehåller den separata sidan `return-to-kappa-9.html`, bild- och stilmappen `return-to-kappa-9/`, samt uppdaterade `kill-team.html` och `shadows-over-kappa-9.html` med länkar till returen. Den återfunna Facebook-tråden fastställer uppdraget Awaken the Data Spirits, Matched Play, bildgrupper för slutet av runda 1–4 och resultatet 18–8 till Necrons. Alla 18 tidigare bilder samt två återfunna MVP-original finns med. T’au hade Recon/Infiltration; Necrons hade Security. Debriefen återger spelarens kommentar om för aggressivt spel efter runda två. Enskilda attacker och poäng per runda är inte påhittade. Första rapportens 10–10-resultat är oförändrat. Samma filer finns i `publicering/`. Inga filer har laddats upp till Inleed.

## The Nachmund Incident — Shadows over Kappa-9

Packa upp `uppdatering-shadows-over-kappa-9.zip` och ladda upp innehållet till webbroten hos Inleed. Paketet innehåller `kill-team.html`, `shadows-over-kappa-9.html` och mappen `shadows-over-kappa-9/`. Samma filer finns i `publicering/`. Rapporten kombinerar kampanjramen från chatten **Identify Adopted Daughter** med spelrapporten **My first kill team game!**, publicerad 1 augusti 2024 på tbdskillteambattlereports.wordpress.com. Alla fyra turning points, utrustning, MVP:er och det dokumenterade resultatet **10–10, oavgjort** finns med. Bilderna är placerade enligt originalrapportens turning points. Bilderna 4 och 16 behålls separat; endast den bekräftade dubbletten 6 utelämnas. Debriefen beskriver originalrapportens regelmiss med Implacable March utan att räkna om slutpoängen. Den äldre rapporten **Shadows over Nachmund** behålls. Inga filer har laddats upp till Inleed.

## Shadows over Nachmund

Packa upp `uppdatering-shadows-over-nachmund.zip` och ladda upp `kill-team.html`, `shadows-over-nachmund.html` och mappen `shadows-over-nachmund/` till webbroten hos Inleed. Behåll mappstrukturen. Samma filer finns i `publicering/`. Den nya sidan länkas från Kill Teams sektion **Battle reports** och har en länk tillbaka. Sidan innehåller en omskriven narrativ stridsrapport: Aster Vale och The Veiled Hand försvarar en plasmageneratoranläggning mot Vasarius Biolex fjorton Hormagaunts, VB–PG–01 till VB–PG–14. Alla 17 bilder finns med; stridsbilderna följer berättelsen och extravyer samt terrängbilder ligger i utfällbara avsnitt. Trupplistor finns också i utfällbara avsnitt. Slutresultat: Sisters of Silence 10 – Tyranids 4, seger för systrarna. Inga namngivna dödsfall har lagts till. Inga filer har laddats upp till Inleed.

Den färdiga webbplatsen finns i **publicering/**.

Ladda upp **innehållet** i den mappen till domänens webbrot hos Inleed. Filen `index.html` ska ligga direkt i webbroten, med `contact.html`, `style.css` och mappen `Eldritch shadows` bredvid sig. Behåll mappstrukturen och filnamnens stora och små bokstäver.

Publiceringsmappen innehåller de sidor, bilder, stilmallar, skript och nedladdningar som länkas från webbplatsen. Arkivmappar, temporära filer, byggskript och källdata för generering av rollpersoner ingår inte. Regel-PDF:en är oförändrad.

Efter uppladdning: kontrollera startsidan, Eldritch Shadows, kontaktformuläret, de fem rollpersonerna och nedladdningarna via domänens HTTPS-adress. Kontaktformuläret öppnar besökarens e-postprogram.

Om-sidan finns i `about.html`. Devlog-länkarna är borttagna. Startsidan har fortfarande platshållarlänkar för projekt utan egna sidor.

## BattleTech

Packa upp `uppdatering-battletech.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappen `battletech/`. Paketet innehåller den nya sidan `battletech.html`, uppdaterad `miniatures.html` med en länk till sidan, gemensamma stilmallar och logotyp samt åtta originalbilder, åtta optimerade webbilder, CSS och galleriskript. Bilderna är grupperade i fyra färdiga vyer och fyra bilder från målningsprocessen. Klicka för förstoring; piltangenter eller knappar bläddrar och Escape stänger. Samma filer finns i `publicering/`. Lokala länkar, originalkopior, skriptsyntax och ZIP-innehåll är kontrollerade. Webbläsarförhandsvisningen fick timeout; layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.

## När webbplatsen ändras

Gör ändringarna i arbetsfilerna utanför publiceringsmappen. Skapa sedan en ny publiceringsmapp med `prepare-publication.py`. Skriptet kräver att den gamla publiceringsmappen är tom eller har flyttats undan, så att gamla filer inte följer med av misstag. Använd en Python 3-installation för att köra skriptet; det kräver inga externa paket.

Inga filer har laddats upp till webbhotellet av detta skript.

## Guilds And Dragons

Packa upp `uppdatering-guilds-and-dragons.zip` och ladda upp `index.html`,
`guilds-and-dragons.html` och mappen `guilds-and-dragons/` till webbroten hos
Inleed. Samma webbfiler finns i `publicering/`. Den nya sidan länkas från
startsidan och har två poster: **A Dragon Among Mortals** och
**The Dragon’s Hearth**. Båda manus finns nu som PDF med läs- och nedladdningslänkar.
Instruktioner för att lägga till dem finns i
`guilds-and-dragons/ADDING-NOVELLAS.md`. Inga filer har laddats upp till Inleed.

## Musik på startsidan

Startsidan har ett framhävt musikkort som länkar till `music.html`. Där finns TheBlueDragons sex plattformar och en separat sektion för TBD83 på SoundCloud. Sidan ligger lokalt på webbplatsen och kräver ingen inloggning via Sites.

För denna uppdatering: packa upp `uppdatering-musik.zip` och ladda upp `index.html`, `music.html` och `music-card.css` till webbroten hos Inleed. Samma filer är uppdaterade i `publicering/`. Kontrollera musikkortets båda länkar efter uppladdning.


## Celestial Will: A Second Chance

Packa upp `uppdatering-celestial-will.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappen `celestial-will/`. Uppdateringen innehåller sidan, `celestial-will.css`, PDF-filen och framsidesbilden. Samma filer finns i `publicering/`. Sidan har fått ett rymdblått och silverfärgat tema från framsidan, PDF-nedladdning och kapitellänkar. Novelltexten är oförändrad. Inga filer har laddats upp till Inleed.
## The Expatriated Lily’s

Packa upp `uppdatering-expatriated-lilys.zip` och ladda upp innehållet till webbroten hos Inleed. Paketet innehåller `kill-team.html`, `expatriated-lilys.html` och mappen `expatriated-lilys/`. Behåll mappstrukturen. Samma filer finns i `publicering/`. Sidan är länkad från Kill Team och presenterar tio Battle Sisters samt deras Cherub från artikeln på TBD’s Hobby Corner, publicerad 14 augusti 2024. Alla 47 originalbilder finns med, tillsammans med optimerade webbilder. Extra vinklar ligger i utfällbara gallerier; bilderna länkar till originalen. Alla lokala sökvägar, filnamn och rosterlänkar är kontrollerade. Webbläsarförhandsvisningen kunde inte verifieras eftersom den lokala anslutningen fick timeout. Inga filer har laddats upp till Inleed.

## Deadwalker Zombies — Horror-Themed Kill Team

Packa upp `uppdatering-deadwalker-zombies.zip` och ladda upp innehållet till webbroten hos Inleed. Paketet innehåller `kill-team.html`, `deadwalker-zombies.html` och mappen `deadwalker-zombies/`. Behåll mappstrukturen. Samma filer finns i `publicering/`. Sidan följer webbplatsens befintliga utseende och länkas från Kill Team. Alla 38 bilder från originalinlägget finns med, med nio namngivna grupper, utfällbara extravyer och länkar till originalbilderna. Webbversionerna är högst 1600 pixlar breda. Introduktionen och målningsbeskrivningen är språkligt putsade på engelska. Lokala länkar, bildfiler, sektionslänkar, filnamnens stora och små bokstäver samt ZIP-innehållet är kontrollerade. Browserförhandsvisningen kunde inte ansluta till den lokala servern; layouten är inte visuellt verifierad i webbläsare. Inga filer har laddats upp till Inleed.

## Gundam Assemble

Packa upp `uppdatering-gundam-assemble.zip` och ladda upp innehållet till webbroten hos Inleed. Behåll mappstrukturen. Paketet innehåller nya `gundam-assemble.html`, uppdaterad `miniatures.html` med länk till sidan, gemensamma stilmallar och logotyp samt mappen `gundam-assemble/`. Alla 16 bifogade originalbilder finns med tillsammans med 16 optimerade webbilder, CSS och galleriskript. Bilderna visas i fyra färdiga vyer med gräsbas och tolv bilder från målningen. Klicka för förstoring; knappar eller piltangenter bläddrar och Escape stänger. Samma webbfiler finns i `publicering/`. Webbplatsens 611 nåbara filer, länkar, ankare, filnamnens skiftläge, originalkopior, JavaScript-syntax och ZIP-innehåll är kontrollerade. Lokal webbläsarförhandsvisning blockerades av socketbehörigheter; layouten är inte visuellt verifierad. Inga filer har laddats upp till Inleed.
