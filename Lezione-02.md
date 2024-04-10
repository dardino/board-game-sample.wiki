
# Lezione 2 - Prendiamo confidenza

Iniziamo a far comunicare il client con il server

## Anatomia di un URL

Questo capitolo è propedeutico al lavoro che andremo a fare, è importante capire bene come è composto un URL per poter comunicare tra client e server

un URL completo ha una forma come questa:

```text
https://www.example.com:80/folder/subfolder?queryParam1=value1&queryParam2=value2#hashtag
```

![Anatomia di un URL](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL/mdn-url-all.png)

le parti dell'URL importanti da saper riconoscere in questa lezione sono:

- `Scheme` che useremo come `http` o `ws` (vedremo in seguito questo schema legato ai [WebSockets])
- `Domain Name` che per noi sarà sempre `localhost`
- `Port` grazie alla quale possiamo accedere ai due host client e server facendoli girare contemporaneamente sulla stessa macchina
- `path to the file` che vedremo più avanti quando inizieremo a far dialogare il client con il server e che vedremo ancora meglio parlando del `routing`

per ulteriori dettagli vi rimando alla guida [MDN:URL]

## Configurazione client

Un'applicazione Web, sia essa Client o Server sarà disponibile ad un URL preciso, generalmente `https://www.example.com:80` per i siti web (la porta 80 è la porta di default e può quindi essere omessa), a volte può capitare che l'applicazione debba funzionare in una cartella dello stesso sito esempio: <https://www.example.com/myapp>.
In questo caso la cartella `myapp` è chiamata **basepath**, noi per semplicità non useremo basepath diversi da `/`

Come abbiamo visto nella [Lezione 1] le nostre due applicazioni web gireranno sul dominio `localhost` (che corrisponde alla nostra macchina locale) ma su due porte HTTP differenti: la `3000` per il server e la `5173` per il client.
Poiché la porta 5173 è difficile da ricordare andremo a rimpiazzarla con la `8080` così che risulterà più facile da memorizzare in quanto si tratta storicamente di una porta per siti internet in via sviluppo:

nella cartella `client` andiamo ad aggiungere un file chiamato `vite.config.ts` ed inseriamo questo contenuto:

```ts
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    port: 8080,
  },
});
```

lanciando nuovamente l'applicazione client ed aprendo il browser questa volta dovremmo poterla vedere a questo indirizzo: <http://localhost:8080/>

### Opzionale: Avviare client e server contemporaneamente

Per avviare i server contemporaneamente possiamo aprire due terminali ed eseguire i due comandi di start oppure utilizzare un pacchetto che ci consente di far partire due processi contemporaneamente

Essendo questo passaggio opzionale non mi soffermo troppo.
Il pacchetto in questione si chiama [concurrently], eseguiamo dalla root del workspace il comando per installarlo:

```bash
pnpm i -D -w concurrently
```

>*NOTA*: l'opzione `-w` forza l'installazione del pacchetto nella cartella principale del workspace, questo perché ci serve a livello radice.

Ora andiamo a modificare il `package.json` principale nella sezione `scripts` che diventerà così:

```json
"scripts": {
  "start:client": "cd client && pnpm run dev",
  "start:server": "cd server && pnpm start:dev",
  "start": "pnpm concurrently --kill-others \"pnpm start:server\" \"pnpm start:client\""
}
```

eseguendo quindi il comando `pnpm start` dovremmo poter accedere correttamente ad entrambe le pagine web: <http://localhost:3000/> e <http://localhost:8080/>

Il framework [NestJS] ci consente di scrivere il codice in 2 classi distinte: `Controller` e `Service`

## Struttura delle cartelle

al momento la struttura (parziale) del progetto server è questa:

```text
│...
├─> src
│   ├ app.controller.spec.ts
│   ├ app.controller.ts
│   ├ app.module.ts
│   ├ app.service.ts
│   └ main.ts
├─> test
│...
```

tutto il codice che scriveremo noi andrà inserito all'interno della cartella `src` (abbreviazione di "source" che significa "sorgente")

cominciamo a fare qualche modifica di pulizia:

1. creiamo una folder all'interno di src che chiameremo `me`
2. all'interno di questa folder spostiamo i file `app.controller.spec.ts`, `app.controller.ts` e `app.services.ts`
3. li rinominiamo rispettivamente `me.controller.spec.ts`, `me.controller.ts` e `me.services.ts`
   >NOTA: il sistema di refactor automatico di vscode vi chiederà se volete aggiornare anche i relativi import: fatelo

ora modifichiamo i file:

```ts
// me.services.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class MeService {
getMe(): string {
    return 'Hello World!';
  }
}
```

```ts
// me.controller.ts
import { Controller, Get } from '@nestjs/common';
import { MeService } from './me.service';

@Controller('me')
export class MeController {
  constructor(private readonly meService: MeService) {}

  @Get()
  getMe(): string {
    return this.meService.getMe();
  }
}
```

