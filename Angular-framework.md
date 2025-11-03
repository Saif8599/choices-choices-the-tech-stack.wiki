## Overzicht

**Angular** is een platform en framework voor het bouwen van client-side applicaties met HTML, TypeScript en CSS.

### Basis Informatie

- **Type**: Framework
- **Taal**: TypeScript
- **Architectuur**: Component-based

## User Experience (UX)
### Doel
Onderzoeken hoe de gebruikerservaring is bij het gebruik van een website die met Angular is gebouwd.

### Doelgroep 

**Gebruikers (Mobile First)**
- Devices: Smartphones (70%), Tablets (15%), Desktop (15%)
- Internet: 4G/5G, thuis WiFi, soms trage verbinding
- Context: Onderweg, thuis, snelle interacties
- Randvoorwaarden: Diverse browser support, beperkte data, mobiele processors

**Gebruikers (Desktop)**
- Devices: Desktop/laptop (85%), High-end mobile (15%)
- Internet: Snelle bedrijfsnetwerken, glasvezel thuis internet
- Context: Werkomgeving, thuis
- Randvoorwaarden: Moderne browsers, JavaScript enabled, snelle processors

**Gebruikers met Beperkte Connectie**
- Devices: Oudere smartphones, budget devices
- Internet: Traag (2G/3G), data-limited
- Context: Landelijke gebieden, beperkte connectie
- Randvoorwaarden: Lange load times

### Rekenkracht Impact

Met rekenkracht wordt bedoeld: hoe veel processing power er nodig is van het device om de applicatie soepel te laten draaien.

| Gebruikerscategorie | Devices | Ervaring | Benodigdheden |
|---------------------|---------|----------|---------------|
| Gebruikers met krachtige devices | Nieuwe laptops, gaming computers, recente smartphones | Applicaties voelen soepel aan, geen waarneembare vertraging | Geen speciale optimalisaties nodig |
| Gebruikers met gemiddelde devices | Enkele jaren oude smartphones, standaard laptops | Merkbare vertraging bij complexe applicaties | Basis optimalisatie aanbevolen |
| Gebruikers met beperktere devices | Oudere smartphones, budget devices, verouderde laptops | Duidelijke prestatieproblemen, langzame laadtijden | Uitgebreide optimalisatie vereist |

### Toegankelijkheid
**WCAG**
- Screen Readers: Goede ondersteuning via ARIA attributes
- Keyboard Navigation: Volledige bediening mogelijk
- Focus Management: Automatisch focus beheer bij navigatie

### Conclusie
> Met Angular bouw je snelle, responsieve applicaties dankzij de ingebouwde optimalisaties. Het framework maakt progressive web apps mogelijk en heeft sterke accessibility-opties, perfect voor onze diverse gebruikers.


## Developer Experience (DX)
### Doel
Onderzoeken hoe prettig het is voor developers om met Angular te werken.

### Installatie
- Node.js - versie 20.19.0 of nieuwer
- Tekst editor - Wij raden Visual Studio Code aan
- Terminal - Vereist voor het uitvoeren van Angular CLI commando's
- Development Tool - Voor een verbeterde development workflow raden wij de Angular Language Service aan

### Angular (het framework)
**Wat het is:** Het eigenlijke framework voor het bouwen van applicaties. Je kunt Angular gewoon gebruiken via npm packages.

```javascript
npm install @angular/core @angular/common @angular/platform-browser
```

### Angular CLI (de tool)
**Wat het is:** Een command-line tool die het ontwikkelen gemakkelijker maakt. Het is handig om de Angular CLI globaal te installeren voor een betere development experience:

```javascript
npm install -g @angular/cli
```

Met de Angular CLI kun je:

- Nieuwe projecten genereren (`ng new`)
- Components en services aanmaken (`ng generate`)
- De development server starten (`ng serve`)
- Production builds maken (`ng build`)

### Project Structuur
Wanneer je een Angular project aanmaakt met `ng new <project-name>`, wordt er een gestandaard projectstructuur gegenereerd:

<img width="648" height="380" alt="image" src="https://github.com/user-attachments/assets/3cfbfc95-f08c-4556-ade4-4eca7ea0ffa4" />

### Conclusie
> Development gaat vlot met Angular's CLI en vaste structuur. TypeScript zorgt voor stabiele code en betere team samenwerking.

## Content Management Experience (CMX)
### Doel
Onderzoeken hoe ontwikkelaars componenten kunnen beheren, organiseren en hergebruiken in grote Angular projecten.

### Components

#### Standalone Components
Standalone betekent dat een Angular component "op zichzelf staat".

- **Zonder standalone:** Componenten moeten geregistreerd worden in een `NgModule`
- **Met standalone:** Componenten registern zichzelf en beheren hun eigen imports

**Versie geschiedenis:**
- Angular 2-13: Alleen NgModule components (oude manier)
- Angular 14+: Standalone components geïntroduceerd (NIEUW)
- Angular 15-17: Standalone wordt de aanbevolen aanpak

Every component must have:

- A TypeScript class with behaviors such as handling user input and fetching data from a server
- An HTML template that controls what renders into the DOM
- A [CSS selector](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Selectors) that defines how the component is used in HTML

**Versie geschiedenis:**
- Angular 2-13: Alleen `NgModule` components (oude manier)
- Angular 14+: Standalone components geïntroduceerd (NIEUW)
- Angular 15-20+: Standalone wordt de aanbevolen aanpak

## Links
- [Installation](https://angular.dev/installation)
- [Accessibility](https://angular.dev/best-practices/a11y)
- [Implementing Three.js with Angular CLI](https://dev.to/renancferro/understanding-and-implementing-threejs-with-angular-and-creating-a-3d-animation-3eea)