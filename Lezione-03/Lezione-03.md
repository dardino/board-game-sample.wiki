# Lezione 3 - Sporchiamoci le mani

## Accenni di teoria dalla lezione precedente

Nella lezione precedente abbiamo sfruttato alcune funzionalità senza però aver visto di cosa si tratta.

### Pattern

Introduciamo il concetto di **Design Pattern**.

Da wikipedia:
> **Pattern** è un termine inglese, di uso diffuso, che significa "disposizione". Tuttavia viene utilizzato per descrivere, a seconda del contesto, un "disegno, modello, schema, schema ricorrente, struttura ripetitiva" e, in generale, può essere utilizzato per indicare la ripetizione di una determinata sequenza all'interno di un insieme di dati grezzi oppure la regolarità che si osserva nello spazio e/o nel tempo.

Quando si tratta di informatica si parla più specificatamente di **Design Pattern** ossia un "modello di progettazione", una soluzione generale e riutilizzabile a un problema comune nell'ambito dello sviluppo software.
È un approccio consolidato e collaudato per risolvere determinati tipi di problemi che si presentano frequentemente durante lo sviluppo di software.

I design pattern forniscono una guida su come organizzare e strutturare il codice in modo **efficiente**, promuovendo la **modularità**, la **flessibilità** e la **manutenibilità** del software.
Sono considerati delle "best practice" perché rappresentano soluzioni che sono state *testate e validate nel tempo da esperti di programmazione*.

I design pattern possono essere applicati a diversi livelli di un'applicazione, come l'architettura generale, la struttura delle classi, la gestione dei dati, la gestione degli errori e molti altri aspetti del software.

I design pattern sono uno strumento potente per migliorare la qualità e l'efficienza del codice, ma è importante utilizzarli in modo appropriato e consapevole, adattandoli alle specifiche esigenze del progetto.

### Singleton

Nella scorsa lezione abbiamo detto che un dato controller viene istanziato iniettandogli istanze di altre classi chiamate "servizi", non ci interessa sapere chi le istanzia ma è importante sapere come o meglio che caratteristiche avranno le istanze iniettate.
Prendiamo ad esempio il **counter** che abbiamo creato.
Ipotiziamo di avere due persone che accedono contemporaneamente a alla funzione `getCounter`, la prima che arriva riceverà `0` come valore mentre la seconda riceverà `1` e così via per ogni chiamata si riceverà un numero sempre maggiore ma che non è necessariamente successivo al precedente.
Per fare questa prova provate ad aprire 2 browser diversi, ad esempio Chrome, Edge o Firefox quindi andate nella pagina del counter in tutti i browser aperti e vedrete questo risultato.

Questo comportamento ci dice una cosa fondamentale dei servizi ossia che vengono istanziati una e una sola volta, vengono quindi poi usati sempre come stessa singola istanza.

Questo modo di funzionare di una classe si chiama `Singleton` ossia un design pattern che è un modo per garantire che una classe abbia una sola istanza e fornisca un punto di accesso globale a tale istanza.

In NestJS è comunque possibile definire un servizio che non sia un `Singleton` a livello di intera applicazione ma **per REQUEST** ossia ogni richiesta creerà un'istanza diversa di quel servizio, questo è utile ad esempio se si vuole creare un servizio che restituisca informazioni legate all'utente corrente e non a tutti.

## Progettiamo la gestione dei giocatori

Faremo una gestione dei giocatori molto semplice, ignorando volontariamente tutte le questioni relative alla sicurezza. Non ci appoggeremo per il momento a nessun Database ma faremo tutto in memoria, quando il server viene spento si ricomincia da capo.

Cosa ci serve:

- un servizio che gestisca tutti i giocatori connessi
  - deve darmi la lista
  - deve ridarmi il totale dei giocatori connessi
  - deve trovarmi un giocatore in base ad un NickName (per il momento lo usiamo come ID)
  - deve aggiungere un giocatore se non esiste
  - la lista deve poter essere ripulita
  - devo poter eliminare un giocatore se conosco il suo nickname
- un controller che mi faccia inserire tra i giocatori connessi tramite un nick name

come al solito spostiamoci nella cartella `server` ed eseguiamo questo comando:

```bash
nest generate service players
```

Come noterete questo comando ha creato una cartella `players` all'interno di `src` con 2 files: `players.service.ts` e `players.service.spec.ts`

> NOTA: Tutti i file che terminano con `.spec.ts` sono file che contengono test automatizzati, non verranno inclusi nell'applicazione finale.

Apriamo il file `players.service.spec.ts` ed iniziamo a simulare alcune operazione che potrebbero avvenire nella nostra applicazione, prendiamo spunto dalla lista fatta poco fa riguardo al servizio che gestisce i giocatori e partiamo dal primo punto:

### deve darmi la lista dei giocatori

creiamo una nuova classe per descrivere un giocatore usando il comando:

