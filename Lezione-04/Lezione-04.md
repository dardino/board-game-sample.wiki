# Lezione 4 - Abbozziamo un client

Nella lezione precedente abbiamo preparato un Controller che espone tre endpoint o più precisamente un solo endpoint accessibile in tre modi diversi, ora costruiamo una semplicissima pagina web per utilizzarli.

## Puliamo l'applicazione client

Eseguiamo queste operazioni, poi spiegherò il significato:

1. Eliminiamo dalla cartella `client/public` il file `vite.svg`
2. Eliminiamo dalla cartella `client/src` il file `typescript.svg`
3. Eliminiamo dalla cartella `client/src` il file `counter.ts`
4. Apriamo il file index.html e cambiamo il contenuto:

    ```html
    <!doctype html>
    <html lang="it">
      <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Alla ricerca del McGuffin</title>
      </head>
      <body>
        <div id="app"></div>
        <script type="module" src="/src/main.ts"></script>
      </body>
    </html>
    ```

5. Apriamo il file `style.css` e cambiamo il contenuto:

    ```css
    :root {
      font-family: system-ui, Helvetica, Arial, sans-serif;
      line-height: 1.2;
      font-weight: 400;

      color-scheme: light dark;
      /* definisco i colori se il tema è "dark" */
      color: rgba(255, 255, 255, 0.87);
      background-color: rgb(36, 36, 36, 1);

      font-synthesis: none;
      text-rendering: optimizeLegibility;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;

      --drop-shadow-color: rgb(255, 255, 0, 0.8);
    }

    @media (prefers-color-scheme: light) {
      :root {
        /* definisco l'inversione dei colori se il tema è "light" */
        color: rgba(36, 36, 36, 0.87);
        background-color: rgba(255, 255, 255, 1);
        --drop-shadow-color: rgba(69, 0, 255, 0.8);
      }
    }

    html {
      /* impostiamo il font di base a 10px per avere un rapporto rem:px di 1:10 che ci viene più comodo per le conversioni */
      font-size: 10px;
    }

    body {
      margin: 0;
      padding: 0;
      min-width: 320px;
      /* larghezza minima per i dispositivi mobile */
      min-height: 100vh;
      /* altezza minima impostata al 100% dell'altezza a disposizione del video */
      font-size: 1.6rem;
      /* rimettiamo il font-size a 16px */
    }
    ```

6. Apriamo il file `main.ts` e cambiamone il contenuto:

    ```ts
    import './style.css';

    function html(template: TemplateStringsArray, ...args: any[]): string {
      return template.map((value, index) => { return value + (args[index] ?? ""); }).join("");
    }

    const title = "Alla ricerca del McGuffin";
    const subTitle = "Un gioco di espolorazione ed avventura alla ricerca del famigerato McGuffin";

    document.querySelector<HTMLDivElement>('#app')!.innerHTML = html`
      <div>
        <h1>${title}</h1>
        <h2>${subTitle}</h2>
      </div>
    `
    ```

### Il foglio di stile `style.css`

Un po' di teoria
Definiamo un termine: il 'selettore'

**Cos'è un '*selettore*'?**

Un selettore è un insieme di parole particolari che vengono utilizzate nei fogli di stile `css` (o nei tag `style` o ancora negli attributi `style` dei tag, cose che vediamo tra poco) per *selezionare* uno o più elementi simili ovvero che appartengono alla stessa categoria o classe.
Ci sono selettori semplici come ad esempio il nome del tag gia visto in precedenza per lo stile `h1` o `html`
Ci sono poi selettori specifici come ad esempio per selezionare un elemento attraverso il suo id come `#app`
Ci anche selettori di *classe* il cui nome comincia per `.` per esempio `.boxed`
Ci sono anche altri tipi di selettori, gli pseudo selettori che iniziano per `:` ed hanno nomi ben specifici che vedremo più avanti
Infine c'è la possibilità di combinare tutti questi selettori per scegliere elementi ancor più specifici. Anche questi casi li vedremo volta per volta.
Il concetto principale che deve passare è che i selettori più specifici vincono su quelli meno specifici, a parità di specificità vince l'ultimo che il browser ha elaborato (che generalmente è l'ultimo anche in termini fisici nella pagina), da qui il nome *Cascading* StyleSheet ovvero gli stili vengono applicati in cascata da meno selettivo al più selettivo e dal primo all'ultimo.

Definiamo i *fogli di stile*

I file con estensione `css` sono chiamati **Cascading StyleSheet** ossia "fogli di stile in cascata" (brevemente "Fogli di stile" o ancor più brevemente "stili") il cui nome ci da già alcune informazioni su cosa contiene.
Si tratta quindi di documenti (fogli) che contengono stili. Cosa sono gli stili?
sono tutte quelle caratteristiche che descrivono esteticamente come un determinato elemento della pagina viene disegnato nel browser.
Ad esempio se vogliamo che l'intestazione principale della pagina (`h1`) abbia un bordino bianco dovremo aggiungere al foglio di stile queste istruzioni:

```css
h1 { /* questo è un selettore che dice al browser di applicare le regole all'interno delle parentesi graffe a tutti gli elementi che si chiamano `h1` */
  border: solid 0.1rem #ffffff; /* ffffff è la rappresentazione html del colore rgb(255,255,255) ossia il bianco */
}
```

se poi vogliamo staccarlo un po' dai bordi possiamo applicargli un margine in questo modo:

```css
h1 {
  border: solid 0.1rem #ffffff; /* ffffff è la rappresentazione html del colore rgb(255,255,255) ossia il bianco */
  margin: 1rem;
}
```

se eseguirete l'applicazione (`pnpm run dev` dalla cartella `client`) ed aprite il browser alla pagina <http://localhost:8080/> vedrete il testo con il bordo bianco e un po' di spaziatura ai lati.
Tenendo aperta la finestra del browser e senza interrompere l'esecuzione del programma andiamo modificare il css di `h1` come segue:

```css
h1 {
  border: solid 0.1rem #ffffff; /* ffffff è la rappresentazione html del colore rgb(255,255,255) ossia il bianco */
  margin: 1rem;
  padding: 1rem;
  border-radius: 1rem;
  filter: drop-shadow(0 0 0.2rem var(--drop-shadow-color));
}
h1, h2 { /* questo selettore significa: cerca tutti gli elementi che si chiamano `h1` 
poi anche tutti gli elementi che si chiamano `h2` e applica le regole di stile qui di seguito */
  margin: 1rem;
  padding: 1rem;
}
```

