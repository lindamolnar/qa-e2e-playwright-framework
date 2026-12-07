# SauceDemo E2E Playwright Automation

Ovaj repozitorijum sadrži automatski End-to-End (E2E) test za [SauceDemo](https://www.saucedemo.com/) web aplikaciju napisan pomoću **Playwright** framework-a i **TypeScript** jezika.

## Tehnologije

- **Framework:** [Playwright](https://playwright.dev/)
- **Jezik:** TypeScript
- **Test Runner:** Playwright Test Runner

## Obuhvaćeni Test Scenario

Test pokriva kompletan E2E korisnički tok kupovine:
1. **Autentifikacija (`beforeEach`):** Uspešna prijava korisnika sa validnim kredencijalima (`standard_user`).
2. **Dodavanje u korpu:** Selekcija i dodavanje prvog artikla u korpu sa glavne stranice sa proizvodima.
3. **Verifikacija korpe:** Prelazak na stranicu korpe i provera prisustva odabranog artikla i tačne količine (`data-test="item-quantity"`).
4. **Checkout proces:** Unos podataka o kupcu (ime, prezime, poštanski broj) i prelazak na pregled porudžbine.
5. **Završetak kupovine:** Potvrda kupovine i verifikacija poruke o uspešnoj realizaciji (`Thank you for your order!`).

## Pokretanje Projekta

### Preduslovi
- Instaliran [Node.js](https://nodejs.org/) (v18 ili novija verzija)

### Instalacija zavisnosti
```bash
npm install
npx playwright install
