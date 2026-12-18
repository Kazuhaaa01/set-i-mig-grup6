# Set i mig

Projecte intermodular de 1r de DAW/AWS desenvolupat per a les assignatures de **Programació**, **Bases de Dades**, **Llenguatge de Marques** i **Sistemes**.

Consisteix en una implementació per consola en Python del joc de cartes _Set i mig_ (amb jugadors humans i bots), una base de dades MySQL per desar les partides, un portal web estàtic (HTML/CSS) i el desplegament al servidor Proxmox de l'institut.

## Equip

- **Fabian Miquilena:** `@usuari-github` \*\*
- **Fernando Jafet:** `@usuari-github` \*\*
- **Eric Garcia:** `@usuari-github` \*\*

## Estructura del repositori

- `game/`: Codi font del joc en Python (execució en memòria i enviament final a BD).
- `database/`: Scripts SQL de creació, càrrega inicial i consultes de rànquing.
- `web/`: Portal web de 4 pàgines fet només amb HTML i CSS.
- `docs/`: Dossier tècnic (`M01RA7`) i presentació final.

## Com treballar amb Git

- **`main`**: Branca principal estable (només codi funcional i provat).
- **Branques individuals**: Cada alumne treballa a la seva pròpia branca (ex.: `nom-personal`).
