
# Lezione 1 - Preparazione

Il gioco che vogliamo costruire è un gioco da tavolo in cui i giocatori collaborano per esplorare un luogo che non conoscono alla ricerca di un MacGuffin

## Prerequisiti per lo sviluppo e l'esecuzione

Installare globalmente questi pacchetti:

- [Git]
- [Visual_Studio_Code]
- [NodeJS]
- [pnpm]
- [Typescript]

per iniziare possiamo scegliere se partire completamente da un progetto vuoto o se clonare questo repository per facilitarci le cose.

## Partire da un progetto vuoto

Per creare un progetto vuoto, segui i seguenti passaggi:

1. Crea una nuova cartella per il progetto.
2. Apri il terminale nella cartella appena creata.
3. Esegui il comando `pnpm init` per inizializzare un nuovo progetto vuoto.
4. Esegui `code .` per aprire visual studio code nella cartella corrente
5. Apri il file `package.json` appena generato ed aggiungi la configurazione per il workspace:
  `"workspaces": [ "server", "client" ]`
6. Crea una cartella chiamata `server` per il server e una cartella chiamata `client` per il client.
  La struttura risultante della tua cartella dovrebbe essere questa:

    ```text
    > client
    > server
      package.json
    ```

7. Crea un file che si chiama `pnpm-workspace.yaml` con questo contenuto:

    ```yaml
    packages:
      - 'client'
      - 'server'
    ```

8. Esegui da riga di comando: `pnpm install`

## Partire clonando questo progetto

Per clonare questo progetto, segui i seguenti passaggi:

1. Apri il terminale nella cartella in cui desideri clonare il progetto.
2. Esegui il comando `git clone https://github.com/gbrunori/board-game-sample.git` per clonare il repository.
3. Entra nella cartella del progetto con il comando `cd board-game-sample`.
4. esegui `git switch blank-project`
5. Esegui `code .` per aprire visual studio code nella cartella corrente

Ora sei pronto per iniziare a sviluppare il gioco!

## Creazione del server

Per prima cosa andiamo a creare un progetto utilizzando un framework per NodeJS che ci consenta di sviluppare facilmente delle API per il gioco, esistono moltissimi framework server ne scegliamo uno che abbia il supporto nativo a Typescript in quanto ci aiuta nello sviluppo, ad esempio [NestJS]

Trattandosi di un framework completo ha la sua *command line interface* (CLI) che andremo ad installare globalmente:

```bash
npm i -g @nestjs/cli
```

quindi dalla cartella principale inizializziamo il progetto server:

```bash
nest new --strict server
```

quando richiesto scegliete, utilizzando le frecce direzionali, `pnpm` come package manager. Poiché la cartella server è vuota non dovrebbe lamentarsi e andare tutto liscio. Se così non fosso provate ad eliminare la cartella `server` ed rieseguite il comando.

> *NOTA*: L'opzione `--strict` istruisce il processo di scaffolding della CLI di NestJS affinché applichi le regole quanto più resetrittive possibile.

al termine dell'operazione dovrebbe apparire questo messaggio:

```bash
🚀  Successfully created project server
👉  Get started with the following commands:

$ cd server
$ pnpm run start

                                         
                          Thanks for installing Nest 🙏
                 Please consider donating to our open collective
                        to help us maintain this package.
                                         
                                         
               🍷  Donate: https://opencollective.com/nest
```

eseguiamo i due comandi consigliati e vediamo se il progetto si avvia.
Per verificare, una volta eseguito il comando è necessario aprire il browser alla pagina: [http://localhost:3000/](http://localhost:3000/) dove comparirà una pagina bianca con la scritta `Hello World!`

> *NOTA*: la CLI di NestJS trasforma la folder `server` in un repository git ed aggiunge quindi la cartella nascosta `.git`, consiglio di rimuoverla con il seguente comando eseguito da terminale nella cartella `server`:
>
>```bash
>rm -rf .git
>```
>

## Creazione del client

Per quanto riguarda il client non vogliamo utilizzare un framework specifico ma lavorare con ECMAScript puro in modo da poter apprendere al meglio le potenzialità che sono nate negli anni e che stanno rendendo le *librerie* client **quasi** superflue. Ho volutamente parlato di *librerie* e non di *framework* in quanto questi ultimi forniscono strumenti che aiutano il programmatore durante lo sviluppo e quindi saranno sempre abbastanza utili.

Abbiamo comunque la necessità di installare dei pacchetti di sviluppo per facilitarci la vita relativamente a temi come host dell'applicazione in sviluppo e paccehttizzazione dei file necessari alla nostra applicazione.

Useremo quindi [Vite] che ci fornisce tutti questi strumenti ed ha il supporto nativo a Typescript

Installiamo [Vite] globalmente:

```bash
npm i -g vite
```

qundi andiamo ad inizializazre il progetto client:

```bash
pnpm create vite client --template vanilla-ts
```

>NOTA: l'opzione `--template vanilla-ts` seleziona automaticamente il template senza framework con TypeScript

al termine del comando dovrebbe comparire il seguente messaggio:

```bash
Done. Now run:

  cd client
  pnpm install
  pnpm run dev
```

per verificare che tutto sia andato a buon fine eseguiamo i tre comandi consigliati, aprendo il browser alla pagina [http://localhost:5173/](http://localhost:5173/) vedremo la nostra applicazione base con un bottone che incrementa un counter.

<!-- Link Mapper -->
[Git]: https://git-scm.com/downloads
[NodeJS]: https://nodejs.org/en/download/
[pnpm]: https://pnpm.io/installation
[Typescript]: https://www.typescriptlang.org/download
[Visual_Studio_Code]: https://code.visualstudio.com/download
[NestJS]: https://docs.nestjs.com/
[Vite]: https://vitejs.dev/