### cosa sono i `rem`?

Forse ti starai chiedendo cosa sono i `rem`. Sicuramente non si tratta del gruppo musicale ma di una unità di misura come il `px` o `cm` o `mm`, il `rem` è una unità di misura di tipo "relativo" ossia che cambia in base ad un altro fattore. Nel caso del `rem` si tratta di una relazione con l'elemento `html` e più precisamente con il `font-size` dichiarato in questo elemento. Se notate infatti nel foglio di stile nella dichiarazione relativa all'oggetto `html` noterete che c'è `font-size: 10px` questo fa sì che `1rem` equvalga esattamente a `10px`. Ci sono altri tipi di unità di misura *relativi* come ad esempio `em` che è relativo al `font-size` calcolato dell'elemento corrente.

### il file `index.html`

Questo file rappresenta l'**entry point** della nostra applicazione ovvero il punto di ingresso, la pagina che il nostro host di sviluppo sta fornendo al browser, la pagina web che il browser mostra. Tuttavia questa pagina non ha l'intero contenuto che vediamo noi poiché il contenuto che vediamo è "dinamico" ossia generato da un codice javascript e non "statico" come è invece la parte descritta in questo file.

Analizzando il file vediamo come è strutturata una pagina `html`:

questa riga:

```html
<!doctype html>
```

indica al browser che il documento che sta arrivando è in formato `html 5` l'ultima versione attualmente in uso

segue poi subito il primo `TAG` html che guardacaso si chiama proprio `html`:

```html
<html lang="it">
  <!-- [...] -->
</html>
```

è importante evidenziare il fatto che i file `html` hanno sempre un contenitore solo, il primo elemento detto anche **elemento radice** (**root** in inglese) perché html5 è una derivazione di `xml`, derivazione in quanto cerca di rispettarne le regole pur mantenendo una retrocompatibilità con html4 che a sua volta la manteneva con html3 che è meglio lasciar perdere...

Ogni elemento che è racchiuso tra parentesi angolari (`< >` i simboli matematici di minore e maggiore) è chiamato `TAG`.
Il `TAG` `root` di un documento `html` è `<html>` e come ogni TAG che si rispetti ha il suo relativo tag di *chiusura* che è `</html>` infatti per chiudere un tag è sufficiente aggiungere la barra `/` prima del nome.

Per alcuni tag non è necessario specificare un tag di chiusura, questi tag si chiamano **self closing tag** e sono quelli che vediamo ad esempio nel nostro file:

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

questi tag infatti vengono chiusi immediatamente nella loro stessa definizione (non contengono altri tag figli) aggiungendo la barra `/` subito prima del simbolo `>`

Per convenzione, il tag `html` ammette come figli solo altri due tag: `head` e `body`.
Il tag `head`, sempre per convenzione, non deve contenere elementi grafici che devono essere disegnati ma solo informazioni per il browser (`meta`) e altre cose utili alla pagina come `script` e dichiarazioni di stile.
L'elemento `body` invece può contenere elementi grafici, script e blocchi di stile:

```html
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
```

I tag possono avere `attributi`, per esempio nel pezzetto di html precedente il tag `div` ha un attributo chiamato `id` mentre il tag `script` ha due attributi: `type` e `src`; tutti questi attributi hanno un valore che necessariamente è racchiuso tra doppi apici (o virgolette) `"`

## Un po di teoria `HTML`

HTML è un linguaggio nato per creare iper-testi infatti è l'acronimo di **Hyper-Text Markup Language** ovvero "Linguaggio di formattazione per iper-testi"
un *ipertesto* è un modo flessibile e non lineare di organizzare e collegare informazioni tramite collegamenti (link) chiamati perlappunto collegamenti ipertestuali.

Una Applicazione WEB quindi sfrutta le funzionalità di formattazione proprie del linguaggio `HTML` combinandole con fogli di stile `CSS` e rendendoli interattivi con script in linguaggio `javascript`.

Allora perché noi usiamo `TypeScript`? Semplice: TypeScript è Javascript più un sacco di altre cose fighe utili durante lo sviluppo tra cui la tipizzazione. Ci pensa poi un traduttore a ritrasformarlo in vero e proprio javascript così che il browser possa eseguirlo senza lamentarsi troppo.

L`HTML` quindi descrive una pagina o più precisamente un documento che il browser interpreta e trasforma in un modello ad oggetti chiamato `DOM` che sta per **Document Object Model** a cui è possibile accedere tramite javascript.

Facciamo un esempio: nel file `main.ts` leggiamo questa istruzione:

```ts
document.querySelector<HTMLDivElement>('#app')
```

`document` è una variabile che contiene l'intero `DOM` ma non solo, ha anche dei metodi per ritrovare pezzettini del dom o fare altre operazioni che vedremo più avanti. Sempre utilizzando l'espressione sopra, uno di questi metodi per trovare oggetti è `querySelector` il quale, come dice il nome, interroga il DOM alla ricerca di un elemento che corrisponda al '*selettore*' passato.

quindi l'istruzione sopra non fa altro che chiedere al DOM di recuperare l'elemento che ha per ID `app`, grazie a Typescript possiamo anche dirgli che l'elemento che viene trovato, se viene trovato, sarà di tipo `HTMLDivElement` infatti è definito nell'`html` con il tag `div`