```bash
nest generate class entities/player.dto
```

apriamo il file `player.dt.ts` appena generato ed andiamo a descrivere alcune proprietà:

```ts
/**
 * Rappresenta un oggetto di trasferimento dati (DTO) per un giocatore.
 */
export class PlayerDto {
  /**
   * Identificatore del giocatore.
   */
  public id: number;

  /**
   * Nickname del giocatore.
   */
  public nickname: string;

  /**
   * Indica se il giocatore sta giocando o meno.
   */
  public isPlaying: boolean;

  /**
   * Crea una nuova istanza di PlayerDto.
   * @param id - L'identificatore del giocatore.
   * @param nickname - Il nickname del giocatore.
   * @param isPlaying - Indica se il giocatore sta giocando o meno.
   */
  constructor(id: number, nickname: string, isPlaying: boolean) {
    this.id = id;
    this.nickname = nickname;
    this.isPlaying = isPlaying;
  }
}
```

ora nel servizio aggiungiamo un metodo definito così:

```ts
import { Injectable } from '@nestjs/common';
import { PlayerDto } from '../entities/player.dto/player.dto';

@Injectable()
export class PlayersService {
  async getAllPlayers(): Promise<PlayerDto[]> {
    throw new Error('Method not implemented.');
  }
}
```

per il momento non lo implementiamo ed andiamo a descrivere i nostri test così da poter lavorare più comdamente, apriamo il file `players.service.spec.ts` ed aggiungiamo quanto segue subito dopo il test già esistente:

```ts
describe('PlayersService', () => {
  
  // ...

  it('deve restituire una lista vuota', async () => {
    const playerList = await service.getAllPlayers();
    expect(playerList).toBeInstanceOf(Array);
    expect(playerList.length).toEqual(0);
  });
});
```

proviamo ad eseguire il test:

```bash
pnpm test
```

otteremo questi errori:

```bash
FAIL  src/entities/player.dto/player.dto.spec.ts
  ● Test suite failed to run

    src/entities/player.dto/player.dto.spec.ts:5:12 - error TS2554: Expected 3 arguments, but got 0.

    5     expect(new PlayerDto()).toBeDefined();
                 ~~~~~~~~~~~~~~~

      src/entities/player.dto/player.dto.ts:26:15
        26   constructor(id: number, nickname: string, isPlaying: boolean) {
                         ~~~~~~~~~~
        An argument for 'id' was not provided.

 PASS  src/me/me.controller.spec.ts
 FAIL  src/players/players.service.spec.ts
  ● PlayersService › deve restituire una lista vuota

    Method not implemented.

       5 | export class PlayersService {
       6 |   async getAllPlayers(): Promise<PlayerDto[]> {
    >  7 |     throw new Error('Method not implemented.');
         |           ^
       8 |   }
       9 | }
      10 |

      at PlayersService.getAllPlayers (players/players.service.ts:7:11)
      at Object.<anonymous> (players/players.service.spec.ts:20:38)

Test Suites: 2 failed, 1 passed, 3 total
Tests:       1 failed, 3 passed, 4 total
Snapshots:   0 total
Time:        2.568 s
Ran all test suites.
 ELIFECYCLE  Test failed. See above for more details.
```

questo significa che i test stanno lavorando bene e che ora dobbiamo sistemare le cose.
Partiamo dal primo errore nel file `player.dto.spec.ts` e modifichiamo il test così:

```ts
import { PlayerDto } from './player.dto';

describe('PlayerDto', () => {
  it('should be defined', () => {
    const newPlayer = new PlayerDto(1, 'MyNickName', false);
    expect(newPlayer).toBeDefined();
    expect(newPlayer.id).toEqual(1);
    expect(newPlayer.nickname).toEqual('MyNickName');
    expect(newPlayer.isPlaying).toBeFalsy();
  });
});
```

cosa fa questo test?
Semplicemente crea un'istanza della classe PlayerDto passandogli le informazioni che servono per crearla e poi controlla che queste informazioni siano correttamente valorizzate nelle rispettive proprietà.

Per sistemare l'altro test dovremo semplicemente fargli restituire un array vuoto:

```ts
// player.service.ts
import { Injectable } from '@nestjs/common';
import { PlayerDto } from '../entities/player.dto/player.dto';

@Injectable()
export class PlayersService {
  #currentPlayers: PlayerDto[] = [];

  async getAllPlayers(): Promise<PlayerDto[]> {
    return this.#currentPlayers;
  }
}
```

se ora rieseguiamo il test dovrebbe funzionare tutto correttamente, tuttavia non abbiamo ancora sviluppato la funzionalità che vogliamo quindi creiamo uan serie di metodi per lavorare con la lista dei giocatori:

```ts
// ...
export class PlayersService {
  // ...
  async addPlayer(nickname: string): Promise<PlayerDto> {
    throw new Error('Method not implemented.');
  }
  async getTotalPlayers(): Promise<number> {
    throw new Error('Method not implemented.');
  }
  async getPlayer(nickname: string): Promise<PlayerDto> {
    throw new Error('Method not implemented.');
  }
  async playerExists(nickname: string): Promise<boolean> {
    return this.#currentPlayers.some((p) => p.nickname === nickname);
  }
  async clearPlayers(): Promise<void> {
    throw new Error('Method not implemented.');
  }
  async removePlayer(nickname: string): Promise<boolean> {
    throw new Error('Method not implemented.');
  }
}
```

### deve ridarmi il totale dei giocatori connessi

eseguendo i test ovviamente falliscono in quanto i metodi che devono essere chiamati non sono stati ancora implementati.
Provvediamo ad implementare i metodi, cominciamo con `getAllPlayers` in quanto è piuttosto semplice e non ha grandi logiche, infatti per farmi restituire il totale dei giocatori è sufficiente ritornare il valore di `length` della proprietà privata `#currentPlayers`, in EcmaScript infatti tutti gli oggetti di tipo `Array` hanno una proprietà chiamata `length` che definisce esattamente il numero di elementi, la definiamo comunque asincrona per abituarci a lavorare come se stessimo dialogando con un altro server o servizio effettivamente asincrono. In una lezione a parte vedremo nel dettaglio questo concetto, per il momento ci basta sapere che se dichiariamo un metodo come `async` poi nel chiamarlo ci basterà utilizzare la parolina chiave `await` per far si che il risultato venga gestito quando la chiamata è effettivamente terminata. Tale chiamata prende il nome di `Promise` che guardacaso è esattamente il tipo che viene restituito dalla funzione.

```ts
  async getTotalPlayers(): Promise<number> {
    return this.#currentPlayers.length;
  }
```

### deve trovarmi un giocatore in base ad un NickName

ora implementiamo un metodo che restituisca un giocatore sulla base del nickname

```ts
// ...
export class PlayersService {
  // ...
  async getPlayer(nickname: string): Promise<PlayerDto> {
    const player = this.#currentPlayers.find((p) => p.nickname === nickname);
    if (!player) {
      throw new Error(`Non esiste un giocatore con il nickname ${nickname}`);
    }
    return player;
  }
  // ...
}
```

