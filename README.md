# Home Network Security Audit Lab

Dokumentacja obronnych audytów bezpieczeństwa przeprowadzonych we własnej sieci lokalnej (`192.168.1.0/24`) z poziomu systemu Parrot OS. Celem projektu jest inwentaryzacja powierzchni ataku urządzeń domowych oraz IoT, weryfikacja ekspozycji usług i eliminacja podatności przed ich wykorzystaniem z zewnątrz.

> ⚠️ **Uwaga:** Wszystkie skany i testy przeprowadzono wyłącznie we własnej, odizolowanej infrastrukturze prywatnej.

---

## Zakres i narzędzia

Audyt łączy automatyczny rekonesans skryptem powłoki z ręczną weryfikacją usług sieciowych:

* **Odkrywanie hostów i portów:** `arp-scan`, `nmap`, `masscan` (pełny zakres TCP oraz fingerprinting wersji usług).
* **Weryfikacja podatności:** skrypty NSE (`nmap --script vuln`) oraz ręczna analiza odpowiedzi serwisów (`curl`, `netcat`, `tshark`, `whois`).
* **Automatyzacja (`audit_domowy.sh`):** potok wykonujący kolejno wykrycie aktywnych adresów w podsieci, skanowanie portów, klasyfikację ról urządzeń i zbieranie wyników pod raport per-host.

---

## Zidentyfikowane wektory i anomalie

Przegląd podsieci ujawnił pięć głównych problemów konfiguracyjnych i architektonicznych:

* **Brak uwierzytelnienia na interfejsie zarządzania:** panel administracyjny routera wystawiony w sieci lokalnej na porcie `80/TCP` (HTTP) bez wymogu autoryzacji.
* **Ekspozycja protokołu AJP13:** aktywny serwis `ajp13` wymagający weryfikacji i utwardzenia pod kątem podatności **Ghostcat** (`CVE-2020-1938`).
* **Płaska topologia sieci:** brak segmentacji VLAN — urządzenia IoT i kamery pracujące w tej samej domenie rozgłoszeniowej co stacje robocze.
* **Nieprzejrzysta komunikacja IoT:** kamera IP bez otwartych portów nasłuchujących w LAN, wskazująca na zestawianie tuneli wychodzących (P2P / chmura producenta).
* **Niezidentyfikowane usługi wysokich portów:** hosty z otwartym portem `6667/TCP` skierowane do dalszej analizy ruchu pakietowego w `tshark`.

Pełny raport z podziałem na hosty i rekomendacjami: [`audits/audit_domowy_adrianj_2025/raport.md`](audits/audit_domowy_adrianj_2025/raport.md).

---

## Struktura repozytorium

```text
network-security-lab/
├── tools/
│   └── audit_domowy/
│       ├── audit_domowy.sh              # Skrypt automatyzujący rekonesans i skan podatności
│       └── README.md                    # Opis uruchomienia skryptu
├── audits/
│   └── audit_domowy_adrianj_2025/
│       ├── raport.md                    # Raport końcowy per-host z rekomendacjami
│       ├── nmap_fullscan                # Surowy zrzut pełnego skanu portów i usług
│       ├── vuln_192.168.1.1.txt         # Wyniki skryptów NSE (--script vuln) dla bramy
│       └── audit_domowy_adrianj_2025.txt
└── LICENSE
```

---

## Roadmapa

- [x] Skrypt automatyzujący discovery, skan portów i skan NSE w podsieci LAN
- [x] Pełny audyt bazowy sieci domowej z raportem i planem utwardzenia
- [ ] Powtarzalny baseline z automatycznym diffem wykrywającym nowe hosty i otwarte porty
- [ ] Eksport wyników skanowania do strukturalnego formatu JSON / CSV
- [ ] Wydzielony honeypot w segmencie IoT do obserwacji ruchu bocznego
- [ ] Korelacja ekspozycji zewnętrznej z bazami `Shodan` / `Censys`

## Licencja

[MIT](LICENSE)
