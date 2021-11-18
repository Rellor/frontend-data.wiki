D3-force is een van de vele functies binnen D3. Ik vond deze functie toen ik aan het zoeken was naar andere informatie en het zag er super gaaf uit dus ik wou meer erover weten. Het is nog best lastig maar het zou zeker handig kunnen zijn voor andere projecten!

![D3 force voorbeeld](https://technology.amis.nl/wp-content/uploads/2021/05/pack-circles-around-box.gif)

## Wat kan d3-force?
- Het kan de positie en snelheid berekenen van elementen en deze elementen zwaartekracht geven op basis van een bepaalde plek.
- D3-force werkt op basis van data en niet op basis van SVG.
  - Je kan op basis van de berekende data van d3-force wel SVG's animeren.
  - D3-force kan door veel stappen gaan en een final result uitgeven.
  - Het is te gebruiken zonder enige andere d3 elementen

## Hoe werk je met force?
Er zijn 4 stappen die komen kijken bij het gebruiken van d3-force:
- Het maken van een array met objecten
- Het aanroepen van `forceSimulation `waarin je de array meegeeft
- Een of meer functies toevoegen (bijv forceManyBody, forceCenter, forceCollide)
- Een callback functie opzetten om de posities van de elementen op te zetten

Voorbeeld:
Hier maak je een simpele array met 5 objecten en geef je `forceManyBody`en `forceCenter` mee. `ForceManyBody` zorgt ervoor dat de objecten van elkaar aftoten en `forceCenter` zorgt ervoor dat de objeten aangetrokken worden naar een bepaald centraal punt.
```javascript
var width = 300, height = 300
var nodes = [{}, {}, {}, {}, {}]

var simulation = d3.forceSimulation(nodes)
  .force('charge', d3.forceManyBody())
  .force('center', d3.forceCenter(width / 2, height / 2))
  .on('tick', ticked);

function ticked() {
  var u = d3.select('svg')
    .selectAll('circle')
    .data(nodes)
    .join('circle')
    .attr('r', 5)
    .attr('cx', function(d) {
      return d.x
    })
    .attr('cy', function(d) {
      return d.y
    });
}
```

## Alle functies op een rijtje

`forceCenter` (Voor het zetten van het midden van de gravitatie.)
`forceManyBody` (Om te zorgen dat bepaalde elementen van elkaar afstoten of juist tegen elkaar aangaan.)
`forceCollide` (Ervoor zorgen dat elementen niet over elkaar heen gaan.)
`forceX and forceY` (Elementen attractie geven op bepaalde punten.)
`forceLink` (Een fixed afstand geven aan elementen die ze van elkaar moeten houden.)

Je kan force functies toevoegen aan de simulatie door `simulation.force('charge', d3.forceManyBody())` neer te zetten

Bronnen:
https://technology.amis.nl/frontend/introduction-to-d3-force-for-simulation-and-animation/
https://www.d3indepth.com/force-layout/