questo metodo così sviluppato utilizza il metodo `find` nativo degli oggetti di tipo `Array` per ciclare tutti gli elementi ed applicare la *funzione lamba* (anche chiamata *arrow function*) la quale restituisce `true` se l'elemento i-esimo ha la property `nickname` identica al valore di ricerca fornito. Questo tipo di controllo fa una comparazione tra i valori molto rigida pertanto se avessi come valori `marco` e `Marco` il confronto tra questi due valori fallirebbe (`false`) perché uno dei due ha una lettera maiuscola e l'altro no. Per il momento non ci addentriamo in queste distinzioni e lasciamo che `Marco` e `marco` siano 2 giocatori diversi.
Il metodo `find` termina di ciclare gli elementi non appena ne trova uno ovver il primo che trova. Se non trova nulla restiuisce `null` e quindi possiamo *"lanciare un'eccezione"* (che significa interrompere bruscamente l'esecuzione del codice) per notificare che il giocatore non è stato trovato.

Testiamolo (visto che scriveremo più di un test è meglio raggrupparli quindi creaiamo un `describe` apposta e ci mettiamo dentro i test):

```ts
  describe('getPlayer', () => {
    it('Deve restituire il giocatore con il nickname corretto', async () => {
      // Arrange
      const nickname = 'testPlayer';
      const player = await service.addPlayer(nickname);

      // Act
      const result = await service.getPlayer(nickname);

      // Assert
      expect(result).toEqual(player);
    });

    it('deve lanciare un errore se il giocatore con il nickname fornito non esiste', async () => {
      // Arrange
      const nickname = 'nonExistingPlayer';
      service.clearPlayers();

      // Act and Assert
      await expect(service.getPlayer(nickname)).rejects.toThrow(
        `Non esiste un giocatore con il nickname ${nickname}`,
      );
    });
  });
```

> NOTA: anche nello scrivere i test esistono dei Design Pattern, qui sopra ad esempio ne ho evidenziato uno chiamato `AAA` che sta per `Arrange, Act, Assert` ossia seguendo questo pattern ci impegniamo a scrivere il test raggruppando tutte le istruzioni per argomento. Dapprima scriveremo tutte quelle istruzioni che definiscono le variabili che utilizzeremo (Arrange) quindi eseguiamo il metodo da testare recuperando eventuali valori di risposta (Act) ed infine andiamo a controllare se tali valori sono quelli che ci aspettiamo (Assert). A volte *Act* e *Assert* devono essere inseriti nello stesso comando (vedi secondo test) ma questo non ci impedisce di evidenziarli come tali.
> NOTA: L'uso di pattern ci aiuta a mantenere un altro principio fondamentale della programmazione: il codice deve essere **PULITO** e **AUTOESPLICATIVO** cosa che vale per qualsiasi codice compreso quello dei test, in questo caso AAA ci aiuta a comprendere meglio cosa fa il test

### deve aggiungere un giocatore se non esiste

siamo pronti per scrivere il metodo per aggiungere un nuovo giocatore, in realtà abbiamo ancora bisogno di un metodo che controlli se il giocatore esiste, eccoli entrambi:

```ts
  /**
   * Aggiunge un nuovo giocatore alla lista dei giocatori registrati.
   * @param nickname Il nickname del giocatore da aggiungere.
   * @returns Un oggetto PlayerDto rappresentante il nuovo giocatore aggiunto.
   * @throws {Error} Se esiste già un giocatore con il nickname specificato.
   */
  async addPlayer(nickname: string): Promise<PlayerDto> {
    if (await this.playerExists(nickname)) {
      throw new Error(`Esiste già un giocatore con il nickname ${nickname}`);
    }
    const newPlayer = new PlayerDto(this.#counter++, nickname, false);
    this.#currentPlayers.push(newPlayer);
    return newPlayer;
  }
  /**
   * Metodo per verificare se esiste un giocatore con un dato nickname
   * Questo metodo cerca nell'array dei giocatori un giocatore con il nickname specificato.
   * Restituisce true se il giocatore esiste, altrimenti false.
   * @param nickname Il nickname del giocatore da verificare.
   * @returns Un booleano che indica se il giocatore esiste o no.
   */
  async playerExists(nickname: string): Promise<boolean> {
    return this.#currentPlayers.some((p) => p.nickname === nickname);
  }
```

il metodo `some` itera la lista di giocatori e restiusce `true` non appena trova un elemento che soddisfa la condizione esplicitata nella *funzione lamba*
Possiamo immediatamente notare una cosa fondamentale, ossia che la funzione lambda di questa ricerca e la funzione lambda che abbiamo scritto in precedenza sono **identiche** !
Quindi ci fermiamo un attimo e "rifattorizziamo" questo codice definendo questa funzione in un altro **modulo** così da poterla riusare entrambe le volte e tutte le volte che ne avremo bisogno, inoltre se volessimo in futuro cambiare la logica aggiungendo ad esempio un controllo meno restrittivo sulle maiuscole/minuscole potremmo farlo una volta sola.

> NOTA: Questo è un principio fondamentale della programmazione: **riusabilità del codice** che in parole semplici significa mai rifare 2 volte la stessa cosa!

Per fare questo creiamo un file `player.dto.utils.ts` all'interno della cartella `entities/player.dto` in quanto la funzione di confronto riguarda esplicitamente la class `PlayerDto`:

```ts
import { PlayerDto } from './player.dto';

/**
 * Verifica se un giocatore ha un nickname specifico.
 * @param nickname - Il nickname da verificare.
 * @returns Una funzione che prende un oggetto `PlayerDto` e restituisce `true` se il giocatore ha il nickname specificato, `false` altrimenti.
 */
export function hasNickname(nickname: string): (player: PlayerDto) => boolean {
  return (player) => player.nickname === nickname;
}

```

ora usiamolo nel servizio, per prima cosa importiamo il modulo e prendiamo la funziona appena creata:

```ts
// players.service.ts
import { hasNickname } from '../entities/player.dto/player.dto.utils';
```

quindi usiamola al posto delle 2 lambda:

```ts
// players.service.ts
  //...
  async getPlayer(nickname: string): Promise<PlayerDto> {
    const player = this.#currentPlayers.find(hasNickname(nickname));
    if (!player) {
      throw new Error(`Non esiste un giocatore con il nickname ${nickname}`);
    }
    return player;
  }
  //...
  async playerExists(nickname: string): Promise<boolean> {
    return this.#currentPlayers.some(hasNickname(nickname));
  }
  //...
```

non dimentichiamoci di mettere un test anche per questo nuovo metodo!

```ts
// entities/player.dto/player.dto.utils.spec.ts

import { PlayerDto } from './player.dto';
import { hasNickname } from './player.dto.utils';

/**
 * Tests for the `hasNickname` function.
 */
describe('hasNickname', () => {
  const player1: PlayerDto = {
    id: 1,
    nickname: 'testPlayer1',
    isPlaying: false,
  };
  const player2: PlayerDto = {
    id: 2,
    nickname: 'testPlayer2',
    isPlaying: false,
  };

  /**
   * Tests that the `hasNickname` function returns true if the player has the specified nickname.
   */
  it('should return true if the player has the specified nickname', () => {
    const nickname = 'testPlayer1';
    const predicate = hasNickname(nickname);
    expect(predicate(player1)).toBe(true);
  });

  /**
   * Tests that the `hasNickname` function returns false if the player does not have the specified nickname.
   */
  it('should return false if the player does not have the specified nickname', () => {
    const nickname = 'testPlayer1';
    const predicate = hasNickname(nickname);
    expect(predicate(player2)).toBe(false);
  });
});
```

e neanche di aggiungere quelli per il metodo `addPlayer`

```ts
  describe('addPlayer', () => {
    /**
     * Caso di test: Dovrebbe aggiungere un giocatore e restituirlo
     * Il metodo addPlayer viene chiamato con 'testPlayer' come argomento.
     * Ci aspettiamo che l'id del giocatore restituito sia 0 (supponendo che questo sia il primo giocatore aggiunto e gli id inizino da 0).
     */
    it('aggiunge un giocatore e lo restituisce', async () => {
      const result = await service.addPlayer('testPlayer');
      expect(result.id).toBe(0);
    });

    /**
     * Caso di test: Dovrebbe restituire un errore se un giocatore con lo stesso nickname esiste già
     * Il metodo addPlayer viene chiamato due volte con lo stesso argomento 'testPlayer'.
     * Ci aspettiamo che la seconda chiamata restituisca un errore perché un giocatore con lo stesso nickname esiste già.
     */
    it('deve restituire un errore se un giocatore con lo stesso nickname esiste già', async () => {
      await service.addPlayer('testPlayer');
      await expect(service.addPlayer('testPlayer')).rejects.toThrow();
    });

    /**
     * Caso di test: Dovrebbe verificare che il giocatore appena aggiunto sia effettivamente nella lista, abbia il nickname corretto e non stia giocando
     * Il metodo addPlayer viene chiamato con 'testPlayer' come argomento.
     * Successivamente, utilizziamo il metodo getPlayer per ottenere il giocatore appena aggiunto.
     * Ci aspettiamo che il nickname del giocatore sia 'testPlayer' e che il giocatore non stia giocando.
     */
    it('verifica che il giocatore appena aggiunto sia nella lista, abbia il nickname corretto e non stia giocando', async () => {
      await service.addPlayer('testPlayer');
      const player = await service.getPlayer('testPlayer');
      expect(player.nickname).toBe('testPlayer');
      expect(player.isPlaying).toBe(false);
    });

    /**
     * Caso di test: Dovrebbe verificare che il numero totale di giocatori sia incrementato di 1 quando viene aggiunto un nuovo giocatore
     * Prima di aggiungere un nuovo giocatore, otteniamo il numero totale di giocatori.
     * Successivamente, aggiungiamo un nuovo giocatore e otteniamo di nuovo il numero totale di giocatori.
     * Ci aspettiamo che il numero totale di giocatori dopo l'aggiunta del nuovo giocatore sia uguale al numero totale di giocatori prima dell'aggiunta più 1.
     */
    it('verifica che il numero totale di giocatori sia incrementato di 1 quando viene aggiunto un nuovo giocatore', async () => {
      const initialPlayerCount = await service.getTotalPlayers();
      await service.addPlayer('testPlayer');
      const finalPlayerCount = await service.getTotalPlayers();
      expect(finalPlayerCount).toBe(initialPlayerCount + 1);
    });
  });
```

Durante questo sviluppo abbiamo "sfiorato" una metodologia di sviluppo chiamata TDD ossia **T**est **D**riven **D**evelopment che tradotto in italiano suona più o meno così: "programmazione guidata dai test".
Ho usato il termine "sfiorato" perché in realtà non abbiamo propriamente adottato questa metodologia ma abbiamo fatto un po' un ibrido. La metodologia infatti prevede che ancor prima di scrivere le classi e relativi metodi si cominci a strutturare i test cercando di capire tutte le possibili casistiche che potrebbero verificarsi sulla base del progetto e scrivere il codice per esegure tutte queste casistiche e controllarle. Solo dopo questo lavoro si passa a costruire le classi, dapprima con i metodi vuoti (come abbiamo fatto per la classe PlayerService) e poi piano piano si vanno ad implementare i metodi affinché tutti i test passino.
Noi abbiamo invece creato prima i metodi e poi per vedere se funzionavano abbiamo creato i test case.

Se volessimo applicare il TDD alla lettera dovremmo fare così:

### la lista deve poter essere ripulita

Scriviamo il test che ci serve per controllare se la lista viene correttamente ripulita:

```ts

  describe('clearPlayers', () => {
    /**
     * Caso di test: Dovrebbe verificare che la lista dei giocatori venga correttamente ripulita dal metodo 'clearPlayers'
     * Prima di chiamare il metodo 'clearPlayers', aggiungiamo un nuovo giocatore.
     * Successivamente, chiamiamo il metodo 'clearPlayers' e otteniamo il numero totale di giocatori.
     * Ci aspettiamo che il numero totale di giocatori dopo la chiamata al metodo 'clearPlayers' sia 0.
     */
    it('verifica che la lista dei giocatori venga correttamente ripulita dal metodo "clearPlayers"', async () => {
      await service.addPlayer('testPlayer');
      service.clearPlayers();
      const totalPlayers = await service.getTotalPlayers();
      expect(totalPlayers).toBe(0);
    });
  });
```

quindi eseguiamo il test e vediamo che fallisce in quanto il metodo non è ancora stato implementato.

Lo implementiamo:

```ts

  /**
   * Metodo per ripulire la lista dei giocatori
   * Questo metodo svuota l'array dei giocatori.
   */
  async clearPlayers(): Promise<void> {
    this.#currentPlayers = [];
  }

```

rieseguiamo i test ed ora passano.

usiamo TDD anche per l'ultimo punto:

### devo poter eliminare un giocatore se conosco il suo nickname

scriviamo i test:

```ts
  /**
   * Test suite for the removePlayer method.
   */
  describe('removePlayer', () => {
    /**
     * Test case: should remove the player with the given nickname.
     */
    it('should remove the player with the given nickname', async () => {
      // Arrange
      const nickname = 'testPlayer';
      await service.addPlayer(nickname);

      // Act
      await service.removePlayer(nickname);

      // Assert
      expect(service.getPlayer(nickname)).rejects.toThrow(
        `Non esiste un giocatore con il nickname ${nickname}`,
      );
    });

    /**
     * Test case: should throw an error if the player with the given nickname does not exist.
     */
    it('should throw an error if the player with the given nickname does not exist', async () => {
      // Arrange
      const nickname = 'nonExistingPlayer';

      // Act and Assert
      expect(service.removePlayer(nickname)).rejects.toThrow(
        `Non esiste un giocatore con il nickname ${nickname}`,
      );
    });
  });
```

implementiamo il metodo:

```ts
  /**
   * Rimuove un giocatore dalla lista dei giocatori attuali.
   * @param nickname - Il nickname del giocatore da rimuovere.
   * @returns Una Promise che si risolve in un booleano che indica se il giocatore è stato rimosso con successo.
   * @throws Un errore se non esiste un giocatore con il nickname fornito.
   */
  async removePlayer(nickname: string): Promise<boolean> {
    const index = this.#currentPlayers.findIndex(hasNickname(nickname));
    if (index === -1) {
      throw new Error(`Non esiste un giocatore con il nickname ${nickname}`);
    }
    this.#currentPlayers.splice(index, 1);
    return true;
  }
```

il metodo [`splice`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) degli Array ci consente di rimpiazzare una porzione dell'array con altri elementi, se non passiamo altri elementi da inserire allora vengono solo eliminati quelli indicati.
Il primo parametro è l'indice della lista (ricordo che il primo elemento ha sempre indice 0 mentre il secondo ha indice 1 e così via...) da cui partire con l'eliminazione/aggiunta
il secondo parametro è il numero di elementi che si vuole rimuovere (1 nel nostro caso)
il terzo parametro è l'elemento da aggiungere (nel nostro caso nessuno) al posto di quello/i eliminato/i
il quarto parametro è il secondo elemento da aggiungere (nel nostro caso nessuno) al posto di quello/i eliminato/i
e così via per tutti gli elementi che vogliamo inserire.

ora manca solo di costruire il Controller per accedere a questo servizio:

### controller che mi faccia inserire tra i giocatori connessi tramite un nick name

sfruttiamo il controlle `Me` visto nella lezione precedente ed andiamo ad aggiugere un metodo (endpoint) che ci servirà per registrarci come giocatori, l'idea è quella che quando entro nella prima pagina del gioco, se non sono già registrato mi registro quindi il controller dovrà esporre 3 endpoint differenti:

1. il primo per sapere se io sono già nella lista dei giocatori,
2. il secondo per eventualmente aggiungermi,
3. il terzo eventualmente per togliermi

Prima di fare questo facciamo qualche modifica al progetto:

## Utilizziamo una libreria più "comoda" e "veloce": [Fastify]

non sto a spiegare le differenze tra la libreia [Express] e [Fastify], non ci interessa al momento, ma prendiamo per buono che la seconda è più veloce e approfittiamo del fatto che supporta nativamente [TypeScript]

andiamo da riga di comando ed eseguiamo questi comandi nella cartella `server`:

```bash
pnpm rm @nestjs/platform-express
pnpm i fastify @nestjs/platform-fastify @fastify/cookie
```

quindi apriamo il file `main.ts` e cambiamo il contenuto in modo che diventi questo:

```ts
// main.ts
import fastifyCookie from '@fastify/cookie';
import { NestFactory } from '@nestjs/core';
import {
  FastifyAdapter,
  NestFastifyApplication,
} from '@nestjs/platform-fastify';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule,
    new FastifyAdapter({ logger: true }),
  );
  await app.register(fastifyCookie, {
    secret: 'my-secret', // for cookies signature
    parseOptions: {
      path: '/', // fondamentale per poter leggere i cookie anche dal browser
    },
  });
  await app.listen(3000);
}
bootstrap();
```

In parole spicciole abbiamo aggiunto un "adattatore" specifico per Fastify che rimpiazzerà quello di default (Express)

## Abilitiamo i cookies

Inoltre abbiamo istruito la nostra applicazione circa la possibilità di leggere e scrivere i [Cookies], argomento che tratteremo dettagliatamente in un'altra lezione, per il momento ci basti sapere che i cookie li possiamo immaginare come un dizionario e come tale avrò una lista di termini (key) e di definizioni (value) in puro testo semplice e che noi possiamo passare al browser e leggerli ad ogni richiesta. Ci servirà per salvare nel browser il nickname della persona in modo da non doverlo ripetere in tutte le chiamate.

## Riprendiamo il nostro lavoro

dicevamo che il controller `Me` deve avere questi tre metodi:

1. `getMe`: per sapere se io sono già nella lista dei giocatori,
2. `registerMe`: per aggiungermi,
3. `deleteMe`: per togliermi

come abbiamo visto nella seconda lezione al controller `Me` è associato un servizio `Me` che per semplicità gli facciamo implementare gli stessi metodi, il contenuto del file `me.service.ts` diventerà quindi questo:

## MeService

```ts
import { Inject, Injectable, Scope } from '@nestjs/common';
import { REQUEST } from '@nestjs/core';
import { FastifyRequest } from 'fastify';
import { PlayersService } from 'src/players/players.service';
import { PlayerDto } from '../entities/player.dto/player.dto';

@Injectable({ scope: Scope.REQUEST })
export class MeService {
  public static COOKIE_NICK = `player.nickname` as const;
  #myNickName: string;

  /**
   * Costruisce una nuova istanza del servizio MeService.
   *
   * @param playersService Il servizio PlayersService utilizzato per gestire i giocatori.
   * @param request L'oggetto FastifyRequest utilizzato per ottenere informazioni sulla richiesta.
   */
  constructor(
    private readonly playersService: PlayersService,
    @Inject(REQUEST) request: FastifyRequest,
  ) {
    this.#myNickName = request.cookies[MeService.COOKIE_NICK] ?? '';
  }

  /**
   * Registra un nuovo utente con il nickname specificato.
   * @param nickName Il nickname dell'utente da registrare.
   * @returns Una Promise che restituisce il risultato dell'aggiunta del giocatore.
   */
  async registerMe(nickName: string) {
    return await this.playersService.addPlayer(nickName);
  }
  /**
   * Elimina il giocatore con il nickname specificato.
   * @returns Un booleano che indica se il giocatore è stato eliminato con successo.
   */
  async deleteMe() {
    return await this.playersService.removePlayer(this.#myNickName);
  }

  /**
   * Recupera le informazioni del giocatore per il nickname specificato.
   * @returns Una Promise che si risolve in un oggetto PlayerDto se il giocatore viene trovato, altrimenti null.
   */
  async getMe(): Promise<PlayerDto | null> {
    const player = await this.playersService.getPlayer(this.#myNickName);
    return player;
  }
}
```

vediamo cosa fa questa classe con le nuove modifiche:

### Decoratore `@Injectable`

noterete che abbiamo cambiato il decoratore `@Injectable` aggiungendo `{ scope: Scope.REQUEST }` come parametro. Questo fa sì che la classe del servizio `MeService` venga istanziata ad ogni singola richiesta che arriva, assicurandoci che le variabili che usiamo siano quindi valide solo per una singola chiamata.

### Costruttore

Abbiamo inserito nel costruttore 2 parametri che verranno iniettati dal framework: `playersService: PlayersService` e `request: FastifyRequest`
il primo di questi due lo conosciamo bene, lo abbiamo fatto prima. Il secondo invece è un oggetto che non è definito come service e pertanto dobbiamo dire al framework che ce lo deve iniettare a forza utlizzando il decoratore `@Inject` a cui diciamo di andare a prendere l'oggetto `REQUEST` e darcelo come parametro.
Questo oggetto è molto complesso e contiene tutti i dati che il *client* (il browser ad esempio) ci ha mandato a cui quindi possiamo accedere e che contiene anche i nostri cookie. Ovviamente alla prima chiamata i cookie non ci saranno in quanto non li ha impostati nessuno quindi all'interno del costruttore andiamo a leggere il cookie chiamato `COOKIE_NICK` e se non esiste (questo significano i due `??`) allora usiamo una stringa vuota.
Da questo momento ci basterà usare `this.#myNickName` per avere il nickname che il client ci ha mandato tramite i cookies.

### Metodi

Gli altri metodi sono molto semplici da capire e fanno quello che ci siamo detti.

vediamo ora il controller.

## MeController

apriamo il file `me.controller.ts` e rimpiazziamo il contenuto con questo:

```ts
import { Body, Controller, Delete, Get, Post, Res } from '@nestjs/common';
import { FastifyReply } from 'fastify';
import { PlayerDto } from 'src/entities/player.dto/player.dto';
import { MeService } from './me.service';

@Controller('me')
export class MeController {
  constructor(private readonly meService: MeService) {}

  @Get()
  /**
   * Recupera informazioni sul giocatore con il nickname specificato.
   * @param myNickName - Il nickname del giocatore.
   * @returns Una Promise che si risolve in un oggetto PlayerDto che rappresenta il giocatore, o null se il giocatore non viene trovato.
   */
  async getMe() {
    return await this.meService.getMe();
  }

  @Delete()
  /**
   * Cancella l'utente corrente.
   * @returns Una promise che si risolve quando l'utente viene cancellato.
   */
  async deleteMe() {
    return await this.meService.deleteMe();
  }

  @Post()
  /**
   * Registra un nuovo utente con il nickname specificato.
   *
   * @param nickName Il nickname dell'utente da registrare.
   * @param response L'oggetto di risposta FastifyReply.
   * @returns Una Promise che restituisce l'oggetto di successo contenente il nickname registrato.
   */
  async registerMe(
    @Body() newPlayer: Pick<PlayerDto, 'nickname'>,
    @Res({ passthrough: true }) response: FastifyReply,
  ) {
    const success = await this.meService.registerMe(newPlayer.nickname);
    response.setCookie(MeService.COOKIE_NICK, success.nickname);
    return success;
  }
}
```

il contenuto dei vari metodi dovrebbe essere abbastanza intuitivo ormai, l'unico su cui porrei l'attenzione è il `registerMe` in quanto fa un po' di cose:

1. chiama la `registerMe` del servizio (la quale ci aggiungerà alla lista dei giocatori ecc...)
2. con in risultato vado a salvare il nickname appena registrato nella `response` che è l'oggetto che il framework invierà al client al termine dell'elaborazione della chiamata corrente. Questo oggetto ci arriva in quanto lo abbiamo definito come paramentro in ingresso con `@Res({ passthrough: true }) response: FastifyReply`
3. restituisce l'oggetto giocatore.

da notare anche il modo con cui andiamo a recuperare il valore del nickname da registrare, questa volta non dai cookies in quanto se mi sto registrando non li ho ancora ma dal "body" della richiesta. Qui mi soffermo un attimo ed apro una parentesi:

### Anatomia di una chiamata HTTP

Vediamo cosa succede quando un client (ad esempio il Browser) interroga il Server, ipotizziamo di aprire il browser alla pagina `www.google.it`:
il browser costruisce un pacchetto per la richiesta al server fatto più o meno così:

```text
Request URL: https://www.google.it/
Request Method: GET
Request Header:
  Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
  Accept-Encoding: gzip, deflate, br, zstd
  Accept-Language: en-US,en;q=0.9,it;q=0.8,it-IT;q=0.7
  ...
  Cookie: ...
  User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36 Edg/123.0.0.0
```

questa chiamata viene inviata al nostro Gateway domestico (il router) il quale passa le informazioni al nodo più vicino che conosce il quale prova ad elaborare la risposta oppure la passa al successivo e così via finché non si arriva al server di google il quale restituirà un file HTML che rifà tutti i passaggi a ritroso fino al nostro Gateway domestico che a sua volta lo ridarà al nostro Pc e quindi al nostro Browser. Il Browser a questo punto interpreta la pagina HTML e ce la fa vedere con la sua bella casellina di testo dove possiamo fare le nostre ricerche.

Cosa succede quando facciamo una ricerca su Google?

Il processo è molto simile, il sito di google ricompone un nuovo url aggiungendo a `https://www.google.it/` una **path** (`search`) e un **querystring** (tutto ciò che viene dopo il `?` es: `q=quando+gioca+sinner&sca_esv=31e7785c1264b268...`) l'HTTP Method utilizzato per formulare questa richiesta continua ad essere `GET`

Ma cosa succede quando vogliamo iscriverci ad un sito?

In questo caso la richiesta non verrà più formulata con un `GET` ma con il method `POST` il quale ci consente (come anche il `PUT`) di inviare un'altra parte nel pacchetto che è `Request Body` che può avere molte forme e sulle quali non ci soffermeremo ora, per il momento utilizzeremo solo il formato `json` che è letteralmente `JavaScript Object Notation` ossia notazione degli oggetti javascript quindi una forma molto comoda a noi che scriviamo in JavaScript.

la chiamata che dovremo fare per la nostra register potrebbe essere una cosa così:

```text
Request URL: http://localhost:3000/
Request Method: POST
Request Header:
  ...
  Content-Type: application/json
  ...
Request Body:
  { "nickname": "pinco pallo" }
```

fortunatamente non dobbiamo scriverla a mano: nella prossima lezione vedremo come costruire queste chiamate e cominceremo quindi a lavorare al client del nostro gioco.

[Fastify]: https://fastify.dev/
[Express]: https://expressjs.com/
[TypeScript]: https://www.typescriptlang.org/