```ts
// me.controller.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { MeController } from './me.controller';
import { MeService } from './me.service';

describe('MeController', () => {
  let meController: MeController;

  beforeEach(async () => {
    const app: TestingModule = await Test.createTestingModule({
      controllers: [MeController],
      providers: [MeService],
    }).compile();

    meController = app.get<MeController>(MeController);
  });

  describe('root', () => {
    it('should return "Hello World!"', () => {
      expect(meController.getMe()).toBe('Hello World!');
    });
  });
});
```

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { MeController } from './me/me.controller';
import { MeService } from './me/me.service';

@Module({
  imports: [],
  controllers: [MeController],
  providers: [MeService],
})
export class AppModule {}
```

ora la struttura dovrebbe essere questa:

```text
│...
├─> src
│   ├─> me
│   │   ├ me.controller.spec.ts
│   │   ├ me.controller.ts
│   │   ├ me.service.ts
│   ├ app.module.ts
│   └ main.ts
├─> test
│...
```

## Creazione endpoint di Welcome nel Server

avrete notato che ho modificato il file `me.controller.ts` aggiungendo al decoratore un prefisso `me`, questo fa sì che ora, per vedere la scritta "Hello World!" dovremo andare all'URL <http://localhost:3000/me> invece dell'originale, vediamo nel dettaglio nel prossimo capitolo

### Modifichiamo il controller

Il controller serve per assegnare ad un path specifico un blocco di codice da eseguire, aprendo per esempio il file `me.controller.ts` vediamo quanto segue:

```ts
import { Controller, Get } from '@nestjs/common';
import { MeService } from './me.service';

@Controller('me')
export class MeController {
  constructor(private readonly meService: MeService) {}

  @Get()
  getMe(): string {
    return this.meService.getMe();
  }
}
```

cerchiamo di interpretare questa parte di codice

```ts
import { Controller, Get } from '@nestjs/common';
import { MeService } from './me.service';
```

queste due righe di codice rientrano in quel tema che riguarda i **moduli** ossia un metodo per dividere il codice in più file ed esportare solo parti di esso: variabili, funzioni, classi ecc... cosicché possano essere accessibili tramite relati `import` in altri file.
in Typescript, ogni file che ha almeno un'istruzione `import` o `export` viene considerato un **modulo**. In questo caso stiamo dicendo che vogliamo usare le funzioni `Controller` e `Get` del modulo `@nestjs/common` messe a disposizione dal framework che stiamo utilizzando e vogliamo anche la classe `MyService` dal modulo locale `./me.service`.
Importante notare che se il modulo richiesto è di un pacchetto "esterno" il relativo import avrà un "path" *assoluto*, i moduli interni che definiamo noi nei singli file invece hanno un "path" *relativo* (iniziano con `./` o `../`)

```ts
@Controller('me')
```

questa riga di codice è una chiamata al **Decoratore** `Controller` ossia una funzione del framework che aggiunge informazioni importanti alla **classe** che sta per essere definita e che la identificheranno come **Controller**.
Una classe Controller è una classe in grado di rispondere a specifiche chiamate HTTP basandosi su precise combinazioni di `Path` e `HTTP Method`

Quando abbiamo creato il progetto non veniva passato alcun parametro a questa classe, essa infatti rispondeva al `basepath` dell'applicazione (nel nostro caso `/` che tradotto in URL diventa `http://localhost:3000/`)
Dopo la nostra modifica l'applicazione non ha più nulla da eseguire chiamando il base path e quindi restituisce un errore.
Come spiegato in precedenza il nostro messaggo di benvenuto verrà invece restituito navigando nell'url <http://localhost:3000/me>

```ts
export class MeController {
  // ...
}
```

questo blocco definisce la nostra classe che fungerà da **Controller**, ricordo che in una applicazione ci saranno molte classi controller ed è quindi importante organizzarle con cura sia per quanto riguarda la nomenclatura sia per quanto riguarda la struttura delle cartelle.

```ts
  constructor(private readonly meService: MeService) {}
```

qusta riga di codice definisce la funzione "costrutture" della classe ossia la funzione che viene chiamata quando viene costruita una istanza di questa classe (vedi [Wiki:Costruttore]).
Questo costruttore riceve come parametro una variabile chiamata `meService` definita come tipo `MeService`, privata ed in sola lettura. Questo lo chiameremo **servizio** `meService`.
Questo è possibile grazie ad un sistema di gestione delle dipendenze chiamata [dependency injection], tema importante che analizzeremo in un altra lezione.

```ts
  @Get()
  getMe(): string {
    return this.meService.getMe();
  }
```

