# 4IZ268-2025-2026-ZS Organizační info

## Cvičení
Materiály viz menu vpravo
| Datum          | Cvičení   | Pozn.          |
|----------------|-----------|----------------|
| 19.09.2025     | LAB01     | HTML           |
| 26.09.2025     | LAB02     | CSS            |
| 03.10.2025     | LAB03     |                |
| 10.10.2025     | LAB04     |                |
| 17.10.2025     | LAB05     | JavaScript     |
| 24.10.2025     | LAB06     |                |
| 31.10.2025     | LAB07     |                |
| ~~07.11.2025~~ | ~~LAB08~~ | Inovační týden |
| 14.11.2025     | LAB09     |                |
| 21.11.2025     | LAB10     |                |
| 28.12.2025     | LAB11     |                |
| 05.12.2025     | LAB12     |                |
| 12.12.2025     | LAB13     |                |

## Obecné info
- [Syllabus](https://insis.vse.cz/auth/katalog/syllabus.pl?predmet=197555): U studentů se předpokládají základní znalosti programování, např. Java, Python, C++, atd.
- Před prvním cvičením dostanete od vyučujícího průvodní e-mail s informacemi, jak se připravit na první hodinu. Pokud jste e-mail neobdrželi, požádejte vyučujícího, aby Vám jej dodatečně poslal.
- Důležité je [získání přístupu](https://github.com/nvbach91/4IZ268-2025-2026-ZS/issues/1) do tohoto GitHub repozitáře, protože bez toho nebudete moci odevzdat úkoly ani semestrální projekty.

## Organizační věci
- Evidence docházky přes QR kód na začátku cvičení, tam také uvidíte body ze cvičení a za semestrálky.
  - body: https://dev.gotake.cz/attendance/#fedcba
- Konzultační hodiny viz [InSIS](https://insis.vse.cz/auth/lide/clovek.pl?id=115569), pište e-mail předem.
- Hlavní stránka předmětu viz https://4iz268.github.io
- Samostudium podle https://github.com/4iz268/cviceni/ + materiály ze cvičení v tomto repozitáři (wiki, zápisky ze cvičení, zadání DÚ).
- Ukázkové kódy z hodiny najdete na této stránce GitHub v záložce Code > `/www/nguv03/`

## Požadavky předmětu viz http://4iz268.github.io
- Hodnocení: max. 100 bodů, min. 60 bodů, standardní bodová škála
  - a. 10b - domácí úkoly, aktivita na cvičeních
  - b. 25b - projekt 1 - statický web HTML + CSS
  - c. 25b - projekt 2 - aplikace HTML + CSS + JS
  - d. 40b - závěrečný test
- Z každé hlavní části b, c, d je potřeba získat alespoň polovinu bodů, tj. min. 13b, 13b a 20b
- Projekt 1 - HTML + CSS - Statické stránky
  - https://github.com/nvbach91/4IZ268-2025-2026-ZS/wiki/P-Pokyny-SP1
- Projekt 2 - HTML + CSS + JS - Aplikace
  - https://github.com/nvbach91/4IZ268-2025-2026-ZS/wiki/P-Pokyny-SP2
- Body budou doplněny do InSISu až nakonci semestru - průběžně lze body najít v rámci docházky

## Základní nástroje pro vývoj webových stránek a aplikací
- Webové prohlížeče (statistika viz Wikipedia)

<img width="999" height="766" alt="image" src="https://github.com/user-attachments/assets/afb3fcca-afba-42e5-9746-f94da5899a03" />

<img width="752" height="804" alt="image" src="https://github.com/user-attachments/assets/52425f93-12c9-48a8-b043-e8a46a29a454" />


- Editor kódu
  - **[VS Code](https://code.visualstudio.com/)**
  - Sublime Text
  - Atom
  - IntelliJ
  - Notepad++

## Server eso.vse.cz
- FTP klient: [WinSCP](https://winscp.net/) nebo [FileZilla](https://filezilla-project.org/)
- Přístup možný pouze ze školní sítě nebo z VPN - návod na https://internet.vse.cz/vpn/nastaveni-vpn/
- nastavení:
  - Protocol: SFTP
  - Hostname: eso.vse.cz
  - Port: 22
  - Username: xname do InSIS
  - Password: heslo do InSIS
- kdo nemá účet (např. protože se na předmět zapsal dodatečně), napíše email [správci serveru eso.vse.cz](https://eso.vse.cz)

## Jak nahrát stránky na server eso.vse.cz
- Po příhlášení uvidíte složku `public_html` - jedná se o [symlink](https://en.wikipedia.org/wiki/Symbolic_link) na složku `/home/httpd/html/users/xname/`
- Pokud ji nevidíte, klikněte na ikonu "domeček", která Vás vrátí na Váš domovský adresář na serveru `/home/xname/`, tady byste měli najít symlink `public_html`

![image](https://user-images.githubusercontent.com/20724910/193059355-ab4f3a22-9664-4aaa-80bb-f1ae67860603.png)

- Do `public_html` (resp. složka `/home/httpd/html/users/xname/`) budete nahrávat své stránky přetahováním souborů nebo složek
- Internetový odkaz na nahrané stránky bude odpovídat cestě k souborům, kde jste je nahrávali.
- Např.
  - `/home/httpd/html/users/xname/cv01/index.html` = https://eso.vse.cz/~xname/cv01/
  - `/home/httpd/html/users/xname/cv01/blog/index.html` = https://eso.vse.cz/~xname/cv01/blog/
  - `/home/httpd/html/users/xname/cv02/index.html` = https://eso.vse.cz/~xname/cv02/
  - `/home/httpd/html/users/xname/cv03/index.html` = https://eso.vse.cz/~xname/cv03/
  - `/home/httpd/html/users/xname/cv04/page/index.html` = https://eso.vse.cz/~xname/cv04/page/
  - `/home/httpd/html/users/xname/cv05/programme/data/index.html` = https://eso.vse.cz/~xname/cv04/programme/data/

## Otázky a odpovědi na GitHub Issues
- https://github.com/nvbach91/4IZ268-2018-2019-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2019-2020-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2020-2021-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2021-2022-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2022-2023-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2024-2025-ZS/issues + closed
- https://github.com/nvbach91/4IZ268-2025-2026-ZS/issues
- Slouží jako FAQ s informacemi ohledně úkolů, semestrálek, organizačních věcí předmětu, apod. kde si můžete najít odpovědi na otázky, které již byly zodpovězeny - používejte vyhledávání, případně si zakládejte nový Issue (vlákno).
- Pravidla:
  - Jasně naformulovat otázky.
  - Snažte se otázky formulovat konkrétně s příkladem, místo v kódu... Nedávejte tam celou semestrálku.
  - Lze použít např. https://jsfiddle.net/ nebo https://codepen.io/ pro sdílení kódu, nebo naformátovat přímo v textu Issue (zabalit kód do 3x zpětných apostrofů).