> NOTA: Per una spiegazione più completa dei tag ed un elenco esaustivo vi mando al sito del [W3Schools](https://www.w3schools.com/tags/default.asp) che elenca tutti i possibili tag html con relativi casi d'uso ecc... indica anche quali tag sono ormai obsoleti e non più supportati in HTML5

## Fine della teoria andiamo alla pratica

apriamo il file `main.ts` ed analizziamolo:

```ts
import './style.css';
```

WOW! ma anche i fogli di stile sono moduli? La risposta a questa domanda è "sni" ossia in questo caso non è propriamente un modulo, semplicemente stiamo dicendo al traduttore di Typescript di includere nella pagina corrente anche il foglio di stile in questione così com'è senza fare tante manfrine. C'è anche un altro caso che vedremo più avanti in cui si possono importare come **css modules*, cambia un po' il comportamento ma il concetto è lo stesso.

Questo é un sistema comodo per includere fogli di stile nella pagina senza modificare il file `index.html`, infatti avremmo potuto ottenere lo stesso risultato includendolo in `index.html` allinterno del tag `head` con questa istruzione: `<link rel="stylesheet" href="/src/style.css">` e rimuovendo l'import dalla `main.ts`:

```html
<!doctype html>
<html lang="it">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="src/style.css">
    <title>Alla ricerca del McGuffin</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="src/main.ts"></script>
  </body>
</html>
```

```ts
// main.ts
function html(template: TemplateStringsArray, ...args: any[]): string {
  return template.map((value, index) => value + (args[index] ?? "")).join("");
}

const title = "Alla ricerca del McGuffin";
const subTitle = "Un gioco di espolorazione ed avventura alla ricerca del famigerato McGuffin";

document.querySelector<HTMLDivElement>('#app')!.innerHTML = html`
  <h1>${title}</h1>
  <h2>${subTitle}</h2>
`
```

analizziamo la function `html`: questa funzione sfrutta una caratteristica abbastanza moderna di Javascript che riguarda i `template literals` ossia delle stringhe di testo che funzionano come template e che quindi accettano parametri in modo da costruire una stringa risultante ogni volta.
Si tratta di una caratteristica un po' complicata ma avremo sicuramente modo di analizzarla più avanti, per il momento ci basta sapere che effettua una semplice concatenazione di testi e nulla di più.

```ts
const title = "Alla ricerca del McGuffin";
const subTitle = "Un gioco di espolorazione ed avventura alla ricerca del famigerato McGuffin";
```

con queste 2 righe semplicemente definiamo quello che diventerà il titolo ed il sottotitolo della pagina

```ts
document.querySelector<HTMLDivElement>('#app')!.innerHTML = html`
  <h1>${title}</h1>
  <h2>${subTitle}</h2>
`
```

la prima parte di questa riga l'abbiamo vista invece il pezzo `!.innerHTML` no.
Questo pezzettino è formato da un `!` che sigifica "hey typescript! fai finta che quello che c'è alla mia sinistra esiste SEMPRE! io sono sicuro di sì!", poi c'è il `.` che in JavaSript è il simbolo che si usa per accedere alle property dell'oggetto alla sua sinistra, in questo caso andiamo ad accedere alla proprietà `innerHTML` e accediamo per riassegnarle  (`=`) un nuovo valore `html...`.
Questo nuovo valore è il risultato della chiamata alla funzione HTML passandogli implicitamente due parametri: un array dei pezzetti di stringa "statici" e un altro array che invece contiene i pezzetti di stringa "dinamici" che noi infatti passiamo come `${title}` e `${subtitle}`.

Il risultato di questa istruzione JavaScript (e quindi anche delle precedenti) è questo:

```html
<html lang="it">
  <head>
    <script type="module" src="/@vite/client"></script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="src/style.css">
    <title>Alla ricerca del McGuffin</title>
  </head>
  <body>
    <div id="app">
      <h1>Alla ricerca del McGuffin</h1>
      <h2>Un gioco di espolorazione ed avventura alla ricerca del famigerato McGuffin</h2>
    </div>
    <script type="module" src="src/main.ts"></script>
  </body>
</html>
```

e lo si può vedere cliccando con il pulsante destro nella pagina del browser per aprire il menu contestuale e cliccando su *Ispeziona* (*Inspect*), dalla sezione che si apre potete vedere la struttura della pagina HTML risultante.

Ora che abbiamo visto un po' di HTML mettiamoci qualcosa di più interessante, per comodità spostiamo la funzione `html` in un file a sé stante:

```ts
// file: src/tools/html.ts
/**
 * Generates an HTML string by interpolating values into a template string.
 *
 * @param template - The template string containing HTML markup and placeholders.
 * @param args - The values to be interpolated into the template.
 * @returns The generated HTML string.
 */
export function html(template: TemplateStringsArray, ...args: any[]): string {
  return template.map((value, index) => value + (args[index] ?? "")).join("");
}
```

```ts
// file /src/main.ts

import { html } from "./tools/html";

const title = "Alla ricerca del McGuffin";
const subTitle = "Un gioco di espolorazione ed avventura alla ricerca del famigerato McGuffin";

document.querySelector<HTMLDivElement>('#app')!.innerHTML = html`
  <h1>${title}</h1>
  <h2>${subTitle}</h2>
  <bgs-join></bgs-join>
`;
document.title = `${title} - ${subTitle}`;
```

Ho aggiunto un tag `bgs-join` che in realtà non è un tag HTML5 valido... almeno per ora!
Andiamo quindi a renderlo valido:

## I WebComponents

questi tag che hanno un prefisso custom ed un nome custom (il formato è quindi '*prefix*-*componentname*') sono chiamati Elementi Custom o [**Custom Element**](https://developer.mozilla.org/en-US/docs/Web/API/Web_Components/Using_custom_elements) e per crearli è abbastanza semplice in quanto ci sono delle istruzioni apposite.
Una di queste è `customElements.define` che ci consente appunto di definire un custom element, questa funzione accetta 2 parametri: il nome e la classe da usare, nulla di più facile, vediamo come si fa:

1. creiamo un file in `src/components/bgsJoin` e chiamiamolo `bgs-join.template.html`
2. inseriamo questo codice all'interno:

   ```html
   <div>zona per la registrazione</div>
   ```

3. creiamo il file `src/components/bgsJoin/bgs-join.component.ts`
4. mettiamoci dentro questo contenuto:

```ts
import template from "./bgs-join.template.html?raw"; // ?raw dice al compilatore di vite di importarlo così com'è senza provare ad interpretarlo

export class BgsJoinComponent extends HTMLElement {
  public static readonly tagName = "bgs-join";
  public static register() {
    customElements.define(BgsJoinComponent.tagName, BgsJoinComponent);
  }

  constructor() {
    super();
    this.innerHTML = template;
  }
}
```

ora nel file `main.ts` aggiungiamo queste istruzioni subito dopo gli `import` che ci sono già:

```ts
import { BgsJoinComponent } from "./components/bgsJoin/bgs-join.component";
BgsJoinComponent.register();
```

vediamo cosa stiamo facendo, riapriamo il file `bgs-join.component.ts`:

```ts
export class BgsJoinComponent extends HTMLElement {
  // ...
}
```

Qui viene definita una classe, vediamo che c'è una parolina particolare `extends` la quale dice che la nostra classe **eredita** dalla classe `HTMLElement` ovvero che ne possiede tutte le caratteristiche. (vedi [OOP.Ereditarietà])

> NOTA: Per poter definire un custom element è obbligatorio estendere la classe `HTMLElement`.

```ts
public static readonly tagName = "bgs-join";
```

questa riga aggiunge alla classe una variabile `tagName` con queste caratteristiche:

- **public** (pubblica) ossia a cui tutti possono accedere
- **static** (statica) ossia che non dipende dall'istanza
- **readonly** (sola lettura) cioè non modificabile

avere questa variabile ci può fare comodo.

```ts
public static register() {
  customElements.define(BgsJoinComponent.tagName, BgsJoinComponent);
}
```

queste righe definiscono un metodo `register` che useremo per registrare questo componente nel browser.
Anche questo metodo è **static** (perché non ci serve avere un'istanza per registrare il componente) e **public** (perché dovremo chiamarlo dal `main.ts`)

```ts
  private static template = html`
    <div>zona per la registrazione</div>
  `;

  constructor() {
    super();
    this.innerHTML = BgsJoinComponent.template;
  }
```

queste righe di codice fanno sì che il componente abbia un template e che questo template diventi il contenuto HTML dell'elemento corrente

riapriamo ora il file `main.ts`:

```ts
import { BgsJoinComponent } from "./components/bgsJoin/bgs-join.component";
BgsJoinComponent.register();
```

queste righe servono per importare il modulo del componente e per registrarlo.
In futuro vedremo come semplificare questo processo sfruttando i decoratori costruendone uno apposito, intanto lavoriamo con questo fatto così perché voglio arrivare a fare le chiamate per registrarmi e provarle con due browser contemporaneamente.

Prima di fare questo, però, dobbiamo scrivere un po' di codice per semplificarci le future chiamate al server. Visto che questo progetto client vuole utilizzare solo componenti ed api standard di EcmaScript (il nome ufficiale di Javascript) all'ultima versione possibile, vediamo cosa abbiamo a disposizione per fare le chiamate:

### Metodo 1: XMLHttpRequest

quali sono i pregi?

- esiste da molto tempo e quindi è supportato senza vincoli da tutti i browser
- offre funzionalità per analizzare l'avanzamento in caso di operazioni lunghe come upload e download

e quali i contro?

- non consente di evitare l'invio dei cookies
- utilizza un sistema a callbacks invece di Promise
- non gestisce gli Stream

### Metodo 2: Fetch API

quali sono i pregi?

- è più facile da usare
- utilizza le Promise che rendono il codice più leggibile
- Consente chiamate `no-cors`
- Constente di gestire gli Stream
- consente di abortire la chiamata
- sfrutta le API di Cache

e quali i contro?

- non è facile gestire lo stato di avanzamento (va fatto a mano)

Noi utilizzeremo il secondo metodo soprattutto perché è considerato il "futuro" delle chimate asincrone e perché i contro non ci toccano.
Costruiamoci quindi una semplice classe che ci faciliti ancora di più il lavoro con la `fetch`:

1. creiamo un file in `src/api` e chiamiamolo `baseController.ts`
2. inseriamo questo contenuto:

```ts
/**
 * Type helper to extract path parameters from a string.
 */
type _PathParams<T extends string> = T extends `:${infer P}` ? P : never;

/**
 * Type helper to recursively extract path parameters from a string.
 */
type PathParams<T extends string> = T extends `${infer L}/${infer R}` ? _PathParams<L> | PathParams<R> : never;

/**
 * Replaces path parameters in a given path string with corresponding values from an object.
 * 
 * @param path - The path string containing path parameters to be replaced.
 * @param pathArgs - An object containing key-value pairs representing the path parameters and their values.
 * @returns The updated path string with replaced path parameters.
 */
function replacePathParameters<T>(path: string, pathArgs: T): string {
  let newPath: string = path;
    (Object.entries(pathArgs ?? {}) as Array<[string, string]>).forEach(([key, value]) => {
      newPath = path.replace(new RegExp(":" + key, "g"), value);
    })
  return newPath;
}

/**
 * Base controller class for making API requests.
 */
export class BaseController {
  #basePath: string;

  /**
   * Creates an instance of BaseController.
   * @param basePath - The base path for the API requests.
   */
  constructor(basePath: string) {
    this.#basePath = basePath;
  }

  /**
   * Sends a GET request to the specified path.
   * @param path - The path for the GET request.
   * @param pathArgs - The path parameters for the GET request.
   * @returns A promise that resolves to the response data.
   */
  async get<ReturnType, T extends string>(path: T, pathArgs?: PathParams<T>): Promise<ReturnType> {
    const newPath = replacePathParameters(path, pathArgs);
    return this.fetch(newPath, "GET");
  }

  /**
   * Sends a POST request to the specified path.
   * @param path - The path for the POST request.
   * @param bodyArgs - The body data for the POST request.
   * @param pathArgs - The path parameters for the POST request.
   * @returns A promise that resolves to the response data.
   */
  async post<ReturnType, T extends string, TBody>(path: T, bodyArgs: TBody, pathArgs?: PathParams<T>): Promise<ReturnType> {
    const newPath = replacePathParameters(path, pathArgs);
    return this.fetch(newPath, "POST", bodyArgs);
  }

  /**
   * Sends a DELETE request to the specified path.
   * @param path - The path for the DELETE request.
   * @param pathArgs - The path parameters for the DELETE request.
   * @returns A promise that resolves to the response data.
   */
  async delete<ReturnType, T extends string>(path: T, pathArgs?: PathParams<T>): Promise<ReturnType> {
    const newPath = replacePathParameters(path, pathArgs);
    return this.fetch(newPath, "DELETE");
  }

  /**
   * Sends an HTTP request to the specified path.
   * @param path - The path for the request.
   * @param method - The HTTP method for the request.
   * @param data - The request data.
   * @returns A promise that resolves to the response data.
   */
  private async fetch<TResp>(
    path: string,
    method: "GET" | "POST" | "PUT" | "DELETE",
    data?: any
  ): Promise<TResp> {
    const headers = !!data ? {
      "Content-Type": "application/json",
      // 'Content-Type': 'application/x-www-form-urlencoded',
    } : undefined;
    const result = await fetch(`/api/${this.#basePath}${path ? "/" : ""}${path}`, {
      method,
      body: JSON.stringify(data), // body data type must match "Content-Type" header
      headers,
    });
    return processResponse<TResp>(result);
  }
}

