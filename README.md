# FairTicket

Platformă web3 de ticketing în care biletele la evenimente sunt NFT-uri (ERC-721), iar revânzarea are un preț maxim impus prin smart contract.

> **Status:** în dezvoltare. Funcționalitățile de mai jos descriu versiunea finală; progresul este urmărit în secțiunea [Stadiu](#stadiu).

## Problema

Biletele clasice pot fi falsificate sau revândute la prețuri speculative, iar la anulare cumpărătorul depinde de organizator pentru a-și primi banii.

FairTicket mută aceste reguli într-un smart contract:

- fiecare bilet este unic și are un proprietar verificabil;
- revânzarea se face doar prin platformă, la cel mult 110% din prețul inițial;
- banii din vânzări rămân blocați în contract până la încheierea evenimentului;
- la anulare, deținătorii își pot retrage singuri banii.

## Funcționalități

**Organizator**
- creează un eveniment (nume, dată, preț, număr de bilete, metadate IPFS);
- validează biletele la intrare;
- anulează evenimentul;
- retrage încasările după încheierea evenimentului.

**Participant**
- se conectează cu MetaMask și își vede adresa și balanța;
- cumpără bilete cu ETH;
- pune un bilet la revânzare sau cumpără unul revândut;
- semnează un mesaj pentru a dovedi că deține biletul;
- își retrage banii dacă evenimentul este anulat.

## Arhitectură

```text
Browser (React + ethers.js)
        |
     MetaMask
        |
        v
 TicketPlatform  ------>  TicketNFT (ERC-721)
 evenimente, plăți,       emitere și transfer
 revânzare, retrageri     de bilete
                              |
                              v
                        metadate pe IPFS
```

### `TicketPlatform.sol`

Gestionează evenimentele, vânzarea, revânzarea, validarea, anularea și soldurile de retras.

| Funcție | Tip | Rol |
|---|---|---|
| `createEvent` | `external` | creează un eveniment |
| `buyTicket` | `external payable` | cumpără un bilet nou |
| `listTicket` / `cancelListing` | `external` | adaugă sau retrage un bilet de la revânzare |
| `buyResaleTicket` | `external payable` | cumpără un bilet revândut |
| `checkIn` | `external` | verifică semnătura și marchează biletul ca folosit |
| `cancelEvent` | `external` | anulează evenimentul |
| `claimRefund` | `external` | creditează rambursarea pentru un bilet |
| `releaseProceeds` | `external` | creditează organizatorul după eveniment |
| `withdraw` | `external` | retrage soldul propriu |
| `getEvent` | `external view` | returnează detaliile evenimentului |
| `maxResalePrice` | `public pure` | calculează prețul maxim de revânzare |
| `_credit` | `internal` | actualizează soldul unui utilizator |
| `_recoverSigner` | `private view` | reconstituie mesajul de check-in și află adresa care l-a semnat |

### `TicketNFT.sol`

Contract ERC-721 bazat pe OpenZeppelin, care implementează interfața `ITicketNFT`. Doar `TicketPlatform` poate emite și transfera bilete. Transferurile directe între utilizatori sunt blocate, altfel limita de preț ar putea fi ocolită. Fiecare bilet are un `tokenURI` de forma `ipfs://<CID>`, care indică metadatele evenimentului.

## Reguli de funcționare

1. Prețul de revânzare nu poate depăși 110% din prețul inițial.
2. Un bilet folosit nu mai poate fi revândut, rambursat sau validat din nou.
3. Rambursarea se face către deținătorul actual, la valoarea prețului inițial. Diferența plătită la revânzare nu este rambursată.
4. Evenimentul poate fi anulat doar înainte de data de desfășurare.
5. Organizatorul primește încasările doar după încheierea evenimentului, dacă acesta nu a fost anulat.

## Verificarea la intrare

1. Participantul semnează cu MetaMask (`signMessage`) un mesaj care conține adresa contractului, ID-ul biletului și un termen de expirare.
2. Organizatorul trimite semnătura către funcția `checkIn`.
3. Contractul reconstituie mesajul, află semnatarul cu `ECDSA.recover` (OpenZeppelin) și verifică dacă acesta este deținătorul biletului și dacă semnătura nu a expirat.
4. Biletul este marcat ca folosit, deci aceeași semnătură nu poate fi folosită a doua oară.

## Tehnologii

| Componentă | Tehnologie |
|---|---|
| Smart contracte | Solidity, OpenZeppelin |
| Dezvoltare, testare și deploy | Foundry (`forge`, `cast`, `anvil`) |
| Analiză statică | Slither |
| Frontend | React, Vite |
| Interacțiune blockchain | ethers.js v6, MetaMask |
| Stocare metadate | IPFS |
| Rețele | `anvil` (local), Sepolia (prin Infura) |

## Acoperirea cerințelor

### Partea 1: smart contracte

| Cerință | Implementare |
|---|---|
| Tipuri specifice Solidity | `mapping` pentru evenimente, listări și solduri; `address` pentru participanți; `struct`, `enum` |
| Events | `EventCreated`, `TicketSold`, `TicketListed`, `TicketResold`, `TicketUsed`, `EventCancelled`, `Withdrawal` |
| Modifiers | `onlyOrganizer`, `onlyTicketOwner`, `eventActive` |
| Tipuri de funcții | `external`, `public`, `internal`, `private`, `view`, `pure`, `payable` |
| Transfer de ETH | cumpărare, revânzare, retragere |
| Interacțiune între contracte | `TicketPlatform` apelează `TicketNFT` prin interfața `ITicketNFT` |
| Deploy | rețeaua locală `anvil` și Sepolia, cu `forge script` |
| Librării | OpenZeppelin (`ERC721`, `ECDSA`, `ReentrancyGuard`) |
| Standard ERC | ERC-721 |
| OOP și pattern-uri | interfețe, moștenire, Withdrawal Pattern, Checks-Effects-Interactions |
| Teste | Foundry: teste unitare, fuzz și invarianți |
| Stocare descentralizată | IPFS |

### Partea 2: aplicația web3

| Cerință | Implementare |
|---|---|
| Conectare la un Web3 Provider | MetaMask prin `ethers.BrowserProvider` |
| Informații despre cont | adresă și balanță |
| Inițierea tranzacțiilor | creare, cumpărare, revânzare, retragere, prin `ethers.Contract` |
| Tratarea events | actualizarea interfeței la evenimentele emise de contracte (`contract.on`, Observer Pattern) |
| Analiza costului de gas | `estimateGas` înainte de trimitere, costul estimat în ETH și `gasLimit` fixat |
| Controlul tranzacțiilor | stări: în așteptare, confirmată, respinsă, eșuată; tratarea erorilor contractului |

## Structura planificată

```text
Fair-Ticket-NFT/
├── contracts/                  # proiect Foundry
│   ├── src/
│   │   ├── interfaces/
│   │   │   └── ITicketNFT.sol
│   │   ├── TicketNFT.sol
│   │   └── TicketPlatform.sol
│   ├── script/
│   │   └── Deploy.s.sol
│   ├── test/
│   │   ├── TicketNFT.t.sol
│   │   └── TicketPlatform.t.sol
│   ├── lib/                    # forge-std, openzeppelin-contracts
│   ├── .env.example
│   └── foundry.toml
├── frontend/                   # React + Vite + ethers.js
│   ├── src/
│   └── package.json
├── metadata/                   # metadate JSON pentru IPFS
├── .gitignore
└── README.md
```

## Instalare și rulare

Comenzile vor funcționa după adăugarea codului în repository.

**Cerințe:** [Foundry](https://getfoundry.sh/), Node.js (versiune LTS), Git și extensia MetaMask.

```bash
cd contracts
forge install
forge build
forge test
```

Pornește rețeaua locală:

```bash
anvil
```

Într-un alt terminal, publică contractele cu unul dintre conturile de test afișate de `anvil`:

```bash
cd contracts
forge script script/Deploy.s.sol --rpc-url http://127.0.0.1:8545 \
  --private-key <CHEIE_CONT_ANVIL> --broadcast
```

Pornește frontend-ul:

```bash
cd frontend
npm install
npm run dev
```

În MetaMask, adaugă rețeaua locală cu RPC `http://127.0.0.1:8545` și Chain ID `31337`, apoi importă unul dintre conturile de test afișate de `anvil`. Aceste conturi sunt publice și se folosesc doar local.

### Deploy pe Sepolia

Cheia contului de test este păstrată într-un keystore Foundry criptat, nu în fișiere text:

```bash
cast wallet import sepolia-dev --interactive
```

Creează fișierul `contracts/.env` pornind de la `.env.example`:

```env
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/<API_KEY>
```

```bash
cd contracts
source .env
forge script script/Deploy.s.sol --rpc-url $SEPOLIA_RPC_URL \
  --account sepolia-dev --broadcast
```

Folosește un cont creat special pentru teste. Fișierul `.env` nu trebuie urcat pe GitHub.

## Testare și verificare

```bash
cd contracts
forge test -vv            # teste unitare, fuzz și invarianți
forge test --gas-report   # costul de gas al fiecărei funcții
forge coverage            # acoperirea codului de către teste
slither .                 # analiză statică
```

Proprietăți verificate:
- prețul de revânzare nu depășește niciodată 110% din prețul inițial (fuzz);
- soldul contractului acoperă întotdeauna suma soldurilor de retras (invariant);
- un atac de reentrancy asupra funcției `withdraw` eșuează.

## Securitate

- **Reentrancy:** `ReentrancyGuard` și ordinea Checks-Effects-Interactions.
- **Plăți:** Withdrawal Pattern, fără trimiteri automate către mai mulți utilizatori.
- **Acces:** funcțiile sensibile sunt protejate prin modifiers.
- **Semnături:** `ECDSA.recover` din OpenZeppelin, care respinge semnăturile maleabile; mesajul include adresa contractului și un termen de expirare, iar biletul este de unică folosință.

Proiectul are scop educațional, nu a fost auditat și nu trebuie folosit cu fonduri reale.

## Stadiu

- [x] Definirea temei și a arhitecturii
- [ ] Contractul `TicketNFT`
- [ ] Contractul `TicketPlatform`
- [ ] Teste
- [ ] Conectare MetaMask și afișarea contului
- [ ] Creare și cumpărare de bilete
- [ ] Revânzare
- [ ] Anulare și rambursare
- [ ] Verificare la intrare
- [ ] Metadate IPFS
- [ ] Deploy pe Sepolia

## Autor

Proiect individual realizat pentru cursul de Blockchain.

- **Nume:** Ignat Marius Florentin
- **Grupa:** 351
