#DOKUMENT SPECIFIKACE POŽADAVKŮ
___
**Projekt:** Integrace a testování klasifikačních metod pro deep learning

**Tým:** Pumprdlíci

**Členové:**

Vedoucí - David Bohmann, E-mail - bohmannd@gmail.com

Člen - Miroslav Havlíček, E-mail - mirha2009@seznam.cz

Člen - Přemysl Kouba, E-mail - kouba.prem@gmail.com

___
**Verze:** 1.1

###Historie dokumentu

<table>
  <thead>
    <tr><td>Datum</td><td>Verze</td><td>Popis</td><td>Autor</td></tr>
  </thead>
  <tbody>
    <tr><td>5. 3. 2016</td><td>1.0</td><td>Vytvoření prvotní specifikace</td><td>Miroslav Havlíček</td></tr>
    <tr><td>11. 3. 2016</td><td>1.0.1</td><td>Editace specifikace dle zadavatele</td><td>Miroslav Havlíček</td></tr>
    <tr><td>19. 3. 2016</td><td>1.1</td><td>Editace specifikace dle pana Moučka</td><td>Miroslav Havlíček</td></tr>
  </tbody>
</table>
___


## Obsah

[1. Úvod](#1-%C3%9Avod)

+ [1.1 Předmět specifikace](#11-p%C5%99edm%C4%9Bt-specifikace)

+ [1.2 Typografické konvence](#12-typografick%C3%A9-konvence)

+ [1.3 Cílové publikum, návod ke čtení](#13-c%C3%ADlov%C3%A9-publikum-n%C3%A1vod-ke-%C4%8Dten%C3%AD)

+ [1.4 Rozsah projektu](#14-rozsah-projektu)

+ [1.5 Odkazy](#15-odkazy)

[2. Obecný popis](#2-obecn%C3%BD-popis)

+ [2.1 Kontext systému](#21-kontext-syst%C3%A9mu)

+ [2.2 Funkce produktu](#22-funkce-produktu)

+ [2.3 Třídy uživatelů](#23-t%C5%99%C3%ADdy-u%C5%BEivatel%C5%AF)

+ [2.4 Provozní prostředí](#24-provozn%C3%AD-prost%C5%99ed%C3%AD)

+ [2.5 Omezení návrhu a implementace](#25-omezen%C3%AD-n%C3%A1vrhu-a-implementace)

+ [2.6 Uživatelská dokumentace](#26-u%C5%BEivatelsk%C3%A1-dokumentace)

+ [2.7 Předpoklady a závislosti](#27-p%C5%99edpoklady-a-z%C3%A1vislosti)

[3. Funkce systému](#3-funkce-syst%C3%A9mu)

+ [3.1 Klasifikace signálu](#31-klasifikace-sign%C3%A1lu)

 + [3.1.1 Popis a priorita](#311-popis-a-priorita)

 + [3.1.2 Události a odpovědi](#312-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.1.3 Funkční požadavky](#313-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

[4. Požadavky na vnější rozhraní](#4-po%C5%BEadavky-na-vn%C4%9Bj%C5%A1%C3%AD-rozhran%C3%AD)

+ [4.1 Uživatelská rozhraní](#41-u%C5%BEivatelsk%C3%A1-rozhran%C3%AD)

+ [4.2 Hardwarová rozhraní](#42-hardwarov%C3%A1-rozhran%C3%AD)

+ [4.3 Softwarová rozhraní](#43-softwarov%C3%A1-rozhran%C3%AD)

+ [4.4 Komunikační rozhraní](#44-komunika%C4%8Dn%C3%AD-rozhran%C3%AD)

[5. Další parametrické (mimofunkční) požadavky](#5-dal%C5%A1%C3%AD-parametrick%C3%A9-mimofunk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [5.1 Výkonnostní požadavky](#51-v%C3%BDkonnostn%C3%AD-po%C5%BEadavky)

+ [5.2 Bezpečnostní požadavky](#52-bezpe%C4%8Dnostn%C3%AD-po%C5%BEadavky)

+ [5.3 Kvalitativní parametry](#53-kvalitativn%C3%AD-parametry)

+ [5.4 Optimální konfigurace algoritmů](#54-optim%C3%A1ln%C3%AD-konfigurace-algoritm%C5%AF)

 + [5.4.1 Požadavky](#541-po%C5%BEadavky)

[6. Ostatní požadavky](#6-ostatn%C3%AD-po%C5%BEadavky)

+ [Dodatek A: Slovníček](#dodatek-a-slovn%C3%AD%C4%8Dek)

+ [Dodatek B: Analytické modely](#dodatek-b-analytick%C3%A9-modely)

___

## 1. Úvod

### 1.1 Předmět specifikace

Tento dokument specifikuje rozšíření aplikace Guess the Number, což je **software vyhodnocující data z měření EEG signálu**. Aplikace pracuje buďto s **online daty**, kdy je testovaný subjekt uzavřen do zvukotěsné komory a pomocí příslušných přístrojů **se snímá jeho mozková aktivita**, zatímco se na obrazovce před ním zobrazuje **sekvence čísel v rozsahu 1-9**. Další možnost je **offline režim**, kdy se aplikaci předají soubory ve formátu **Brain Vision**, ve kterých jsou uloženy data z měření. Aplikace je nasazena v prostředí katedry KIV na ZČU.
### 1.2 Typografické konvence
Dokument je členěn na kapitoly, které jsou označeny nadpisem úrovně 2, a které jsou dále strukturovány na podkapitoly, jež jsou označeny nadpisem úrovně 3. Tučným písmem označujeme důležité výrazy daného úseku textu a kurzíva je určena pro odborná slova a zkratky a modře jsou zvýrazněny hypertextové odkazy.

### 1.3 Cílové publikum, návod ke čtení

Dokument je určen především pro akademiky z výzkumného centra NTIS. Jmenovitě pak pro Ing. Lukáše Vařeku a pro vyučujícího předmětu ZSWI pana Ing. Romana Moučka Ph.D. 

Specifikace je psána s ohledem na to, aby byla pochopitelná i pro čtenáře, kteří nejsou znalí v problematice zkoumání mozkových vln. Jednotlivé odstavce na sebe téměř nenavazují, a tak se může čtenář pomocí obsahu vybrat cílové téma, které ho zajímá nejvíce.

### 1.4 Rozsah projektu

Cíl projektu je rozšířit aplikaci _Guess the Number_ o nové **algoritmy klasifikace předzpracovaného [EEG](#dodatek-a-slovn%C3%AD%C4%8Dek) signálu** (konkrétně se jedná o algoritmy obsažené v knihovně deeplearning4j.org), **testy a porovnání těchto algoritmů s již implementovanými algoritmy (např. vícevrstvý percepton (MLP))**. Nejedná se o kompletní vytvoření aplikace, ale pouze o rozšíření o nové klasifikační algoritmy.
### 1.5 Odkazy

* http://fulltext.sblog.cz/2013/01/09/deep-learning-budoucnost-strojoveho-uceni/ - článek s úvodem do problematiky metod, které jsou obsaženy v projektu deep learning
* https://gitter.im/deeplearning4j/deeplearning4j - chat vývojářů, kde řeší problémy s implementací knihoven deeplearning4j

## 2. Obecný popis

### 2.1 Kontext systému
**Popis aplikace**

_Guess the number_ je aplikace, která pracuje s **rozhraním mozek-počítač** a zpracovává EEG signál testovaného subjektu a podle příznaků hádá číslo, které si subjekt myslí. Aplikace je vyvíjena již delší dobu a obsahuje více funkčních klasifikačních algoritmů a metod pro předzpracování signálu mozkových vln. Autorem aplikace je pan Ing. Lukáš Vařeka, který je členem výzkumného týmu centra NTIS a studenti FAV, kteří se podíleli na projektu v rámci předmětu ZSWI.

**Průběh experimentu**

Měřený subjekt si vybere číslo **1 – 9**, nikomu svoji volbu neprozradí, následně je osazen EEG elektrodami Fz, Cz, Pz. referenční a zemnící elektrodou, přesune se do zvukotěsné komory, kde je vystaven stimulaci čísly 1 – 9 zobrazenými na monitoru, snímá se nejen EEG signál, ale též synchronizační značky, které souvisí s bliknutím čísla na monitoru. Cílem aplikace je vyhodnocení naměřených EEG signálů a uhodnutí čísla, které si testovaný subjekt myslí. Signál je v podobě vstupních dat segmentován na [epochy] (#dodatek-a-slovn%C3%AD%C4%8Dek), ze kterých jsou **extrahovány příznaky**. Následně probíhá  **klasifikace signálu**, kdy se hledá [_komponenta P300_] (#dodatek-a-slovn%C3%AD%C4%8Dek), jejíž výskyt se předpokládá v epochách spojených s myšleným číslem.

### 2.2 Funkce produktu

Funkce výsledného produktu spočívá v rozhraní GUI, které umožní **využití několika daných klasifikačních algoritmů a jejich snadné porovnání na základě jejich úspěšnosti**. Uživatel by měl být schopen v uživatelském rozhraní zvolit kombinaci metod pro předzpracování signálu (_Waveletová transformace, Matching Pursuit_ nebo _Hilbert-Huangova transformace_) a metod pro klasifikaci signálu (_K Nearest Neighbours, Linear Discriminant Analysis, Support Vector Machines, Korelace_). K metodám pro klasifikaci signálu máme za úkol přidat metody _Stacked Denoising Autoencoders_ a _Deep belief Networks_. GUI zároveň umožňuje **nastavit potřebné parametry**  jako vstup souboru s daty nebo další informace potřebné pro chod algoritmů.

### 2.3 Třídy uživatelů

Aplikace bude využívána akademickými a výzkumnými pracovníky z výzkumného centra NTIS a předpokládá se tedy problematiky znalý uživatel.

### 2.4 Provozní prostředí

Celý projekt musí fungovat na počítači, který má následující minimální konfiguraci: Intel Core i7 2.70 GHz, RAM 4 GB, 64-bitový systém. Program musí fungovat na Windows s nainstalovanou Javou JRE 1.8.

### 2.5 Omezení návrhu a implementace

* Vzhledem ke stávající implementaci aplikace v jazyce Java bude zapotřebí vyvíjet v tomto jazyce. Konkrétní verze SDK používaná v aplikaci je verze 1.8.
* Pro vývoj projektu je také již využíván verzovací systém Git.
* Dokumentace musí být psána v anglickém jazyce.


### 2.6 Uživatelská dokumentace

Vzhledem k charakteru zadaného projektu není zadavatelem vyžadována uživatelská dokumentace. Zadavatel vyžaduje pouze protokol o testování pro různé parametry a nastavení metod pro _deep learning_ bude uvedena výsledná spolehlivost (accuracy) klasifikace + srovnávací tabulky s původními klasifikátory – zde asi postačí MLP. Dokument musí být sepsán v anglickém jazyce.

### 2.7 Předpoklady a závislosti

* Projekt je **závislý na knihovnách** obsahujících algoritmy pro předzpracování signálu. Tyto knihovny jsou uloženy v umístění projektu v podsložce **/lib**.



## 3. Funkce systému

### 3.1 Klasifikace signálu

#### 3.1.1 Popis a priorita

Aplikace již  obsahuje několik algoritmů pro předzpracování signálu a extrakci příznaků. Dále projekt obsahuje algoritmy, které provádějí klasifikaci signálu. Cílem projektu je již naimplementované klasifikační metody z knihovny **deeplearning4j.org** napojit do projektu a vhodně nastavit jejich parametry tak, aby se zvýšila spolehlivost klasifikace. Data potřebná k ověření správného nastavení parametrů jsme obdrželi od zadavatele. 
Jedná se o následující klasifikační algoritmy:

* _Stacked Denoising Autoencoders_
* _Deep belief Networks_

#### 3.1.2 Události a odpovědi
**Uživatelským vstupem** bude výběr **konkrétního algoritmu** na klasifikaci signálu a předání **souboru s vstupními daty**. Program načte data a **extrahuje příznaky**, které následně předá vybrané klasifikační metodě a **výstupem programu je číslo s  nejvyšším skóre**.

#### 3.1.3 Funkční požadavky

* uživateli bude umožněno zvolit si nové metody pro klasifikaci v GUI
* uživatel může nastavit parametry klasifikace v GUI
* uživatel si může zvolit práci s online nebo s offline daty

## 4. Požadavky na vnější rozhraní

### 4.1 Uživatelská rozhraní

GUI této aplikace je již vytvořená a cílem našeho projektu přidat naimplementované algoritmy do GUI , viz pole pro výběr metody pro extrakci příznaků a klasifikační metody pro trénování.

### 4.2 Hardwarová rozhraní

Pro tento projekt není specifikováno.

### 4.3 Softwarová rozhraní

Softwarové rozhraní, které budeme používat je pouze rozhraní již existujícího programu. Metody deeplearningu vyžadují pro svoji funkčnost uspořádání knihoven pomocí nástroje _Maven_.

### 4.4 Komunikační rozhraní

K načítání online dat je využívána architektura server a protokol TCP.

## 5. Další parametrické (mimofunkční) požadavky

### 5.1 Výkonnostní požadavky

Základní požadavky na efektivní kód - nepsat struktury, které by zbytečně zpomalovaly chod algoritmu.

### 5.2 Bezpečnostní požadavky

Vzhledem k tomu, že projekt nepracuje s žádnými citlivými daty, tak nejsou vyžadovány žádné bezpečnostní požadavky.

### 5.3 Kvalitativní parametry

Pro obě metody musíme vytvořit vlastní _Java_ třídu. V projektu musíme dodržovat stávající zápis kódu, tzn. Odsazování, vhodně volené názvy proměnných a metod a základní členění kódu. Komentáře v kódu a _javadoc_ musejí být v anglickém jazyce, stejně jako ostatní názvy proměnných a metod v kódu.

### 5.4 Optimální konfigurace algoritmů

Po naimplementování klasifikačních metod je nutné **otestovat spolehlivost implementovaných algoritmů**. Nejdůležitější bude nalézt správnou konfiguraci parametrů těchto algoritmů, při které algoritmus dosáhne **nejvyšší úspěšnosti klasifikace** na testovacích datech, která jsme obdrželi  od zadavatele.

#### 5.4.1 Požadavky
* 1 : Nalézt optimální konfiguraci klasifikačních algoritmů
* 2 : Ověřit, který z algoritmů má vyšší procento úspěšnosti

## 6. Ostatní požadavky
* Názvy tříd, metod, atributů apod. stejně jako dokumentace Javadoc budou uvedeny v anglickém jazyce.
* Zapojení námi implementovaných tříd do existujícího systému, aby se nezměnila jeho funkčnost a ovladatelnost

## Dodatek A: Slovníček

<table>
<thead><td>Zkratka / Výraz</td><td>Popis</td></thead>
<tr><td>EEG</td><td>"Electroencephalography" - proces měření elektrické aktivity na povrchu hlavy.</td></tr>
<tr><td>Epocha</td><td>Pevně dané okolí stimulu v měřeném signálu.</td></tr>
<tr><td>Komponenta P300</td><td>Typ ERP komponenty vznikající při rozhodovacím procesu mozku.</td></tr>
<tr><td>ERP</td><td>"Event related potencial" - zaznamenaná odpověď mozku na nějakou vnímatelnou událost.</td></tr>
</table>

## Dodatek B: Analytické modely