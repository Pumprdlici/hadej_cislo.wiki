# Objektový návrh aplikace
___
**Projekt:** Integrace a testování klasifikačních metod pro deep learning

**Tým:** Pumprdlíci

**Členové:**
<table>
<tr><td>Vedoucí - David Bohmann, <a href="mailto:bohmannd@gmail.com?subject=Guess the number">E-mail: bohmannd@gmail.com</a></td></tr>

<tr><td>Člen - Miroslav Havlíček, <a href="mailto:mirha2009@seznam.cz?subject=Guess the number">E-mail: mirha2009@seznam.cz</a></td></tr>

<tr><td>Člen - Přemysl Kouba, <a href="mailto:kouba.prem@gmail.com?subject=Guess the number">E-mail: kouba.prem@gmail.com</a></td></tr>

</table>
___

## Obsah

___

## 1. Úvod

Tento dokument slouží ke znázornění návrhu systému a analýze jeho částí pro následnou implementaci. Postupně bude popsán účel systému, jeho kontext spolu s přehledem jednotlivých částí a odůvodněním volby jednotlivých technologií a co za data budou systémem zpracovány. Nakonec budou detailněji rozepsány jednotlivé části na úroveň samotných tříd a také rozpis, který programátor z týmu je bude řešit.

### 1. 1. Účel systému

Účelem systému (resp. cíl projektu) je klasifikace **EEG** signálů z **offline dat**(soubory), či právě probíhajícího měření. Měření spočívá v zobrazovaní čísla v rozmezí 1 až 9 testované osobě. Osoba reaguje na vjem stimulem, ten je poté odeslán ke zpracování. Aplikace poté zpracuje vstupní data, ty vyhodnotí a určí skóre pro možná čísla. Číslo s nejvyšším skóre je pak s nejvyšší pravděpodobností to, které bylo osobou myšleno.

### 1. 2. Slovníček definic, pojmů a zkratek
Struktura slovníku je následující:
<table>
<tr><td>zkratka/výraz</td><td>vysvětlení</td></tr>
<tr></tr>
<tr><td><b>EEG</b></td><td>"Electroencephalography" - proces měření elektrické aktivity na povrchu hlavy.</td></tr>
<tr><td><b>offline data<b></td><td> -  data z již proběhlých měření dostupná v laboratoři</td></tr>
<tr><td></td><td></td></tr>
</table>

### 1. 3. Odkazy na další dokumenty 

### 2. Kontext a architektura systému

### 2. 1. Kontext systému
<img src="https://cloud.githubusercontent.com/assets/7311292/6747298/7165ff42-ced7-11e4-979d-bac99fb9cb41.png" alt="znázornění kontextu systému a jeho využití uživatelem" align=middle>
### 2. 2. Architektura systému, přehled podsystémů

### 2. 3. Zvolená technologie, programovací jazyk ad., důvody

## 3. Typy informací zpracovávané systémem

## 4. Podsystémy

### 4.1. 

## 5. Přiřazení tříd programátorům