/**
 * Processes the response from an HTTP request.
 * @param response - The response object.
 * @returns A promise that resolves to the response data.
 * @throws {ResponseError} If the response is not successful.
 */
async function processResponse<TResp>(response: Response): Promise<TResp> {
  if (response.ok) {
    return await response.json();
  } else {
    const jsonError = await response.json();
    throw new ResponseError(response.status, response.statusText, jsonError);
  }
}

/**
 * Represents an error response from an HTTP request.
 */
export class ResponseError {
  /**
   * Creates an instance of ResponseError.
   * @param status - The HTTP status code of the error response.
   * @param statusText - The HTTP status text of the error response.
   * @param body - The body of the error response.
   */
  constructor(public status: number, public statusText: string, public body: any) { }
}

```

non entro nel dettaglio di ogni singola riga di codice, quello che ci interessa ora è il costruttore e il metodo `fetch`:

```ts
constructor(basePath: string) {
  this.#basePath = basePath;
}
```

in questo costrutture costringiamo chi implementerà questa classe a passarci un `basepath` un po' come avviene nel decoratore delle classi controller nel server: (per esempio nel MeController abbiamo: `@Controller('me')` dove `me` è il basepath).
Questo viene infatti utilizzato poi nella funzione `fetch`:

```ts
  private async fetch<TResp>(
    path: string,
    method: "GET" | "POST" | "PUT" | "DELETE",
    data?: any
  ): Promise<TResp> {
    const headers = !!data ? {
      "Content-Type": "application/json",
      // 'Content-Type': 'application/x-www-form-urlencoded',
    } : undefined;
    const result = await fetch(`/api/${this.#basePath}${path ? "/" : ""}${path}`, {
      method,
      body: JSON.stringify(data), // body data type must match "Content-Type" header
      headers,
    });
    return processResponse<TResp>(result);
  }
