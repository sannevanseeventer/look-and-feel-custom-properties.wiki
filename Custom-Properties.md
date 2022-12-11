<h3> Dry </h3>
In de living styleguide van Vini Mini heb ik verschillende variabelen aangemaakt voor de meest voorkomende kleuren en terugkomende margin. Deze variabelen zijn in alle gelinkte css bestanden hetzelfde zodat het makkelijk en overzichtelijk is voor alle teamleden. 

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
Ik heb een media query gebruikt om de navigatie responsive te maken. In de look and feel corporate identity zal ik gebruik proberen te maken van container queries. 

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