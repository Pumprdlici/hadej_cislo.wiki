<h1 name=title> Objektový návrh aplikace </h1>
___
**Projekt:** Integrace a testování klasifikačních metod pro deep learning

**Tým:** Pumprdlíci

**Členové:**
<table name=team>
<tr><td>Vedoucí - David Bohmann, <a href="mailto:bohmannd@gmail.com?subject=Guess the number">E-mail: bohmannd@gmail.com</a></td></tr>

<tr><td>Člen - Miroslav Havlíček, <a href="mailto:mirha2009@seznam.cz?subject=Guess the number">E-mail: mirha2009@seznam.cz</a></td></tr>

<tr><td>Člen - Přemysl Kouba, <a href="mailto:kouba.prem@gmail.com?subject=Guess the number">E-mail: kouba.prem@gmail.com</a></td></tr>

</table>
___

<h2 name=toc> Obsah </h2>
</br>
<p><a href="#introduction">1. Úvod</a></p>
<ul>
   <li><a href="#purpose">1.1  Účel systému</a></li>
   <li><a href="#vocabulary">1.2  Slovníček definic, pojmů a zkratek</a></li>
   <li><a href="#reference">1.3  Odkazy na další dokumenty</a></li>
</ul>

<p><a href="#part2">2.  Kontext a architektura systému</a></p>
</br>
<ul>
   <li><a href="#context">2.1  Kontext systému</a></li>
   <li><a href="#architecture">2.2  Architektura systému, přehled podsystémů</a></li>
   <li><a href="#requirements">2.3  Zvolená technologie, programovací jazyk ad., důvody</a></li>
</ul>

<p><a href="#input" >3.  Typy informací zpracovávané systémem</a></p>
<p><a href="#design">4.  Návrh systému</a></p>
<ul>
   <li><a href="#classes"> 4.1  Přehled tříd</a></li>
   <li><a href="#DBA"> 4.2  Deep belief Networks</a></li>
   <li><a href="#SDA"> 4.3  Stacked Denoising Autoencoders</a></li>
   <li><a href="#main"> 4.4  Main Frame</a></li>
</ul>
<p><a href="#todo">5.  Přiřazení tříd programátorům</a></p>
___
<!--                           beginning of part 1                             -->
<h2 name=introduction>1. Úvod</h2>

<!--                             purpose                                -->
<h3 name=purpose> 1. 1. Účel systému </h3>

<p>Účelem systému je rozšíření aplikace Guess the Number, což je software vyhodnocující data z měření EEG signálu. Aplikace pracuje buď s online daty, kdy je testovaný subjekt uzavřen do zvukotěsné komory a pomocí příslušných přístrojů se snímá jeho mozková aktivita, zatímco se na obrazovce před ním zobrazuje sekvence čísel v rozsahu 1-9 či v offline režimu, kdy se aplikaci předají soubory ve formátu Brain Vision, ve kterých jsou uloženy data z měření. Aplikace je nasazena v prostředí katedry KIV na ZČU. </p>
</br>
<p>Na následujících stránkách bude popsán účel s přehledem částí rozšíření. Dále zde bude popsána použitá technologie a která data budou zpracována. Na konci je pak přiřazení tříd programátorům.</p>

<!--                                 vocabulary                                -->
<h3 name=vocabulary> 1. 2. Slovníček definic, pojmů a zkratek</h3>
Struktura slovníku je následující:
<table>
<tr><td>zkratka/výraz</td><td>vysvětlení</td></tr>
<tr></tr>
<tr><td><b>EEG</b></td><td>"Electroencephalography" - proces měření elektrické aktivity na povrchu hlavy.</td></tr>
<tr><td><b>offline režim<b></td><td> - aplikace používá data z již proběhlých měření, která jsou dostupná v laboratoři</td></tr>
<tr><td></td><td></td></tr>
</table>

<!--                                  reference                              -->
<h3 name=reference> 1. 3. Odkazy na další dokumenty </h3>
<p><a href="https://github.com/Pumprdlici/hadej_cislo/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF">https://github.com/Pumprdlici/hadej_cislo/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF</a> - dokument specifikace požadavků</p>
</br>
<p><a href="https://github.com/NEUROINFORMATICS-GROUP-FAV-KIV-ZCU/guess_the_number">https://github.com/NEUROINFORMATICS-GROUP-FAV-KIV-ZCU/guess_the_number</a> - github původního projektu, který je rozšířován</p>

<!--                                  beginning of part2                          -->
<h2 name=part2> 2. Kontext a architektura systému</h2>

