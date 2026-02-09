# 🇳🇴 Norsk Jobbsøker Pro

Et komplett system for jobbsøking i Norge med aldersbasert matching, CV-analyse, søknadssporing og flere bot-plattformer.

## ✨ Funksjoner

### 🤖 Multi-platform bots
- **Telegram Bot** - Søk jobber direkte i Telegram
- **Discord Bot** - Jobbvarsler i Discord-kanaler
- **Web Dashboard** - Fullt funksjonelt webgrensesnitt

### 📋 Personlig Profil
- Alder, utdanning, jobbtype (deltid/heltid)
- Ferdigheter og språkkunnskaper
- Ønsket lønn og arbeidssted

### 📄 CV & Søknader
- Last opp CV (PDF, DOCX, TXT)
- Automatisk CV-analyse og ferdighetsuttrekk
- Lagre jobber som passer profilen din
- Spor søknader (sendt, intervju, avslått, akseptert)

### ✉️ "Spør om stilling"-funksjon
- Lagre jobber du er interessert i, men ikke søker enda
- Send automatiske e-poster til arbeidsgivere
- Spør om de har tilsvarende stillinger
- Forespør stillinger som ikke er annonsert

### 🔍 Smart Søk
- Søk på alle norske jobbsider (FINN, NAV, StudentWork osv.)
- Aldersbasert filtrering (16+)
- Utdanningsnivå matching
- Personlig match-score for hver jobb

### 📊 Dashboard
- Oversikt over lagrede jobber
- Søknadsstatus
- CV-analyse resultater
- Statistikk og anbefalinger

## 🚀 Hurtig Start

### Docker (Anbefalt)
```bash
# Klon repositoriet
git clone https://github.com/ditt-brukernavn/norsk-jobbsoker-pro.git
cd norsk-jobbsoker-pro

# Konfigurer miljøvariabler
cp .env.example .env
# Rediger .env med dine innstillinger

# Start med Docker Compose
docker-compose up -d

# Åpne i nettleser
http://localhost:8080