Il codice qui sopra è un **metodo** (funzione) del Controller
Il decoratore `@Get()` indica che questo metodo gestisce le richieste **HTTP GET** al percorso specificato, che in questo caso è il percorso radice (`/me`) poiché non è stato fornito alcun percorso aggiuntivo.

Il metodo `getMe()` restituisce una stringa. Chiama e restituisce il risultato del metodo `getMe()` dal servizio `meService`.
Questo servizio è quello che viene iniettato nel controller attraverso il costruttore visto in precedenza.

In sintesi, quando si effettua una richiesta GET al percorso specificato, viene chiamato il metodo `getMe()` che a sua volta chiama il metodo `getMe()` del servizio `meService` e ne restituisce il risultato.

ora proviamo a costruire un metodo che incrementi il valore di un counter ogni volta che viene chiamato

per fare questo creiamo in `meService` la seguente funzione (o metodo):

```ts
// ...
export class MeService {
  // ...
  private counter = 0;
  getCounter(): number {
    return this.counter++;
  }
  // ...
}
```

nel controller aggiungiamo un nuovo **endpoint**

```ts
// ...

@Controller('me')
export class MeController {
  // ...
  @Get('counter')
  getCounter(): number {
    return this.meService.getCounter();
  }
  // ...
}
```

### Facciamo un po di Testing

navighiamo ora dal browser nella pagina <http://localhost:3000/me/counter>; questa risponderà con un numero che all'inizio è 0 ma che ad ogni refresh della pagina viene incrementato di una unità.

creiamo quindi anche un metodo nel servizio che resetta il counter:

```ts
// me.service.ts
import { Controller, Delete, Get } from '@nestjs/common';
// ...
export class MeService {
  // ...
  deleteCounter(): void {
    this.counter = 0;
  }
  // ...
}

// me.controller.ts
// ...
@Controller('me')
export class MeController {
  // ...
  @Delete('counter')
  deleteCounter(): void {
    return this.meService.deleteCounter();
  }
  // ...
}
```

come si può notare in questo pezzetto di codice non usiamo più il decoratore `@Get()` ma introduciamo un ulteriore decoratore: `@Delete()`
questo decoratore indica che il metodo immediatamente successivo gestisce le richieste **HTTP DELETE**, come dicevo non cambia il path che rimane `/me/counter` ma cambia il **method** (vedi [HTTP Methods]) che passa da `GET` a `DELETE`. da browser non è facile verificare il funzionamento di metodi HTTP differenti da `GET` in quanto il browser, per sua natura, esegue il caricamento delle pagine esclusivamente in GET. Tutti gli altri metodi HTTP possono essere usati solo tramite chiamate interattive nella pagina web usando javascript o il tag `<form method="...">`. NestJS però ci ha già configurato un sistema semplice per testare il nostro codice sfruttando librerie di testing automatico create appositamente.
Apriamo il file `me.controller.spec.ts` e aggiungiamo questo codice:

```ts
describe('MeController', () => {
  // ...
  describe('counter', () => {
    it('il contatore deve incrementare e deve resettarsi', () => {
      // la prima volta che chiamo getCounter il risultato deve essere 0
      expect(meController.getCounter()).toBe(0);
      // la seconda volta che chiamo getCounter il risultato deve essere 1
      expect(meController.getCounter()).toBe(1);
      // questo metodo se funziona deve riportare il counter a 0
      expect(meController.deleteCounter());
      // quindi se lo richiamo deve restituire 0
      expect(meController.getCounter()).toBe(0);
    });
  });
  // ...
});
```

per controllare quindi che tutto funzioni possiamo eseguire questo comando da terminale:

```bash
cd server
pnpm test
```

se abbiamo scritto tutto bene otterremo questo risultato:

```bash
PASS  src/me/me.controller.spec.ts
  MeController
    root
      ✓ should return "Hello World!" (10 ms)
    counter
      ✓ il contatore deve incrementare e deve resettarsi (2 ms)

Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        1.392 s, estimated 2 s
Ran all test suites.
```

il funzionamento dei test sarà argomento di un'altra lezione, per il momento accontentiamoci del fatto che funzionano.

## Riepilogo

In questa lezione abbiamo cominciato a prendere confidenza con la parte server, abbiamo capito come intervengono i Controller, come si possono aggingere funzionalità ai servizi e come poter testare queste funzionalità senza utilizzare il browser.
Nella prossima lezione cominceremo a progettare un piccolo gestore per registrare i giocatori.

<!-- Link Mapper -->
[concurrently]: https://github.com/open-cli-tools/concurrently
[NestJS]: https://docs.nestjs.com/
[MDN:URL]: https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL
[Lezione 1]: ./Lezione-01.md
[WebSockets]: https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
[Wiki:Costruttore]: https://it.wikipedia.org/wiki/Costruttore_(informatica)
[dependency injection]: https://it.wikipedia.org/wiki/Dependency_injection
[HTTP Methods]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
