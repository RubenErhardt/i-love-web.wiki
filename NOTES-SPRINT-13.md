
## Wat heb ik vandaag gedaan?
Vandaag was er een introdag, hebben gekeken naar campus. Teams zijn gemaakt en hebben een teamcanvas gemaakt. Communicatie via discord. Sveltekit is geintroduceerd. Beetje gekeken hoe alles werkt. 

## Huiswerk Hoe omarm je nieuwe tools of frameworks? 
- https://learn.svelte.dev/tutorial/welcome-to-svelte
Doe onderzoek naar de mogelijke oplossing, neem bronnen en inzichten op in de issue
- [SvelteKit @ kit.svelte.dev](https://kit.svelte.dev/)
- [Interactive tutorial @ learn.svelte.dev](https://learn.svelte.dev/tutorial/welcome-to-svelte)
- [Docs @ kit.svelte.dev](https://kit.svelte.dev/docs/introduction)
- [Svelte getting started @ MDN](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Svelte_getting_started)
- [Getting Started with Directus and SvelteKit @ docs.directus.io](https://docs.directus.io/blog/getting-started-directus-sveltekit.html)

# 03-09-2024
## Wat heb ik vandaag gedaan?
Vandaag heb ik een call gehad in discord om 12 uur met mijn team, hier bespraken we wat onze plan van aanpak was en wat we moesten doen. Ik heb vandaag ideeen gehad en geschetst, simpele schetsen met hele minimale breakdown. Dit kan later nog concreter als we een concreet idee hebben. Verder ben ik gegaan met het begrijpen van sveltekit en de tutorial.

### Voorbeelden 
![Screenshot 2024-09-03 203408](https://github.com/user-attachments/assets/9ace5b30-6808-47c5-be70-604f18f5951a)
![Screenshot 2024-09-03 203349](https://github.com/user-attachments/assets/c7199b64-f38b-43e4-b8c6-0415b01e7c33)

# 04-09-2024
## Wat heb ik vandaag gedaan?
Justus heeft een lange talk gehad over sveltekit. Verschil tussen sveltekit en svelte. 
Geen client side rendering, form enhanced = true 

Hoe maak ik een skeleton project sveltekit?
Hoe connect ik nu verschillende mapjes met routes, dus bijvoorbeeld de home page naar contact page en van contact page naar home page?

### Waarom een Framework zoals SvelteKit Gebruiken?

- **Efficiëntie & Productiviteit**: Frameworks zoals SvelteKit bieden herbruikbare componenten en automatische configuraties zoals routing, waardoor je sneller kunt ontwikkelen.

- **Best Practices & Consistentie**: Ze zorgen voor een gestandaardiseerde projectstructuur en bieden moderne webfunctionaliteiten zoals server-side rendering (SSR) zonder extra moeite.

- **Betere Prestaties**: Frameworks optimaliseren automatisch de gegenereerde code voor snellere laadtijden en betere prestaties.

- **Community & Ondersteuning**: Een grote community betekent toegang tot tools, plugins, documentatie en voorbeelden, wat het oplossen van problemen vereenvoudigt.

- **Onderhoudbaarheid & Schaalbaarheid**: Ze bieden gestructureerde manieren om je applicatie te laten groeien en blijven up-to-date met de nieuwste webstandaarden.

Zonder een framework kost het meer tijd om basisfunctionaliteiten zelf te ontwikkelen en te onderhouden.

## Hoe gebruik je Sveltekit in je eigen project?

**In terminal:**

1. `npm create svelte@latest my-app`
2. `cd my-app`
3. `npm install`
4. `npm run dev`

Na installatie zie je een projectstructuur die mappen zoals `src` (waar je broncode komt), `routes` (voor je pagina's), en `static` (voor statische bestanden zoals afbeeldingen) bevat.

Binnen de `src/routes` map kun je een nieuwe `.svelte` bestand aanmaken, bijvoorbeeld `about.svelte`, en dit zal automatisch een nieuwe route `/about` creëren in je applicatie.

Je kunt server-side rendering en API-routes toevoegen met bestanden zoals `hooks.server.js` of door .js-bestanden toe te voegen in de `src/routes/api` map.

Start je ontwikkelserver met: `npm run dev`

Voor een uitgebreide tutorial om ook met Directus te werken klik [hier](https://docs.directus.io/blog/getting-started-directus-sveltekit.html).

# 05-09-2024
Ik ben begonnen met het oefenen in sveltekit met de squadpage, het was even puzzelen maar ben er soort van uitgekomen. Ook ben ik verder met de tutorial gegaan van sveltekit. Ik merk wel dat je echt heel snel een website kan opbouwen en veel gemakkelijker dan al die routes de hele tijd doen. 
Ik heb geleerd hoe ik data ophaal uit de database en die in sveltekit zet. Ook ben ik sveltekit meer gaan snappen en hoe handig het is / gaat zijn

https://github.com/user-attachments/assets/0b2ac413-4870-49f3-b51a-350fc80b3071

# 06-09-2024 
Vandaag op school moesten we de profilecards van de eerstejaars reviewen en feedback geven. Sommige waren echt al super ver, en dat verbaasde me. I better step up my game. Dit was een eerste soort taste van hoe mentoren gaat worden aan de eerste jaars. Ik vind dit wel spannend maar aan de andere kant lijkt het me ook wel weer leuk. Ik ben benieuwd. Vervolgens heb ik dit ook gedaan met de projecten van de tweede jaars.

# 09-09-2024 
Er was een figma workshop. met cmd+g kun je elementen groeperen
met cmd+o maak je een cirkel
Ik vind figma ingewikkeld. Ik doe het beter uit mijn hoofd, of gewoon trial and error. Tekenen vind ik ook beter. Figma is niet echt iets voor mij. 

# 10-09-2024 
Ik ben begonnen met het opzetten van mijn profile card. Sveltekit install + eerste HTML, CSS, JS

# 11-09-2024
Ik ben doorgegaan met het maken van mijn profile card. 
Tijdens de [demo](https://github.com/joostf/squadpage-sveltekit/tree/main) van de workshop heeft Justus laten zien hoe je met CSS en JS je visitekaarte of squadpage kan opleuken. Bijvoorbeeld met scroll-driven animations in CSS, of met animations in Javascript. 
Tot slot heb ik geleerd hoe je je website live kan zetten met Vercel:

- Voeg een nieuw project toe
- Connect met je Git provider (GitHub in mijn geval)
- Kies de juiste GitHub repository
- Vercel start automatisch met het deployen van je project!
Vecel is relaxed om een website live te zetten. Beter dan die andere. 

## 12-09-2024
Ik heb een projectboard gestart van de profile card, en die gekoppeld aan issues. 

## 13-09-2024
Code/Design review feedback krijgen op de code en design van je squadpage. Hier kwamen we achter dat we niet goed bezig waren. Er moest wat gaan veranderen. Er zijn afspraken gemaakt die niet zijn nagekomen. We hebben met elkaar nieuwe afspraken gemaakt. 

Dit gaat over issues waar we in moeten werken tegenwoordig: 
- Te lange issues maakt niet uit
- specifiekere issues
- Zorg ervoor dat mensen buiten je team het ook zouden begrijpen
- Alles wat over die taak gaat moet erbij staan

Ook zijn krijn dat ik naar de :has en focus moest kijken want ik had alleen een hover. 

# 16-09-2024
Workshop prioriteren waarin je user stories schrijft, keuzes maakt, en prioriteert met MoSCoW, inloop 13:00, start 13:30. (Justus)
Deze workshop was handig. Ons groepje kwam tot nieuwe inzichten, vooral met de poker. Die ga ik erin houden. Verder zijn we met het groepje begonnen aan een hele uitgebreide projectboard gekoppeld aan de issues. Dit hadden wij nog niet gedaan en was hoog nodig. Daarna zijn we taken gaan verdelen en hebben zijn we aan de slag gegaan. 

# 17-09-2024
Begonnen aan digital garden, verder gegaan met profile card en squadpage. 

# 18-09-2024
Wrap-up, over code conventies, plannen en taakverdelen, wat kun je nog afmaken voor de expo van vrijdag? en hoe bereid je de retrospect voor. 
Hoe lever je een project op?
Refactored Code: gestructureerde code (conventies), semantiek, geen commented code, geen console.log(), goede tabs.
 
Readme.md: Kenmerken, live link, screenshot(s?), Instructies (uitleg over het gebruik), Installatiehandleiding, CMS Uitleg, Huisstijl (of waar die te vinden is), bijdragen? (hints voor volgene dev-teams), gebruikte bronnen, badges met gebruikte technologie,
 
Live zetten: Github pages, Vercel, Netlify, onrender

We zijn verschillende stukken gaan samenvoegen, verwijderen dmv pullrequest. 

# 19-09-2024
Vandaag ben ik alles gaan afronden. Ik heb mijn profile card afgemaakt en de issues die het belangrijkst waren MUST HAVE afgerond. Projectboard netjes gemaakt. Read.me toegevoegd met alle benodigdheden. In het engels, dit vind/vond ik cleaner eruitzien. Ik ga voortaan engels doen. Ook heb ik een read.me bij mijn profiel gemaakt. Er ging vandaag een switch om dat het echt proffesioneler moest als ik hier betaald voor wil krijgen. Justus had een berekening een tijdje geleden gemaakt hoeveel we kosten qua uren. Als dat maar ongeveer erop lijkt moet het beter strakker en netter. Ik ben een beetje doorgaan werken aan digital garden en squadpage afgemaakt en geholpen waar nodig zodat we ready zijn voor morgen. 

## 16-09-2024
[Projectboard](https://github.com/users/Khdulkadir/projects/7/views/1)

Uitleg over epics, stories, user stories en taken
Tijdens de workshop hebben we uitleg gekregen over hoe epics, stories, user stories en taken werken.

Epics:  grote overkoepelende functies of doelen binnen een project.
Stories: onderdeel van een epic, wat een specifieke gebruikersfunctionaliteit beschrijft.
User stories: beschrijven vanuit het perspectief van de gebruiker wat ze willen bereiken.
Taken: kleinere doelen die nodig zijn om een user story te voltooien.
Scherm­afbeelding 2024-09-20 om 08 07 41
Workshop: toevoegen aan het projectboard
We kregen een workshop waarin we leerden hoe we deze dingen konden toevoegen aan ons projectboard. Dit zorgde voor een betere structuur en zichtbaarheid van ons werk. (Zie bovenstaande link)

Categoriseren met MoSCoW
Daarna hebben we onze taken gecategoriseerd met de MoSCoW methode:

Must-haves: noodzakelijk.
Should-haves: belangrijk, maar niet cruciaal.
Could-haves: optioneel, als er tijd over is.
Won’t-haves: dingen die we voorlopig niet gaan doen.
Scherm­afbeelding 2024-09-20 om 08 06 55
Planning poker
Tot slot hebben we planning poker gespeeld om de prioriteiten van taken vast te stellen. Dit heeft ons geholpen om taken eerlijk en duidelijk te verdelen over de groep.
 
 

