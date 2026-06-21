# 🛡️ Home Network Security Audit Lab

![status](https://img.shields.io/badge/status-active-green)
👤 Autor: Sentio (`salmontts`) — Adrian Jędrocha
🗓️ Start: 2025-07-06
🎯 Cel: Praktyczny trening z bezpieczeństwa sieci i IoT we własnym środowisku domowym

---

## 📌 Opis

Repozytorium dokumentuje **realne audyty bezpieczeństwa** przeprowadzone we
własnej sieci domowej (`192.168.1.0/24`) przy użyciu **Parrot OS** i narzędzi
klasy pentesterskiej.

Celem jest **wykrywanie podatności, identyfikacja zagrożeń i nauka
dokumentowania** — czyli rozpoznanie własnej powierzchni ataku, żeby ją
**zabezpieczyć**. To audyt obronny: skanuję własną sieć tak, jak zrobiłby to
atakujący, po to, by znaleźć i załatać słabe punkty zanim zrobi to ktoś inny.

---

## 🧪 Użyte narzędzia i techniki

- `nmap`, `masscan` — skanowanie portów, fingerprinting usług
- `nmap --script vuln` — skan podatności (NSE)
- `netcat`, `curl`, `whois`, `tshark`, `arp-scan` — analiza ruchu i hostów
- Ręczna analiza konfiguracji sieci i identyfikacja urządzeń IoT / kamer
- Analiza potencjalnych CVE (np. Ghostcat/AJP13, Slowloris)

---

## 🔍 Przykładowe wyniki

- 📡 Router z otwartym portem zarządzania bez uwierzytelnienia (HTTP/80)
- 🧱 Host z otwartym `ajp13` — potencjalna podatność **Ghostcat** (CVE-2020-1938)
- 🔒 Brak segmentacji sieci — wszystkie urządzenia w jednej podsieci
- 📷 Kamera IP (chiński producent) bez jawnych portów — możliwy ukryty kanał
- 📟 Nierozpoznane urządzenia z portem 6667 — wymagają dalszej analizy ruchu

> Pełny raport per-host: [`audits/audit_domowy_adrianj_2025/raport.md`](./audits/audit_domowy_adrianj_2025/raport.md)

---

## 🧠 Co to demonstruje

✅ Rozumienie działania sieci i protokołów
✅ Wykrywanie realnych podatności i ich kontekstu (CVE)
✅ Dokumentowanie i raportowanie wyników per-host z rekomendacjami
✅ Własny skrypt automatyzujący proces audytu
✅ **Podejście obronne — mapuję własną powierzchnię ataku, żeby ją zabezpieczyć**

---

## 📎 Zawartość

- 📜 **Logi Nmapa** — pełne dane portów i fingerprintu (per-host)
- 🧾 **Raport** — dokumentacja audytu z rekomendacjami
- 🧰 **Skrypt audytowy** — automatyzacja (discovery → scan → klasyfikacja → vuln)

---

## 🏁 Plany rozwoju

- [ ] Integracja z `Shodan` / `Censys` (pasywny recon własnej infrastruktury)
- [ ] Własny honeypot do obserwacji ruchu
- [ ] Eksport wyników do formatu pod dalszą analizę (CSV/JSON)
- [ ] Powtarzalny baseline + diff między audytami (wykrywanie zmian w sieci)

---

> **Uwaga:** Wszystko testowane wyłącznie na własnej, prywatnej infrastrukturze.
> Projekt edukacyjny i obronny.
