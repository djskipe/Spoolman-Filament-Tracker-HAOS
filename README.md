# Spoolman-Filament-Tracker-HAOS
Spoolman filament tracker for Home Assistant

# 🧵 Spoolman Filament Dashboard for Home Assistant | Dashboard Filamenti Spoolman per Home Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1+-blue.svg)](https://www.home-assistant.io/)

[🇬🇧 English](#english) | [🇮🇹 Italiano](#italiano)

---

<a name="english"></a>
# 🇬🇧 English

A Home Assistant dashboard that displays all your 3D printer filaments managed with Spoolman in a clear and organized way.

<img width="1045" height="798" alt="image" src="https://github.com/user-attachments/assets/15eca145-6ed8-4ac4-87d1-6e781bfdcd6c" />

## 📋 Prerequisites

- **Home Assistant** installed and running
- **HACS** (Home Assistant Community Store) installed
- **Spoolman** server running (Docker, standalone, etc.)

## 🔧 Complete Installation

### Step 1: Install Spoolman Server

If you don't have Spoolman running yet, follow the [official documentation](https://github.com/Donkie/Spoolman) to install it.

**Example with Docker Compose:**
```yaml
version: '3.8'
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest
    restart: unless-stopped
    volumes:
      - ./spoolman:/home/app/.local/share/spoolman
    ports:
      - "7912:8000"
    environment:
      - TZ=Europe/Rome  # Change to your timezone
```

### Step 2: Install Spoolman Integration for Home Assistant

The **Spoolman Home Assistant** integration by Disane87 is required to import Spoolman data into Home Assistant.

#### Installation via HACS (Recommended)

1. Open **HACS** in the Home Assistant sidebar
2. Click on **Integrations**
3. Click the **⋮** (three dots) button in the top right
4. Select **Custom repositories**
5. Add this URL:
```
   https://github.com/Disane87/spoolman-homeassistant
```
6. Select category: **Integration**
7. Click **Add**
8. Search for "**Spoolman**" in the integrations list
9. Click **Download**
10. **Restart Home Assistant**

#### Manual Installation

1. Download the latest release from [GitHub](https://github.com/Disane87/spoolman-homeassistant/releases)
2. Extract the `spoolman` folder to `config/custom_components/`
3. Restart Home Assistant

### Step 3: Configure Spoolman Integration

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for "**Spoolman**"
4. Enter your Spoolman server URL (e.g., `http://192.168.1.100:7912`)
5. Complete the configuration

After a few moments, you should see all your filaments as sensors in Home Assistant with the format:
- `sensor.spoolman_filament_X` (filament name)
- `sensor.spoolman_spool_X_material` (material type)
- `sensor.spoolman_spool_X_used_percentage` (used percentage)
- `sensor.spoolman_spool_X_remaining_length` (remaining length)
- `sensor.spoolman_spool_X_used_length` (used length)
- `sensor.spoolman_spool_X_used_weight` (used weight)

### Step 4: Create the Dashboard

Go to your Home Assistant dashboard:
1. Click the **three dots** in the top right
2. Select **Edit Dashboard**
3. Click **+ Add Card**
4. Scroll to the bottom and select **Manual**
5. Paste the YAML code below

## 📝 Dashboard Code
```yaml
type: grid
title: 🧵 3D Printer Filaments
columns: 2
square: false
cards:
  - type: entities
    title: Your Filament Name 1
    entities:
      - entity: sensor.spoolman_filament_1
      - entity: sensor.spoolman_spool_1_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_weight
        name:
          type: entity
  
  - type: entities
    title: Your Filament Name 2
    entities:
      - entity: sensor.spoolman_filament_2
      - entity: sensor.spoolman_spool_2_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_weight
        name:
          type: entity
  
  # Add more filaments following the same pattern
```

## 🎨 Customization

### Add a New Filament

To add a new filament, copy this template and modify the numbers and title:
```yaml
  - type: entities
    title: Your Filament Name
    entities:
      - entity: sensor.spoolman_filament_X
      - entity: sensor.spoolman_spool_X_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_weight
        name:
          type: entity
```

Replace `X` with your spool number (e.g., `3`, `4`, etc.)

### Change Number of Columns

To change the number of displayed columns, modify the `columns` value:
```yaml
type: grid
title: 🧵 3D Printer Filaments
columns: 3  # Change this value (1, 2, 3, 4, etc.)
square: false
```

- **1 column**: Vertical layout (ideal for mobile)
- **2 columns**: Balanced layout (default)
- **3+ columns**: Compact layout for large screens

### Remove a Filament

Simply delete the complete block of the filament you no longer want to display.

## 📱 Responsive Design

The dashboard automatically adapts:
- **Mobile**: Cards stack vertically
- **Tablet/Desktop**: Cards are side by side based on `columns` value

## ✨ Features

- ✅ **Clean and organized layout**: Each filament has its own separate card
- ✅ **Complete information**: Name, material, used percentage, lengths, and weight
- ✅ **Responsive**: Automatically adapts to screen width
- ✅ **Automatic icons**: Home Assistant automatically assigns icons based on sensor type
- ✅ **Original sensor names**: Displays friendly names defined in Spoolman
- ✅ **Real-time updates**: Data automatically updates from Spoolman

## 🔧 Troubleshooting

### Spoolman Integration Doesn't Appear in HACS

1. Verify you've correctly added the custom repository
2. Restart Home Assistant
3. Clear browser cache (Ctrl+F5)

### Sensors Not Found

Verify that Spoolman is correctly integrated:
1. Go to **Settings** → **Devices & Services**
2. Search for **Spoolman**
3. Verify the integration is configured correctly
4. Check that the Spoolman server is reachable from the configured URL
5. Verify all sensors are available in the **Entities** section

### Spoolman Server Not Reachable

1. Verify Spoolman is running: `docker ps` (if using Docker)
2. Check the port is correct (default: 7912 for Docker, 8000 for standalone)
3. Check firewall settings
4. Try accessing the Spoolman web interface from your browser

### Cards Are Too Narrow/Wide

Modify the `columns` value in the configuration (see Customization section)

### I Want a Different Layout

You can use the alternative layout with sections using this code:

<details>
<summary>Click to see alternative code with sections</summary>
```yaml
type: entities
title: 🧵 3D Printer Filaments
entities:
  - type: section
    label: Filament Name
  - entity: sensor.spoolman_filament_X
  - entity: sensor.spoolman_spool_X_material
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_percentage
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_remaining_length
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_length
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_weight
    name:
      type: entity
```

</details>

## 🔗 Useful Links

- [Spoolman Server](https://github.com/Donkie/Spoolman) - The main server for filament management
- [Spoolman Home Assistant Integration](https://github.com/Disane87/spoolman-homeassistant) - The Home Assistant integration
- [Home Assistant](https://www.home-assistant.io/) - The home automation platform
- [HACS](https://hacs.xyz/) - Home Assistant Community Store

## 📸 Screenshots

*Add your dashboard screenshots here*

## 🤝 Contributing

Have improvements or suggestions? Feel free to open an Issue or Pull Request!

## 📄 License

MIT License
```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🙏 Acknowledgments

- [Donkie](https://github.com/Donkie) for [Spoolman](https://github.com/Donkie/Spoolman)
- [Disane87](https://github.com/Disane87) for the [Home Assistant integration](https://github.com/Disane87/spoolman-homeassistant)
- [Home Assistant](https://www.home-assistant.io/) for the platform
- The Home Assistant and 3D printing community for inspiration

---

<a name="italiano"></a>
# 🇮🇹 Italiano

Una dashboard per Home Assistant che mostra tutti i tuoi filamenti per stampante 3D gestiti con Spoolman in modo chiaro e organizzato.

<img width="1045" height="798" alt="image" src="https://github.com/user-attachments/assets/613fa37e-5b26-4626-9e95-8d446ffc18bc" />


## 📋 Prerequisiti

- **Home Assistant** installato e funzionante
- **HACS** (Home Assistant Community Store) installato
- Server **Spoolman** in esecuzione (Docker, standalone, ecc.)

## 🔧 Installazione Completa

### Passo 1: Installare il Server Spoolman

Se non hai ancora Spoolman in esecuzione, segui la [documentazione ufficiale](https://github.com/Donkie/Spoolman) per installarlo.

**Esempio con Docker Compose:**
```yaml
version: '3.8'
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest
    restart: unless-stopped
    volumes:
      - ./spoolman:/home/app/.local/share/spoolman
    ports:
      - "7912:8000"
    environment:
      - TZ=Europe/Rome  # Modifica con il tuo fuso orario
```

### Passo 2: Installare l'Integrazione Spoolman per Home Assistant

L'integrazione **Spoolman Home Assistant** di Disane87 è necessaria per importare i dati di Spoolman in Home Assistant.

#### Installazione tramite HACS (Consigliato)

1. Apri **HACS** nel menu laterale di Home Assistant
2. Clicca su **Integrazioni**
3. Clicca sul pulsante **⋮** (tre puntini) in alto a destra
4. Seleziona **Repository personalizzati**
5. Aggiungi questo URL:
```
   https://github.com/Disane87/spoolman-homeassistant
```
6. Seleziona la categoria: **Integrazione**
7. Clicca su **Aggiungi**
8. Cerca "**Spoolman**" nella lista delle integrazioni
9. Clicca su **Scarica**
10. **Riavvia Home Assistant**

#### Installazione Manuale

1. Scarica l'ultima release da [GitHub](https://github.com/Disane87/spoolman-homeassistant/releases)
2. Estrai la cartella `spoolman` in `config/custom_components/`
3. Riavvia Home Assistant

### Passo 3: Configurare l'Integrazione Spoolman

1. Vai in **Impostazioni** → **Dispositivi e Servizi**
2. Clicca su **+ Aggiungi integrazione**
3. Cerca "**Spoolman**"
4. Inserisci l'URL del tuo server Spoolman (es. `http://192.168.1.100:7912`)
5. Completa la configurazione

Dopo qualche istante dovresti vedere tutti i tuoi filamenti come sensori in Home Assistant con il formato:
- `sensor.spoolman_filament_X` (nome del filamento)
- `sensor.spoolman_spool_X_material` (tipo di materiale)
- `sensor.spoolman_spool_X_used_percentage` (percentuale usata)
- `sensor.spoolman_spool_X_remaining_length` (lunghezza rimanente)
- `sensor.spoolman_spool_X_used_length` (lunghezza usata)
- `sensor.spoolman_spool_X_used_weight` (peso usato)

### Passo 4: Creare la Dashboard

Vai nella tua dashboard Home Assistant:
1. Clicca sui **tre puntini** in alto a destra
2. Seleziona **Modifica dashboard**
3. Clicca su **+ Aggiungi card**
4. Scorri fino in fondo e seleziona **Manuale**
5. Incolla il codice YAML qui sotto

## 📝 Codice della Dashboard
```yaml
type: grid
title: 🧵 Filamenti stampante 3D
columns: 2
square: false
cards:
  - type: entities
    title: Nome del tuo filamento 1
    entities:
      - entity: sensor.spoolman_filament_1
      - entity: sensor.spoolman_spool_1_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_1_used_weight
        name:
          type: entity
  
  - type: entities
    title: Nome del tuo filamento 2
    entities:
      - entity: sensor.spoolman_filament_2
      - entity: sensor.spoolman_spool_2_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_2_used_weight
        name:
          type: entity
  
  # Aggiungi altri filamenti seguendo lo stesso schema
```

## 🎨 Personalizzazione

### Aggiungere un Nuovo Filamento

Per aggiungere un nuovo filamento, copia questo template e modifica i numeri e il titolo:
```yaml
  - type: entities
    title: Nome del tuo filamento
    entities:
      - entity: sensor.spoolman_filament_X
      - entity: sensor.spoolman_spool_X_material
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_percentage
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_remaining_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_length
        name:
          type: entity
      - entity: sensor.spoolman_spool_X_used_weight
        name:
          type: entity
```

Sostituisci `X` con il numero del tuo spool (es. `3`, `4`, ecc.)

### Modificare il Numero di Colonne

Per cambiare il numero di colonne visualizzate, modifica il valore `columns`:
```yaml
type: grid
title: 🧵 Filamenti stampante 3D
columns: 3  # Cambia questo valore (1, 2, 3, 4, ecc.)
square: false
```

- **1 colonna**: Layout verticale (ideale per mobile)
- **2 colonne**: Layout bilanciato (predefinito)
- **3+ colonne**: Layout compatto per schermi grandi

### Rimuovere un Filamento

Semplicemente elimina il blocco completo del filamento che non vuoi più visualizzare.

## 📱 Design Responsive

La dashboard si adatta automaticamente:
- **Mobile**: Le card si impilano verticalmente
- **Tablet/Desktop**: Le card si affiancano in base al valore `columns`

## ✨ Caratteristiche

- ✅ **Layout pulito e organizzato**: Ogni filamento ha la sua card separata
- ✅ **Informazioni complete**: Nome, materiale, percentuale usata, lunghezze e peso
- ✅ **Responsive**: Si adatta automaticamente alla larghezza dello schermo
- ✅ **Icone automatiche**: Home Assistant assegna automaticamente le icone in base al tipo di sensore
- ✅ **Nomi dei sensori originali**: Vengono visualizzati i nomi friendly definiti in Spoolman
- ✅ **Aggiornamento in tempo reale**: I dati si aggiornano automaticamente da Spoolman

## 🔧 Risoluzione Problemi

### L'Integrazione Spoolman Non Compare in HACS

1. Verifica di aver aggiunto correttamente il repository personalizzato
2. Riavvia Home Assistant
3. Svuota la cache del browser (Ctrl+F5)

### I Sensori Non Vengono Trovati

Verifica che Spoolman sia correttamente integrato:
1. Vai in **Impostazioni** → **Dispositivi e Servizi**
2. Cerca **Spoolman**
3. Verifica che l'integrazione sia configurata correttamente
4. Controlla che il server Spoolman sia raggiungibile dall'URL configurato
5. Verifica che tutti i sensori siano disponibili nella sezione **Entità**

### Il Server Spoolman Non È Raggiungibile

1. Verifica che Spoolman sia in esecuzione: `docker ps` (se usi Docker)
2. Controlla che la porta sia corretta (predefinita: 7912 per Docker, 8000 per standalone)
3. Verifica il firewall
4. Prova ad accedere all'interfaccia web di Spoolman dal browser

### Le Card Sono Troppo Strette/Larghe

Modifica il valore `columns` nella configurazione (vedi sezione Personalizzazione)

### Voglio un Layout Diverso

Puoi usare il layout alternativo con sezioni usando questo codice:

<details>
<summary>Clicca per vedere il codice alternativo con sezioni</summary>
```yaml
type: entities
title: 🧵 Filamenti stampante 3D
entities:
  - type: section
    label: Nome del filamento
  - entity: sensor.spoolman_filament_X
  - entity: sensor.spoolman_spool_X_material
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_percentage
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_remaining_length
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_length
    name:
      type: entity
  - entity: sensor.spoolman_spool_X_used_weight
    name:
      type: entity
```

</details>

## 🔗 Link Utili

- [Server Spoolman](https://github.com/Donkie/Spoolman) - Il server principale per la gestione dei filamenti
- [Integrazione Spoolman Home Assistant](https://github.com/Disane87/spoolman-homeassistant) - L'integrazione per Home Assistant
- [Home Assistant](https://www.home-assistant.io/) - La piattaforma di domotica
- [HACS](https://hacs.xyz/) - Home Assistant Community Store

## 📸 Screenshot

*Aggiungi qui gli screenshot della tua dashboard*

## 🤝 Contributi

Hai miglioramenti o suggerimenti? Sentiti libero di aprire una Issue o una Pull Request!

## 📄 Licenza

Licenza MIT
```
Licenza MIT

Copyright (c) 2025

Con la presente è concesso il permesso, gratuitamente, a chiunque ottenga una copia
di questo software e dei file di documentazione associati (il "Software"), di trattare
il Software senza restrizioni, inclusi senza limitazione i diritti
di usare, copiare, modificare, unire, pubblicare, distribuire, sublicenziare e/o vendere
copie del Software, e di consentire alle persone a cui il Software è
fornito di farlo, alle seguenti condizioni:

Il suddetto avviso di copyright e questo avviso di permesso devono essere inclusi in tutte
le copie o parti sostanziali del Software.

IL SOFTWARE È FORNITO "COSÌ COM'È", SENZA GARANZIA DI ALCUN TIPO, ESPRESSA O
IMPLICITA, INCLUSE MA NON LIMITATE ALLE GARANZIE DI COMMERCIABILITÀ,
IDONEITÀ PER UN PARTICOLARE SCOPO E NON VIOLAZIONE. IN NESSUN CASO GLI
AUTORI O I DETENTORI DEL COPYRIGHT SARANNO RESPONSABILI PER QUALSIASI RECLAMO, DANNO O ALTRA
RESPONSABILITÀ, SIA IN UN'AZIONE CONTRATTUALE, ILLECITO O ALTRO, DERIVANTE DA,
FUORI O IN CONNESSIONE CON IL SOFTWARE O L'USO O ALTRE OPERAZIONI NEL
SOFTWARE.
```

## 🙏 Ringraziamenti

- [Donkie](https://github.com/Donkie) per [Spoolman](https://github.com/Donkie/Spoolman)
- [Disane87](https://github.com/Disane87) per l'[integrazione Home Assistant](https://github.com/Disane87/spoolman-homeassistant)
- [Home Assistant](https://www.home-assistant.io/) per la piattaforma
- La community di Home Assistant e stampanti 3D per l'ispirazione

---

**Created with ❤️ for the Home Assistant and 3D printing community | Creato con ❤️ per la community di Home Assistant e stampanti 3D**

*If you find this project useful, leave a ⭐ on GitHub! | Se trovi utile questo progetto, lascia una ⭐ su GitHub!*
