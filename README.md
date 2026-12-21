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

### `TicketNFT.sol`

Contract ERC-721 bazat pe OpenZeppelin. Doar `TicketPlatform` poate emite și transfera bilete. Transferurile directe între utilizatori sunt blocate, altfel limita de preț ar putea fi ocolită.

## Reguli de funcționare

1. Prețul de revânzare nu poate depăși 110% din prețul inițial.
2. Un bilet folosit nu mai poate fi revândut, rambursat sau validat din nou.
3. Rambursarea se face către deținătorul actual, la valoarea prețului inițial. Diferența plătită la revânzare nu este rambursată.
4. Evenimentul poate fi anulat doar înainte de data de desfășurare.
5. Organizatorul primește încasările doar după încheierea evenimentului, dacă acesta nu a fost anulat.

## Verificarea la intrare

1. Participantul semnează cu MetaMask un mesaj EIP-712 care conține ID-ul biletului și un termen de expirare.
2. Organizatorul trimite semnătura către funcția `checkIn`.
3. Contractul verifică dacă semnatarul este deținătorul biletului și dacă semnătura nu a expirat.
4. Biletul este marcat ca folosit.

## Tehnologii

| Componentă | Tehnologie |
|---|---|
| Smart contracte | Solidity, OpenZeppelin |
| Dezvoltare și testare | Hardhat |
| Frontend | React, Vite |
| Interacțiune blockchain | ethers.js, MetaMask |
| Stocare metadate | IPFS |
| Rețele | Hardhat local, Sepolia |

## Acoperirea cerințelor

### Partea 1: smart contracte

| Cerință | Implementare |
|---|---|
| Tipuri specifice Solidity | `mapping` pentru evenimente, listări și solduri; `address` pentru participanți |
| Events | `EventCreated`, `TicketSold`, `TicketListed`, `TicketResold`, `TicketUsed`, `EventCancelled`, `Withdrawal` |
| Modifiers | `onlyOrganizer`, `onlyTicketOwner`, `eventActive` |
| Tipuri de funcții | `external`, `public`, `internal`, `view`, `pure`, `payable` |
| Transfer de ETH | cumpărare, revânzare, retragere |
| Interacțiune între contracte | `TicketPlatform` apelează `TicketNFT` |
| Deploy | rețea locală Hardhat și Sepolia |
| Librării | OpenZeppelin |
| Standard ERC | ERC-721 |
| OOP și pattern-uri | interfețe, moștenire, Withdrawal Pattern |
| Teste | Hardhat |
| Stocare descentralizată | IPFS |

### Partea 2: aplicația web3

| Cerință | Implementare |
|---|---|
| Conectare la un Web3 Provider | MetaMask prin ethers.js |
| Informații despre cont | adresă și balanță |
| Inițierea tranzacțiilor | creare, cumpărare, revânzare, retragere |
| Tratarea events | actualizarea interfeței la evenimentele emise de contracte |
| Analiza costului de gas | estimare înainte de trimitere și limită de gas |
| Controlul tranzacțiilor | stări: în așteptare, confirmată, respinsă, eșuată |

## Structura planificată

```text
fair-ticket/
├── contracts/
│   ├── interfaces/
│   │   └── ITicketNFT.sol
│   ├── TicketNFT.sol
│   └── TicketPlatform.sol
├── scripts/
│   └── deploy.js
├── test/
│   └── TicketPlatform.test.js
├── frontend/
│   ├── src/
│   └── package.json
├── .env.example
├── .gitignore
├── hardhat.config.js
├── package.json
└── README.md
```

## Instalare și rulare

Comenzile vor funcționa după adăugarea codului în repository.

**Cerințe:** Node.js (versiune LTS), Git și extensia MetaMask.

```bash
npm install
npx hardhat compile
npx hardhat test
```

Pornește rețeaua locală:

```bash
npx hardhat node
```

Într-un alt terminal, publică contractele:

```bash
npx hardhat run scripts/deploy.js --network localhost
```

Pornește frontend-ul:

```bash
cd frontend
npm install
npm run dev
```

În MetaMask, adaugă rețeaua locală cu RPC `http://127.0.0.1:8545` și Chain ID `31337`, apoi importă unul dintre conturile de test afișate de Hardhat.

### Deploy pe Sepolia

Creează un fișier `.env` pornind de la `.env.example`:

```env
SEPOLIA_RPC_URL=
PRIVATE_KEY=
```

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

Folosește un cont creat special pentru teste. Fișierul `.env` nu trebuie urcat pe GitHub.

## Securitate

- **Reentrancy:** `ReentrancyGuard` și ordinea Checks-Effects-Interactions.
- **Plăți:** Withdrawal Pattern, fără trimiteri automate către mai mulți utilizatori.
- **Acces:** funcțiile sensibile sunt protejate prin modifiers.
- **Semnături:** EIP-712, cu termen de expirare și bilet de unică folosință.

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

- **Nume:** _de completat_
- **Grupa:** _de completat_
