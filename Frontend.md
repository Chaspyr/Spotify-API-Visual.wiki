Voor de Front-end maak ik gebruik van de templating engine EJS in combinatie met vanilla HTML, CSS en JavaScript. Voor het downloaden van de poster heb ik een library gevonden genaamd [html2canvas](https://html2canvas.hertzen.com), die maakt het mogelijk om je vers gemaakt poster gelijk om te zetten in een afbeelding.

Op de poster laden we data in doormiddel van templating tags. Dit doe je door logica binnen <% %> te stoppen. Aangezien JavaScript dagen en maanden in een integer toont moest ik eerst een array maken met de namen van de groepen. Vervolgens kan ik die mee geven op de juiste plek zodat de poster dynamisch elke dag zijn datums veranderen.
```EJS
<%
const date = new Date();
const days = ["Monday", "Tuesday" , "Wednesday" , "Thursday" , "Friday" , "Saturday", "Sunday" ]; 
const month = ["Jan", "Feb" , "Mar" , "Apr" , "May" , "Jun" , "Jul" , "Aug" , "Sep" , "Oct" , "Nov", "Dec" ];
%>
```
```EJS
<h2>• <%= days[date.getDay()-1] %>, <%= date.getDate() %> <%= month[date.getMonth()] %> •</h2>
```

Daarna ben ik begonnen met het tonen van de data uit de API, hiervoor heb ik in items alle data mee gegeven die ik nu 1 voor 1 laat tonen door een foreach loop. Hier in pak de naam en id van de artiest om te tonen en als link te gebruiken
```EJS
<div class="headliner">
    <% items.slice(0, 1).forEach(item=> { %>
        <a target="_blank" href="https://open.spotify.com/artist/<%= item.id %>">
            <%= item.name %>
        </a>
    <% }) %>
</div>
```

Voor de opties om je poster aan te passen heb ik een sidemenu gemaakt in een aside element, hier staan alles opties om de poster naar je eigen smaak te maken
```EJS
<aside>
    <h1>Customize your poster</h1>
    <section>
        <p>Poster title:</p>
        <form id="title">
            <input type="text" maxlength="21" value="Your Spotify Festival">
        </form>
    </section>
    <section>
        <p>Choose your background:</p>
        <form id="background">
            <label>
                Beach
                <img src="/static/images/beach.jpeg" width="100">
                <input type="radio" id="beach" name="bg" checked>
            </label>
            <label for="party">
                Party
                <img src="/static/images/party.jpeg" width="100">
                <input type="radio" id="party" name="bg">
            </label>
            <label for="winter">
                Winter
                <img src="/static/images/winter.jpeg" width="100">
                <input type="radio" id="winter" name="bg">
            </label>
            <label for="custom">
                Custom
                <div>Custom</div>
                <input type="radio" id="custom" name="bg">
            </label>
            <p class="source" id="beach">
                <i class="fa-solid fa-link"></i> Source:
                <a href="https://www.pexels.com/photo/blue-textile-1078981/">https://www.pexels.com/photo/blue-textile-1078981/</a>
            </p>
            <p class="source" id="party">
                <i class="fa-solid fa-link"></i> Source:
                <a href="https://www.pexels.com/photo/fireworks-during-night-time-1317365/">https://www.pexels.com/photo/fireworks-during-night-time-1317365/</a>
            </p>
            <p class="source" id="winter">
                <i class="fa-solid fa-link"></i> Source:
                <a href="https://www.pexels.com/photo/person-standing-in-front-of-a-train-2422497/">https://www.pexels.com/photo/person-standing-in-front-of-a-train-2422497/</a>
            </p>
            <input type="text" id="customcolor" placeholder="Color (e.g. #202020)">
            <input type="text" id="customimage" placeholder="Custom Image URL">
        </form>
    </section>
    <section>
        <p>Share Your Spotify Festival</p>
        <button id="download">Download image <i class="fa-solid fa-download"></i></button>
    </section>
    <footer>
        <p>Data & images provided by Spotify & Pexels. Not affiliated with Spotify or Pexels.</p>
        <p>Made with ❤️ by Casper den Nijs</p>
    </footer>
</aside>
```

Voor de optie om de titel aan te passen heb ik een stukje JavaScript geschreven die kijkt of er een aanpassing is gedaan op de input veld en vervangt dan de tekst in de poster
```JS
const titleEl = document.querySelector("h1.title");
const titleInput = document.querySelector("form#title input");

titleInput.addEventListener("input", (event) => {
    titleEl.textContent = event.target.value;
})
```

Voor de achtergronden is dit allemaal CSS (op de custom na) waarbij ik gebruik maak van variabelen en de (:has) selector. Wanneer er een optie is aangeklikt word er gekeken of de pagina een input heeft die gechecked is en welke id die heeft. De id word dan gebruik om de afbeelding op te halen die erbij hoort en toont die
```CSS
body:has(#beach:checked) .poster {
    background-image: linear-gradient(rgba(255, 255, 255, 0), rgba(0, 0, 0, 0.75)), url("/static/images/beach.jpeg");
    /* https://www.pexels.com/photo/blue-textile-1078981/ */
}

body:has(#beach:checked) p#beach {
    display: block;
}

body:has(#party:checked) .poster {
    background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url("/static/images/party.jpeg");
    /* https://images.pexels.com/photos/1317365/pexels-photo-1317365.jpeg */
}

body:has(#party:checked) p#party {
    display: block;
}

body:has(#winter:checked) .poster {
    background-image: linear-gradient(rgba(0, 0, 0, 0.75), rgba(0, 0, 0, 0.75)), url("/static/images/winter.jpeg");
    /* https://images.pexels.com/photos/2422497/pexels-photo-2422497.jpeg */
}

body:has(#winter:checked) p#winter {
    display: block;
}

body:has(#custom:checked) .poster {
    background: var(--custom-color);
    background-image: var(--custom-image);
}
```

Zoals je bij de custom optie ziet maak ik hier gebruik van variabelen, dit gaat in combinatie met wat JavaScript samen om de ingevulde inputs in de CSS in te laden. Ik pak via JavaScript de CSS variabelen die in het (:root) van het document gezet zijn. Vervolgens pas ik de variabelen aan op basis van de ingevulde input velden.
```CSS
:root {
    --custom-color: #202020;
    --custom-url: url();
}
```
```JS
var r = document.querySelector(':root');
var rs = getComputedStyle(r);
const customcolorInput = document.querySelector("input#customcolor");
const customimageInput = document.querySelector("input#customimage");

customcolorInput.addEventListener("input", (event) => {
    r.style.setProperty('--custom-color', `${event.target.value}`);
    console.log("Custom color loaded");
})

customimageInput.addEventListener("input", (event) => {
    r.style.setProperty('--custom-image', `url(${event.target.value})`);
    console.log("Custom image loaded");
})
```

Om de posters te kunnen delen heb ik een library gevonden genaamd [html2canvas](https://html2canvas.hertzen.com), deze library maakt het heel eenvoudig om elementen als afbeelding op te kunnen slaan
```EJS
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js" defer></script>
```
```JS
document.getElementById("download").addEventListener("click", () => {
    const element = document.getElementById("poster");
    const title = document.querySelector("form#title input").value;

    function formatDate(date) {
        const d = date.getDate();
        const m = date.getMonth() + 1;
        const y = date.getFullYear();
        const h = date.getHours();
        const min = date.getMinutes();

        return `${d}${m}${y}${h}${min.toString().padStart(2, '0')}`;
    }
    const now = new Date();

    html2canvas(element, {
        backgroundColor: null,
        useCORS: true
    }).then(canvas => {
        const dataUrl = canvas.toDataURL("image/png");

        const link = document.createElement("a");
        link.href = dataUrl;
        link.download = `${title}_${formatDate(now)}`;
        link.click();
    });
});
```

**Volgende pagina:** [Feedback](https://github.com/casperdennijs/Spotify-API-Visual/wiki/Feedback)