```

qui dobbiamo notare il fatto che abbiamo inserito un ulteriore path prima del `basepath`: `/api/`!
questo pezzo lo mettiamo noi come convenzione che sta ad indicare che tutte le chiamate ai path che iniziano con `api` andranno a finire nel server, ma come?

### Un po' di teoria WEB

Noi stiamo lavorando ad una applicazione che girerà in internet, i rete o che dir si voglia su protocolli TCP/IP e sfrutteremo un browser come sistema di rendering della nostra applicazione.
Il Browser deve sapere dove prendere questa applicazione da far girare e pertanto anche la nostra applicazione client sarà a sua volta ospitata da un "server" (nel nostro caso quello che risponde alla pagina <http://localhost:8080>).
In realtà questo server fa veramente poco, fondamentalmente si occupa di ricevere le chiamate, controllare se esiste un file fisico corrispondente all'url (es: se chiamo http://localhost:8080/favicon.ico il server cercherà in /public se esiste un file chiamato favicon.ico), se lo trova lo passa al brower, se non lo trova gli passa `index.html`. Questo ultimo comportamento non è propriamente "naturale" ma il nostro server di sviluppo è fatto così perché configurato in automatico per eseguire quelle che vengono chiamte [SPA] ovvero **Single Page Application**
Qundi possiamo subito intuire che una chiamata come questa: `GET /api/me` altro non farà che restituire `index.html`.

A questo punto potremmo dire "E se invece di mettere `/api/` mettiamo direttamente `http://localhost:3000/`? funziona ?"
La risposta è "SNi" ovvero si ma con qualche distinguo. Per motivi di sicurezza i server, di default, impediscono che una chiamata a loro possa essere fatta da un altro sito internet non riconsciuto. Questa policy di sicurezza si chiama [CORS] (Cross-Origin Resource Sharing) ossia la capacità o meno di condividere risorse tra "origini" differenti.

Quindi sì, si potrebbe abilitare sul server il CORS per il dominio <http://localhost:8080> ma poi dovremmo riconfigurarlo quando e se andremo in produzione dove cambieranno i nomi e questo è un processo che vorrei risparmiarmi.

Esiste allora un altro metodo?

Ovviamente sì altrimenti non staremmo qua a discuterne: configuriamo un **Proxy** nella nostra applicazione, ma cos'è un proxy?
Un Proxy è un sistema o router che funziona da "gateway" tra utenti e internet, funge da intermediario ed è in grado di ricevere chiamate, reindirizzarle così come sono o addirittura modificarle prima e dopo. Questo è decisamente molto utile perché indipendentemente dalla nostra applicazione possiamo configurare il proxy per chiamarne un'altra.

### Facciamolo

apriamo il file `vite.config.ts` e mettiamo questo contenuto:

```ts
import { defineConfig } from 'vite';
export default defineConfig({
  server: {
    port: 8080,
    proxy: { // abilitiamo il proxy
      '/api': { // path da intercettare, siginfica "tutti quelli che cominciano per `/api`
        target: 'http://localhost:3000', // server a cui girare la richiesta
        changeOrigin: true, // modifica l'origin per "simulare" come se la chiamata arrivasse dall'host 3000
        rewrite: (path) => path.replace(/^\/api/, ''), // toglie la parte `api` dall'url: il server non ne ha bisogno
      },
    }
  },  
});
```

### Typescript e la condivisione di codice

manca un'ultima cosa prima di proseguire, visto che lato server abbiamo definito delle classi DTO (es: PlayerDTO) e visto che siamo programmatori e in quanto tali molto pigri, non vogliamo riscriverle 2 volte e quindi configuriamo typescript in modo da poter usare quelle classi.

1. apriamo il file `tsconfig.json` nella cartella **client**
2. all'interno del blocco `"compilerOptions"` inseriamo quanto segue:

```json
{
  "compilerOptions": {
    // ...

    "baseUrl": "src",
    "paths": {
      "@dto/*": [
        "../../server/src/entities/*"
      ]
    }
  }
}
```

da adesso tutti i nostri import che inizieranno con `@dto/` verrano presio dalla cartella server `src/entities`!

### il Controller Me (visto dal client)

Torniamo a lavorare all'applicazione, all'interno della cartella `src/api` andiamo a creare una nuova cartella `resources` all'interno della quale mettiamo un nuovo file e lo chiamiamo esattamente come la sua controparte sul server: `me.controller.ts` come contenuto inseriamo:

