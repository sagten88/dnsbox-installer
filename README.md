<p align="center"><img src="https://raw.githubusercontent.com/sagten88/dnsbox-installer/main/banner.svg" alt="Dnsbox: snel de DNS van een domein bekijken" width="100%"></p>

# Dnsbox installeren op Proxmox

Dnsbox laat in één overzicht de MX-, A-, SPF-, DMARC- en DKIM-records van een domein zien, met per onderdeel of het
goed staat. Dnsbox zit in een **gesloten test**. Deze repository bevat alleen het installatiescript; de code zelf is
nog privé. Meedoen? Meld je aan via
[agtenhosting.com/tools/dnsbox](https://agtenhosting.com/tools/dnsbox/).

## Installeren

Open de shell van je Proxmox-host (als root) en voer uit:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/sagten88/dnsbox-installer/main/install.sh)"
```

Het script:

1. vraagt een paar dingen (containernummer, opslag, geheugen, netwerk), met standaardwaarden;
2. maakt een Debian 13-container (1 kern, 512 MB, 4 GB);
3. maakt een sleutel waarmee deze server de code mag **lezen**. **Stuur die sleutel naar de beheerder**;
   zodra die hem heeft toegevoegd, druk je op Enter en gaat de installatie verder;
4. installeert Node.js en alleen een versie met een geldige handtekening van de beheerder;
5. stelt automatische updates in en toont het adres en de **installatiecode**.

## Na de installatie

- Open het adres dat het script toont (poort 3200) en kies met de installatiecode een wachtwoord.
- Typ een domein in, of plak een e-mail- of webadres.
- Dnsbox werkt alleen op je **thuisnetwerk**.
- **Updates** gaan elke nacht vanzelf. Uitzetten of zelf bijwerken kan bij **Instellingen > Updates**, of in de
  container met `dnsbox-update install`.

## Gemaakt met Claude

Dnsbox en dit script zijn gebouwd met [Claude](https://claude.com/product/claude-code), de AI van Anthropic.
Agten Hosting bepaalt wat er gebouwd wordt, test het, en ondertekent en publiceert elke versie.

Licentie: [AGPL-3.0-or-later](LICENSE). Copyright © 2026 Agten Hosting.
