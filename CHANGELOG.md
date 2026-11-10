# Changelog


## 10. november 2026

Rettet fejl i ecosystem.config.js path til applikationen blev ikke ændret da mappen backend blev fjernet 21. september 2026

## 6. november 2026

- Npm Update
- gitignore opdteret så dist fjernes fra repo

## 24. september 2026

Fjernet ikke anvendte packages dotenv og morgan

## Tag v1.0.0 21. september 2026

Dette er sidste version hvor applikationen findes i mappen backend


Denne warning

    experimentalwarning: localStorage is not available because --localstorage-file was not provided
Fjernes med node option

    --localstorage-file=./jest-storage

Jest efterlader js filer, dette undgås med

    NODE_OPTIONS='--experimental-vm-modules --localstorage-file=./jest-storage' jest --forceExit --detectOpenHandles

    
## 17. september 2026

- Opdateret til TypeScript 6.0.3
- test cases aligned med projekt ts6-training


## 27. juni 2026

- bookstore.json opdateret created_At som ISO 8601 String

## 19. marts 2026

Ændringer
- implementeret created_at og updated_at i controllers
- tilføjet jest.setup.js med definition af process.env.CREADTED_AT

Kendte fejl
- test af update og new author, book og user fejler, grundet implementeringen af created_at og updated_at.
- det er ikke muligt at forudsige de aktuelle værdier af created_at og updated_at

## 12.  marts 2026
Ændringer
- Skiftet til anvendelse af bookstore.json genereret i projekt data-demo
- fetchMap.ts ændret bookstore.users til bookstore.customers
- testcases der tester actual og expected med toEqual ændret til toMatchObject. Ændringen foretaget fordi bookstore-json indeholder felterne created_at og updated_at som ikke er defineret i entities. Det var letteste løsning at bruge toMatchObject
- oprydning fjernet ikke anvendt config index.js til mysql database

## 8. marts 2026

Ændringer
- bookstore json data ændret åris for book 21 til 35.95

## 23. februar 2026

Ændringer
- Udfaset bootstrap
- menusystem med css styling


## 9. januar 2026

Npm update TypeScript 5.9.1 – test ok

## 14. september 2025

- skiftet til image node:jb-alpine - baseret på node:20-alpine3.21
- Rettet fejl i Dockerfile owner af /usr/src/app
- 

## 4. juli 2025

Opgraderet til Express 5.1.0
- udførte opgraderingskontrol ``npx @expressjs/codemod upgrade .``
- der var ikke behov for manuelle ændringer

Opgradering til jest 30.0 krævede ændring fra toBeCalledWith til toHaveBeenCalledWith

Fjernede @types/express-handlebars, idet pakken er deprecated. Express-handlebars indeholder typ definitioner.

## Maj 2025

Optimering af error handling
- bin/www tilføjede process handling af unresolved promises og unhandled expectations
- app.js forenklede error handling
- errorhandler revideret er nu en enkelt funktion som error middleware

## Opdatering februar 2025

Rename projekt root tsconfig.json til tsconfig-test.json

Jest konfigurationen i *jest.config.js* anvender jest transformer *ts-jest*, der gør det muligt at tester typescript projektet. Opdateret med path til tsconfig-test.son

Ref. 
> https://kulshekhar.github.io/ts-jest/docs/getting-started/options/tsconfig

Typescript konfigurationen i *tsconfig-base.json* opdateret til NodeNext og ES2023


## Opdatering august 2023

- Refaktoreret fra require til import

Der resterer et antal require statements fordi jest test cases pt ikke kan importere de pågældende moduler.
Årsagen er at import statements medfører at typescript validerer type/interface definitioner hvilket require ikke gør
mocks er eksempelvis ikke kompatible med type Request



## Opdatering februar 2023

- Node packages er opdateret
- Frontend er fjernet
- Backend omlagt så adgang er http://localhost:3300/api
- Tilføjet environment variable som krævet af Node.js >= 17
 
