Custom properties toegepast:

```CSS
:root {
    --color-white: white;
    --color-blue: rgb(49, 39, 113);
    --color-green:rgb(78, 113, 65);

    --body: var(--color-white);
    --heading: var(--color-white);
    --bg: var(--color-white);
    --button-text: var(--color-blue);
    --button-bg: var(--color-white);
    --button-text-hover: var(--color-white);
    --button-bg-hover: var(--color-blue);
  }

 body {
   padding: 1rem 2rem 0 2rem;
   color: var(--color-blue);
   font-family: Arial, Helvetica, sans-serif;
 }
```

Custom properties gedefinieerd voor kleuren die overal moeten worden toegepast. In de body wordt de kleur van het font (blauw) toegepast.
Op deze manier kun je waardes die overal toegepast moeten worden op 1 plek definieren en in een keer aanpassen  (in plaats van op ieder element apart in CSS).