```ts
import { PlayerDto } from "@dto/player.dto/player.dto";
import { BaseController } from "../baseController";

export class MeController extends BaseController {
  /**
   * Retrieves the information of the current player.
   * @returns A Promise that resolves to a PlayerDto object representing the current player, or null if the player is not found.
   */
  public static getMe: MeController["getMe"] = () => new MeController().getMe();
  /**
   * Registers a new player with the specified nickname.
   * @param nickname - The nickname of the player.
   * @returns A Promise that resolves to a PlayerDto object representing the registered player.
   */
  public static registerMe: MeController["registerMe"] = (...args) => new MeController().registerMe(...args);
  /**
   * Deletes the current user.
   * @returns A promise that resolves to a boolean indicating whether the deletion was successful.
   */
  public static deleteMe: MeController["deleteMe"] = () => new MeController().deleteMe();

  //#region Private
  private constructor() {
    super("me");
  }
  private async getMe(): Promise<PlayerDto | null> {
    return await this.get<PlayerDto | null, "">("");
  }
  private async registerMe(nickname: string): Promise<PlayerDto> {
    return await this.post<PlayerDto, "", { nickname: string }>("", { nickname });
  }
  private async deleteMe(): Promise<boolean> {
    return await this.delete<boolean, "">("");
  }
  //#region private
}
```

grazie al lavoro fatto in precedenza, questa classe risulta essere molto semplice:

I metodi "privati" fungono da interpreti delle chiamate, all'interno di questi metodi si potrebbero mettere dei controlli di validità per esempio controllare che quando chiamo `registerMe` ci sia almeno un nickname con 3 caratteri, ma la parte interessante riguarda il costruttore che è definito come privato.
Definendo un costruttore come "privato" significa che all'infuori della classe stessa non può essere chiamato e in poche parole non si può istanziare la classe `MeController` all'infuori di questo file.
Perché questo? Sempre perché siamo pigri e non vogliamo instanziare questa classe a mano tutte le volte che ci serve...

Diamo uno sguardo a questo metodo statico: 

```ts
public static registerMe: MeController["registerMe"] = (...args) => new MeController().registerMe(...args);
```

- `public` indica che questo metodo è accessibile da altri punti della nostra applicazione
- `static` indica che non è necessario istanziare la classe ma si può accedere al metodo semplicemente con `MeController.registerMe`
- `:MeController["registerMe"]` indica che questo metodo è identico a quello "privato"
- `(...args)` prende tutti gli argomenti che arrivano nell'ordine in cui arrivano e li mette in un Array
- ` => ` abbiamo già visto che è la definizione di una funzione
- `new MeController()` crea una istanza della classe MeController
- `.registerMe(...args)` chiama il metodo privato `registerMe` passandogli tutti gli argomenti che ho ricevuto prima nello stesso identico ordine

gli altri metodi non hanno argomenti quindi non serve mettere `...args`

### il nostro primo Web Component

A questo punto il nostro Controller è completo, modifichiamo `BgsJoinComponent` in modo da renderlo utile:

modifichiamo il template, apriamo il file `bgs-join.template.html` e ci mettiamo questo:

```html
<style>
  #registered.hidden,
  #notRegistered.hidden { display: none; }
</style>
<div id="notRegistered">
  Non risulti registrato, inserisci qui il tuo nick name:
  <form id="registerForm" method="POST" action="#">
    <input type="text" name="nickname" />
    <button type="submit">Registrati</button>
  </form>
</div>
<div id="registered" class="hidden">
  Ciao! <span id="nickname">nickname</span>
  <button id="logout">Esci</button>
</div>
<span id="errorMessage"></span>
```

abbiamo quindi aggiunto un [form] per la registrazione con una casella di testo e un bottone, abbiamo aggiunto anche un "placeholder" per il `nickname` da mostrare quando la registrazione andrà a buon fine. Da notare la definizione di stile che nasconde il div#registered e mostra l'altro come comportamento di default.
Ora andiamo a creare nel componente alcuni piccoli aiuti per ritrovare questi pezzi di DOM:
nel file `bgs-join.component.ts` aggiungiamo:

```ts
  // ...
export class BgsJoinComponent extends HTMLElement {
  // ...
  get #elNotRegistered() { return this.querySelector<HTMLDivElement>("#notRegistered")!; };
  get #elRegistered() { return this.querySelector<HTMLDivElement>("#registered")!; };
  get #elInput() { return this.querySelector<HTMLInputElement>("input")!; };
  get #elNickname() { return this.querySelector<HTMLSpanElement>("#nickname")!; };
  get #elRegisterForm() { return this.querySelector<HTMLFormElement>("#registerForm")!; };
  get #elLogout() { return this.querySelector<HTMLButtonElement>("#logout")!; };
  get #elErrorMessage() { return this.querySelector<HTMLSpanElement>("#errorMessage")!; }
  // ...
}
```

Questo codice definisce delle property per la classe, le definisce [private] (iniziano per `#`), e ne definisce solo il `getter` ([get]). Il fatto di definire solo il getter trasforma questa property in readonly.
Non avrei potuto allora usare la parolina `readonly` così `readonly #elInput = this.querySelector<HTMLInputElement>("input")!;` ?
Sì ma non avrebbe funzionato in quanto l'assegnazione `= this.querySelector<...` avviene immediatamente prima dell'istruzione `this.innerHTML = template;` che si trova nel costrutture e quindi il risultato della chiamata a `querySelector` sarebbe un bel `null`!
Definire il getter di una property per andare a leggere il DOM, inoltre, ci consente di avere la certezza di agganciare l'istanza dell'elemento del DOM che attualmente esiste (se esiste).

> NOTA: Per convenzione metto un prefisso `el` prima del nome così da ricordarmi che quella property va a prendere un elemento del DOM.

Ora definiamo alcune property che ci servono come valori da usare successivamente:

```ts
import { PlayerDto } from "@dto/player.dto/player.dto";
import { ResponseError } from "../../api/baseController";
import { MeController } from "../../api/resources/me.controller";
import { cookieparser } from "../../tools/cookieparser";
import template from "./bgs-join.template.html?raw";

export class BgsJoinComponent extends HTMLElement {
  // ...
  #cookie: Record<string, string> = {}; // ci serve per mappare i cookie
  #imRegistered: boolean = false; // ci serve per salvarci lo stato se sono registrato oppure no
  #playerInfo: PlayerDto = { id: 0, isPlaying: false, nickname: "" }; // queste sono le informazioni del giocatore
  #errorMessages: Array<string> = []; // ci serve per mostare eventuali messaggi di errore
  // ...
}
```

ora definiamo alcuni metodi asincroni per associare le operazioni del controller a quelle del componente:

```ts
  // ...
export class BgsJoinComponent extends HTMLElement {
  // ...
 
  //#region controller bindings
  async #loadMe() {
    this.#errorMessages = [];
    try {
      const resp = await MeController.getMe();
      this.#imRegistered = true;
      this.#playerInfo = resp!;
    } catch (err) {
      if (err instanceof ResponseError && err.status === 404) {
        // utente non trovato
        this.#imRegistered = false;
        this.#errorMessages = [err.body.message];
      } else {
        console.error(err);
      }
    }
  }
  async #registerMe() {
    const nickName = this.#elInput.value;
    this.#errorMessages = [];
    try {
      const resp = await MeController.registerMe(nickName);
      this.#imRegistered = true;
      this.#playerInfo = resp;
    } catch (err) {
      if (err instanceof ResponseError && err.status === 400) {
        // esiste già:
        this.#imRegistered = false;
        this.#errorMessages = [err.body.message];
      } else {
        console.error(err);
      }
    }
  }
  async #deleteMe() {
    this.#imRegistered = false;
    try {
      await MeController.deleteMe();
    } catch (err) {
      console.error(err);
    }
  }
  //#endregion

  // ...
}
```

Cos'è `try ... catch` ? Si tratta di una direttiva che diamo all'interprete del linguaggio per dirgli di non interrompere il flusso del programma in caso di eccezioni (`try`) ma di gestirlo (`catch`). Visto che il controller solleva eccezioni se ad esempio non trova l'utente o se l'utente già esiste, Questo meccanismo ci consente di capire cosa è successo. Se ad esempio nel metodo `registerMe` passiamo un nome utente già presente verrà sollevata una eccezione di tipo `ResponseError`, testabile con l'if `err instanceof ResponseError` e con status `400`, in quel caso mettiamo il messaggio di errore nella variabile che ci siamo costruiti in precedenza.