<!--                                  context                                  -->
<h3 name=context> 2. 1. Kontext systému </h3>
Na následujícím digramu je znázorněn kontext systému a jeho využití uživatelem.

<img src="https://cloud.githubusercontent.com/assets/7311292/6747298/7165ff42-ced7-11e4-979d-bac99fb9cb41.png" alt="obrázek - znázornění kontextu systému a jeho využití uživatelem" align=middle>

<!--                                architecture                                  -->
<h3 name=architecture> 2. 2. Architektura systému, přehled podsystémů</h3>

Aktuální systém se obecně skládá z následujících částí:

* Uživatelské rozhraní programu
* Komunikační rozhraní pro vstup dat (TCP protokol)
* Zpracování vstupních dat
* Třídy s algoritmy pro extrakci příznaku ze signálu a následnou klasifikaci
* Rozhraní pro trénování zmíněných algoritmů a jejich testování
* Třídy pro dodatečnou práci s daty (výpočty, konstantní atributy atd.)

Z **uživatelského rozhraní** se vyvolávají jednotlivé požadavky na činnost systému, což typicky bývá výběr zdroje dat, který může být obsloužen **komunikačním rozhraním**. Přijatá data jsou poté **zpracována** a signál rozdělen na jednotlivé <b>epochy</b>, které se předávají třídám pro **extrakci příznaku a klasifikaci** (algoritmy pro klasifikaci také vyžadují vytvoření **trénovacích dat**). Výsledky klasifikace jsou vráceny na uživatelské rozhraní. Část pro **trénování algoritmů** lze spouštět mimo hlavní část programu, přičemž využívá již vytvořených **vstupních souborů pro trénování**, které aplikuje na algoritmy obsažené v části s třídami klasifikace.

Předmětem našeho projektu je pak část **uživatelského rozhraní** a práce se **třídami pro extrakci příznaku a klasifikaci**, tyto části jsou popsány v čási <a>Návrh systému</a>.

<!------------------                           requirements                   ------------>
<h3 name=requirements> 2. 3. Zvolená technologie, programovací jazyk ad., důvody</h3>

Systém je dle požadavků specifikace vyvíjen pro 64-bit operační systém Windows 7(a novější), v programovacím jazyce Java s JDK či JRE 1.8. Další podmínkou pro běh aplikace je nainstalovaný Apache Maven Project.

<h2 name=input> 3. Typy informací zpracovávané systémem</h2>
Systém pracuje s několika typy vstupních souborů. Konkrétně se jedná o:

* konfigurační soubory tříd a knihoven na extrakci příznaku a klasifikaci ve formátu _XML_
* soubory s naměřenými daty (pro offline testování aplikace) označené koncovkami _.avg_, _.vhdr_ a _.vmrk_
* soubor s daty pro trénování klasifikačních algoritmů - _set2_

Výstupními daty jsou pak **logy aplikace** a soubory, které vzniknou **trénováním klasifikačních algoritmů**(typicky mají koncovku <i>.txt</i> či <i>.classifier</i>).

<h2 name=design> 4. Návrh systému</h2>

<p>Systém vyvíjený v rámci tohoto projektu přídá třídy pro <b>klasifikaci vektorů příznaků</b>. Úprava stávající aplikace proběhne v balíku <b><i>icp.application.classification</b></i>, kam budou přidány výše zmíněné třídy - ty budou sloužit jako samostatné moduly, nemělo by tedy být nutné provádět úpravy na již implementovaných třídách. Uživatelské rozhraní(MainFrame z balíku <b><i>icp.online.gui</b></i>) bude rozšířeno o možnosti použití těchto tříd. </p>

<h3 name=classes> 4.1 Přehled tříd</h3> 

<b>Balík <i>icp.application.classification</i>:</b>

* Deep belief Networks

* Stacked Denoising Autoencoders

<b>Balík <i>icp.online.gui</i>:</b>

* MainFrame

* ClassificationSelector

<h3 name=DBN> 4.2  Deep belief Networks </h3>

<h3 name=SDA> 4.3  Stacked Denoising Autoencoders</h3>

<h3 name=main> 4.4  Main Frame</h3>

<h2 name=todo> 5.  Přiřazení tříd programátorům</h2>
<p>V tabulce je rozepsáno která třída byla přidělena které osobě v týmu</p>
<table>
<tr><td><b><i>Třída</i></b></td><td><b><i>Programátor</i></b></td></tr>
<tr><td>Deep belief Networks</td><td>David Bohmann</td></tr>
<tr><td>Main Frame</td><td>Miroslav Havlíček</td></tr>
<tr><td>Stacked Denoising Autoencoders</td><td>Přemysl Kouba</td></tr>
</table>