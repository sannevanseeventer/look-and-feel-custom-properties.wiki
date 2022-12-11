<h3> Dry </h3>
In de living styleguide van Vini Mini heb ik verschillende variabelen aangemaakt voor de meest voorkomende kleuren en terugkomende margin. Overbodige code heb ik verwijderd en ik heb comments toegevoegd. Het css bestand is volgens het principe 'Dry' en nu erg overzichtelijk zonder terugkomende elementen.

<br>
<br>
<strong>Codevoorbeeld:</strong> 
<br>

```css :root {
  --green: #72AFA6;
  --white: #fff;
  --grey: #f5f5f5;
  --back1: #222;
  --black2: #999;
  --card: #D5EDEE;
  --margin: -15px;
```

<br>

<h3> Media query</h3>
In de styleguide van Vini Mini is gebruik gemaakt van een media query om de breedte van de navigatie te veranderen. In de volgende sprint zal ik proberen gebruik te maken van container queries, omdat dat waarschijnlijk in de toekomst gebruikelijker zal zijn en de media query wellicht op de achtergrond zal komen te staan.

<br>
<br>
<strong> Codevoorbeeld: </strong>
<br>

```css 
@media only screen and (max-width: 74em) {

  .navigation {
    width: 5em;
  }
}