Abbiamo quasi finito, ci manca di agganciare gli eventi (le cose che succedono quando l'utente lavora con la pagina) dei vari bottoni:

```ts
  //#region events management
  #attachEvents() {
    this.#elRegisterForm.addEventListener("submit", this.#submit);
    this.#elLogout.addEventListener("click", this.#clickLogout);
  }
  #detachEvents() {
    this.#elRegisterForm.removeEventListener("submit", this.#submit);
    this.#elLogout.removeEventListener("click", this.#clickLogout);
  }

  #clickLogout = () => {
    this.#deleteMe().finally(() => this.render());
  }

  #submit = (event: SubmitEvent) => {
    event.stopImmediatePropagation();
    event.stopPropagation();
    event.preventDefault();

    this.#registerMe().finally(() => this.render());
  };
  //#end region
```

### Un po' di teoria sulle funzioni

da notare che le funzioni `#clickLogout` e `submit` sono definite come `arrow function` e non come metodi. Il motivo riguarda il tema dello **scope** delle funzioni, un argomento un po' complicato che, per quanto riguarda questo caso, possiamo riassumere così:

Immaginiamo che quando una funzione javascript viene chiamata gli venga obbligatoriamente passato un argomento prima di tutti gli altri che è il valore da dare alla parolina chiave `this`.
Quando noi chiamiamo quella funzione direttamente dall'istanza della classe che la definisce, il valore che viene dato a `this` è esattamente l'istanza di quella classe.
Se noi invece chiamiamo la funzione "indirettamente" ovvero per riferimento, allora il `this` non è più l'istanza della classe ma rimane `undefined`, faccio un esempio (che trovate [QUI](https://www.typescriptlang.org/play?#code/MYGwhgzhAEAqCmEAu0DeAoaXoDsCWwA1tALzQBEA6gPYBOIAJuQNybYRgCeAEvCCNQAUOagFt4AfgBc0ZLTw4A5gEo0bbNmDUcEaiHgA6AYsEADXv2rQAJKhHjoEidCQALPBAkH8RAL4BCU2VWDV90MPQtHRQAB1JceAB3OEQkQWDI7WRcAmIycgBZam0WTOjoUU4AZS4LAXiYgw4ePgFWdEbmuqEMztrWoXIABTwYmOpyDPRKmpbLdNYZ-ssDYDB+QVQcohlC4pxyaF8MpbmBVfWQQRiAGgohsBj4eRFJ9tPug0eYkE5rk+qy3O31+1zuAG1hiAAK5ICYAXQyQA) funzionante):

```ts
class Test {
    nick = "World";
    sayHello(nome?: string) {
        console.log(`Hello ${nome ?? this?.nick}!`);
    }
}

const p = new Test();
const nick = "Moon";
const mySayHello = p.sayHello;

p.sayHello(); // "Hello World!"
p.sayHello("Pippo"); // "Hello Pippo!"

mySayHello(); // "Hello undefined"
```

in Javscript le funzioni possono essere infatti chiamate specificando esplicitamente quale valore dare al `this` per esempio, mantenendo la classe precedente possiamo scrivere:

```ts
mySayHello.call({ nick: "Moon" }); // "Hello Moon!"
mySayHello.call(p, "Paperino"); // "Hello Paperino!"
mySayHello.apply(p); // "Hello World!"
mySayHello.apply(p, ["Pluto"]); // "Hello Pluto!"
```

> NOTA: per i dettagli riguardo a `call` ed `apply` vi rimando alla guida di MDN: [MDN:call], [MDN:apply], la principale differenza tra call ed apply è la metodologia con cui si possono passare gli altri paramtri alla funzione.

Quando ci registriamo alle nofiche degli eventi della pagina tramite il metodo `addEventListener`, dobbiamo passare come parametro di **callback** (che significa "funzione di ritorno") il **riferimento** alla funzione che vogliamo eseguire. Così facendo però abbiamo visto che perderemmo il riferimento all'istanza della classe corrente e quindi siamo obbligati a "salvarcela". Prima dell'avvento delle "arrow function" questo "salvataggio" lo si faceva attraverso la chiamata al metodo `bind` delle funzioni ([MDN:bind]), ora grazie alle funzioni freccia viene fatto in automatico dal linguaggio, ossia il `this` utilizzato all'interno della funzione freccia sarà SEMPRE quello che ci si aspetta che nel caso di funzioni in una classe sarà l'istanza di tale classe.

Proseguiamo con la nostra analisi del codice:

```ts
  //#region events management
  #attachEvents() {
    this.#elRegisterForm.addEventListener("submit", this.#submit);
    this.#elLogout.addEventListener("click", this.#clickLogout);
  }
```

questo metodo privato aggancia rispettivamente l'evento "submit" del form e l'evento "click" del bottone di logout
non registro l'evento click del bottone di registrazione in quanto è definito con `type="submit"` all'interno del form e quindi sarà lui a chiamare l'evento `submit` e quindi è sufficiente registrarsi a quest'ultimo.

```ts
  #detachEvents() {
    this.#elRegisterForm.removeEventListener("submit", this.#submit);
    this.#elLogout.removeEventListener("click", this.#clickLogout);
  }
```

questo pezzo di codice fa l'esatto opposto di quello precedente, per evitare di avere problemi di performance chiamate `memory leak`

```ts
  #clickLogout = () => {
    this.#deleteMe().finally(() => this.render());
  }
```

Questo codice chiama la funzione asincrona `#deleteMe` e, al suo rientro, qualunque sia il risultato (questo significa `finally`) eseguirà la funzione freccia la quale a sua volta chiama il metodo `render` (che vedremo tra poco)

```ts
  #submit = (event: SubmitEvent) => {
    event.preventDefault();
    event.stopImmediatePropagation();

    this.#registerMe().finally(() => this.render());
  };
  //#end region
```

questo metodo invece dapprima blocca qualsiasi tentativo di inviare dati al server (comportamento di default del tag FORM e quindi prevenuto chiamando `preventDefault`) o qualsiasi altra esecuzione di codice agganciata a questo evento (`stopImmediatePropagation`)

Aggiungiamo ora la parte del componente che ne definisce il ciclo di vita (lifeCycle):

### Ciclo di vita del nostro componente

```ts
  //#region Component lyfecycle
  constructor() { // questo è il costruttore e viene chiamato dal browser quando ha bisogno aggiungere questo componente al DOM
    super();
    this.innerHTML = template;
    this.#cookie = cookieparser();
    this.#playerInfo.nickname = this.#cookie["player.nickname"] ?? "";
  }

  connectedCallback() { // Questo metodo viene chiamato quando viene agganciata l'istanza del componente al DOM ossia quando "diventa usabile"
    this.#attachEvents();
    if (this.#playerInfo.nickname != "") {
      this.#loadMe().finally(() => this.render());
    }
  }

  disconnectedCallback() { // Questo metodo viene chiamato quando viene sganciata l'istanza del componente al DOM ossia quando muore
    this.#detachEvents();
  }
  //#endregion
```

> NOTA: la funzione `cookieparser` va creata nella cartella `src/tools` creando il file `cookieparser.ts` con questo codice:
> 
> ```ts
> export function cookieparser(): Record<string, string> {
>   return document.cookie.split(";").map(cookie => cookie.trim().split("=")).reduce((aggr, elem) => { return { ...aggr, [elem[0]]: elem[1] }; }, {});
> }
> ```

Nel costruttore leggiamo i cookie e ricaviamo il nickname, se questo non c'è ancora mettiamo stringa vuota (il simbolo `??` dice: "se il valore alla sinistra è null o undefined allora usa il valore a destra" si chiama in gergo [`Nullish coalescing operator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)).

La funzione `connectedCallback` viene eseguita dal browser appena il motore di render aggancia l'istanza corrente di questo componente al DOM (ossia lo disegna nella pagina), qui abbiamo accesso a tutti gli elementi del DOM e di questo componente. Ci registriamo quindi agli eventi e facciamo la chiamata alla `getMe` cosicché se sono registrato me lo mostra.

La funzione `disconnectedCallback` semplicemente rimuove la registrazione agli eventi in quanto non più necessaria. Come detto prima è importantissimo ricordarsi di farlo per evitare problemi di performance anche piuttosto evidenti.

### la funzione di render

Veniamo quindi alla funzione di render, funzione che si occuperà di aggiornare gli elementi del DOM di questo componente basandosi sullo stato del componente:

```ts
render() {
  if (this.#imRegistered) {
    this.#elNotRegistered.classList.add("hidden");
    this.#elRegistered.classList.remove("hidden");
  } else {
    this.#elNotRegistered.classList.remove("hidden");
    this.#elRegistered.classList.add("hidden");
  }

  this.#elInput.value = this.#playerInfo.nickname;
  this.#elNickname.innerHTML = this.#playerInfo.nickname;
  this.#elErrorMessage.innerHTML = this.#errorMessages.join("<br />");

}
```

La prima cosa che facciamo è controllare se siamo registrati o no, se lo siamo allora nascondiamo il `div#notRegistered` e mostriamo il `div#registered`, altrimenti facciamo il viceversa.
Per mostrare/nascondere elementi aggiungo o rimuovo la classe `hidden` dall'elemento, questo perché abbiamo definito nello stile che tale classe debba impostare a `none` l'attributo di stile `display`.

Impostiamo quindi il valore della textbox al valore presente in `#playerInfo.nickname`, lo mettiamo anche al posto del placeholder del saluto ed infine mettiamo tutti i messaggi che ci sono attaccati uno di seguito all'altro (`join`) ma separandoli con un `<br />` che in HTML rappresenta un **line-break** ossia una interruzione di riga.

## Esecuzione

Se abbiamo terminato con successo tutti i passaggi possiamo provare ad eseguire l'applicazione per vedere se funziona.
eseguiamo `pnpm start` nella cartella server e `pnpm run dev` in client.
Apriamo il browser e andiamo alla pagina <http://localhost:8080/> dovremmo ottenere qualcosa di simile a questo:

![Immagine 1](./image_001.png)

inseriamo un NickName e clicchiamo su "Registrati"

![Immagine 1](./image_002.png)

Ora possiamo provare con un altro browser a mettere lo stesso nickname e dovrebbe dare errore. Non dovrebbe invece avere problemi utilizzando un nickname diverso.

Nella prossima lezione aggiungeremo la lista dei giocatori attivi e cominceremo a studiare un po' le regole del gioco.

<!-- Bibliografia -->

[OOP.Ereditarietà]: https://it.wikipedia.org/wiki/Programmazione_orientata_agli_oggetti#Ereditariet%C3%A0
[SPA]: https://developer.mozilla.org/en-US/docs/Glossary/SPA
[CORS]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
[form]: https://developer.mozilla.org/en-US/docs/Learn/Forms
[private]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_properties
[get]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get
[MDN:call]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call
[MDN:apply]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply
[MDN:bind]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind
