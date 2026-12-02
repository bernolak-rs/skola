# Prednaska 1

### Poziadavky na absolvovanie
- 2 semestralne prace
- 30/50 minimum
- skuska 13/25, 13/25 (pisomna, ustna) minumum

### Vyznam pouzivanie vhodnych US
- rychlost aplikacie
	- setrenie energie
	- AI ekologicky neusporne
- pamatova narocnost
- rychlejsi vyvoj aplikacie
Hardver nikdy nesplni vsetky naroky

# Prednaska 2
### Ako vybrat vhodnu US
- Disk alebo operacna pamat
- *Explicitna implementacia je vseobecne lepsie, pre potencionalne menutie pamate* 
### Memory Manager
- Eliminacia memory manazera - vytvoritit listovu strukturu kde budeme ukladat volne miesto, kde alokujeme miesto na zaciatku -> zrychli program
- v jave sa da nastavit mnozstvo RAM, ktore ma program k dispozicii

### B-strom
Preorder - najskor otec, potom synovia
Postorder - najskor synovia, potom otec3
In Order - zlava doprava
BVS nepodporuje duplicitu klucov, ale vieme prisposobit linearnym zoznamom

### Cvicenie 2
OOP
- enkapsulacia - zapuzdrenie atributov a metod
- dedicnost - subclass dedi vsetky atributy aj metody (aj private, ale nema priamy pristup)
- access modifiers - chrani kod a robi prehladnejsi interface triedy
	- public
	- private
	- protected
- polymorfizmus - 
- interface dovoli viacnasobnu dedicnost, hierarchia dovoli dedit len z jednej triedy

# Prednaska 3
Pokial ma prehliadka zlozitost O(n), tak mozme hovorit, ze ju nepodporuje, lebo nema vyznam. Mozme pouzit LinkedList

Primarny kluc musi byt unikatny
Sekundarne kluce nemusia byt unikatne

Struktury vychadzajuce z BVS nepodporuju viacrozmerne vyhladavanie

**Segmentovy strom**


**K-D strom**
- K-dimenzionalny strom
- mozme efektivne naplnit strom ak mu dame linkedlist, kde hodnoty zoradime podla x, vyberieme median (root) a z dvoch mnozin zase zoradime podla y a opakujeme
- pokial mazeme a bubleme nadol, malo by to byt maximalne k-krat (mozno k+1)
- poslednu situaciu z poznamiek nemusime vediet na skusku
- v semestralke nemusi byt delete
- delete je velmi zlozity na implementaciu

**Quadstrom**
- dvojrozmerny strom
- konstruktor potrebuje minimum a maximum pre x a y
- vratit stred
- narocne urobit co najvseobecnejsie
- hlbka moze byt prilis velka -> pamatovo neefektivna
- nastavime maximalnu vysku stromu, pokial dosiahneme maximum, tak do posledneho budeme davat zoznam do ktoreho budeme vkladat zaznamy
- mozme drzat zoznam v kazdom vrhole a vkladat do linkedlistov objekty, ktore sa nedaju posunut nizsie
- vysoko efektivny pri bodovych datach, horsie pri obdlznikoch

# Prednaska 4
**Octstrom**
- vhodny pri detekcii obrazu
**Redukcia farebnej hlbky**
- z RGB 2^24 urobime jeden bajt, kde vyberieme 8 farieb, ktore predstavuju nahradu a optimalizaciu - spriemerujeme farby
- vyuzite hlavne v starych web strankach
- oct-strom bol typickym riesenim - orezeme menej vyznamne bity

**Stromy**
Mozme:
- vyvazovat strom - vysoka rezia
- vlozit nahodnost, aby sme predisli zoradenenemu vkladaniu - nebude to dokonale

### AVL strom
- Andelson-Velskij a Landis strom (podla mien, asi autori)
- najjhorsie o 45% moze zdegenerovat
find:
- typicky vychadza z BVS - moze dedit - **find** je identicke
vkladanie:
- pri **vkladani**, ak nemame referenciu na otca, vkladame cestu do zasobnika
- ratazme rozdiel velkosti medzi lavym a pravym synom (podla poctu vrcholov) vlavo -1 a vpravo +1
- pri vkladani mozme spravit bud jednoduchu lavu alebo pravu rotaciu alebo lavo-pravu alebo pravo-lavu
- vynimka ak dostaneme ±2
mazanie:
- mazeme podpobne ako pri BVS - vymazeme a nahradime inorder/postorder nasledovnikom
- po rotacii musime upravit vyvazovacie faktory najskor v podstrome, potom smerom hore az po root
- vynimka ak dostaneme ±1

### Splay tree
- samoorganizujuci BVS
- operacie splay na vrhole N nam vrati strom s korenom N
- vhodny na vyhladavanie castych prvkov, na vrchole mame prvky ku ktorym chceme casto pristupovat

### Treap
- Tree(BVS) + heap
- Heap - otec musi mat vacsiu prioritu ako syn
- priorita - komparator funkcia
- Kluc(BVS) - Priorita(Heap)
- priorita je interna, pouzivatel k nej nema pristup a ani ju nenastavuje, API vyzera podobne ako BVS
- vyuziva nahodnost pridelovania priorit pre balancovanie
- pri vkladani vlozime ako do BVS a potom rotujeme kym nesedia priority
- pri mazani rotujeme nadol po list a potom vymazeme

### 2-3 strom
- perfektne vyvazeny strom - dlzka cesty do kazdeho listu je rovnaka
- kazdy strom ma 2-3 potomkov
- klucom moze byt cokolvek
- viaccestny strom :(
- vkladanie do obrazkov treba vediet - matematicky zapis netreba

# Cvicenie 4 - Semestralna prace pokyny
**AUŠ S1**
- Termin: Pondelok 12:00
**Quad tree**
- zoznam na kazdom node alebo na liste - vkladame 2rozmerny objekt, kluc musi byt univerzalny - kluc definovany ako "komparator" - bude vediet robit compare, nemal by to byt double
- x, y alebo 2d priestorovy objekt (obdlzniky) - nemusime vediet vkladat, staci objekt

**K-D tree**
- pocet dimenzii - kluc musi byt porovnatelny, vracia -1, 0, 1, 
- jedno Generikum implementuje compare a posielame mu dimenzie (Comparator)
- moze byt na jednu K, K alebo na 2 K implements comparator, V implementuje do stringu genericke triedy
- intervalove hladanie na K-D strome je najtazsia implementacia z tejto casti, in order a zlozitost musi byt vzdy lepsia ako N, idealne co najmensia

Mozem vyhadzovat vynimky? - Samozrejme

**Tester**
- Oscilacia okolo prazdnej struktury - rovnaka pravdepodobnost na insert a delete
- Ale treba aj testovat plne struktury - bud naplnime a potom oscilujeme s rovnakou pravdepodobnostou alebo zvysime pravdepodobnost insert oproti delete
- Moze nam to padat na inserte ale moze byt chyba aj v delete, mohlo to byt 1000 operacii dozadu
- Cakame 1000 prvkov, ale najdeme len 900, moze byt chyba pri rotacii a chybna referencia na koren
- Mozme testovat cely sorted inorder strom s arraylistom v ktorom mame kopie
- Kontrolavat aj cez rovnaky seed
- Ak dostaneme chybu na 10000 kroku, tak skusime najst nasadu pomocou iterovania cez nasada a hladame do 10 operacii prejavenie chyby
- snazime sa najst chybu do 5-10 minut, ak nenajdeme musime najst sposob, ak najst chybu
- treba otestovat AVL
- find - porovname interval zo stromu a z arraylistu, dolezite porovnavat data a nie len pocet
- robime rovnake operacie aj na quadstrome aj na k-d strome

# Prednaska 5
### 2-4 strom
- 2-3-4 strom

### RB strom
- modifikacia 2-4 stromu na binarny tvar
- boolean hodnota ci red alebo blue (nar. isRed)
- koren je cierny, cerveny ma vylucne ciernych synov

### AA strom
- modifikacia 2-3 stromu na binarny tvar
- ma level ktory zabezpecuje vlastnosti stromu - level je opak hlbky, listy su 1 a najvyssi level je koren

### Tango strom
- ak mame vopred data a potrebujeme vediet pocetnost pristupu k datam
- vyuziva system preferovanych ciest - vytvorime kostru a pridame im stromy podla pocetnosti pristupu
- ma zlozitost O(log(log(n)))

### Znakovy strom - Trie (casto na skuske)
- vyska zavisi od najdlhsieho slova
- pouzivany na vyhladavanie pomocou klucovych slov

### Skip - zoznam
- vhodne ked mame data v linked liste, tak mozme na tom postavat skip - zoznam
- trivialna implementiacia
- vyhladavanie amortizovana O(log(n))

## Prioritny front
- priorita nie je unikatna
- priorita by sa mala dat menit
- mozme implementovat RB alebo AVL stromom
### Fibonacciho halda
- implementacia prioritneho frontu
- implementovana **obojstrannym zretazenym zoznamom**
- pri inserte rastie do sirky a pri delete sa stlaci do vysky
- insert chceme robit s O(1)
- mozme implementovat pomocou viaccestneho stromu na jednotlivych uzloch retazca
- ked stale vkladame tak degeneruje do sirky -> zretazeneho zoznamu
- znacime si do dynamickeho pola referencia podla stupna(pocet priamych synov)

**test bude po fibonacciho haldu**

# Cvicenie 5
**test bude po fibonacciho haldu**

checkpoint 2 - dokumentacia

checkpoint 1 - oprava:
- potencionalne doku k AI - skopirovat konverzaciu s chatom
- treba povolit duplicity v oboch stromoch

# Semka 1 - Checkpoint 2
Quad trees:
https://github.com/mimicat13/java-simple-quadtree : algs4.jar
https://github.com/DanySK/java-quadtree : java-quadtree-1.0.2.jar + kotlin-stdlib-2.2.0.jar
[https://github.com/locationtech/jts](https://github.com/locationtech/jts/tree/master/modules/core/src/main/java/org/locationtech/jts/index/quadtree) : jts-core.jar
modules/core/src/main/java/org/locationtech/jts/index/quadtree

K-D trees:
https://github.com/mgruben/Kd-Trees
https://github.com/plamenabrezova/kdtree
https://github.com/morkev/kd-trees

Dependencies:
algs4.jar
jts-core.jar

# Prednaska 6
- budeme balit a zapisovat v blokoch, aby sme nacitavali a predstavovali jeden cluster na harddisku (na SSD to je jedno)
## Parovacia halda
- vsetko sa da implementovat operaciou **paruj**
- paruj priradi korenu s vyssou prioritou koren s nizsou prioritou ako syna

## Struktury v persistentnej pamati
- data su v suboroch a my s nimi vieme efektivne a rychlo pracovat
- pracujeme na operacnej pamati a nacitame si iba to co treba
- budeme citat a zapisovat pole bajtov
- bottleneck je kolkokrat citame alebo zapiseme na disk (chceme ho minimalizovat)
- kvoli harddisku vzdy implementujeme, tak ze pracujeme s blokom pamati, aby to bolo efektivne na HD

# Cvicenie 6
- pisali sme test 1 a semka 1 kontrola rozpracovania

## Cast 3
MVP - model, view, presenter design pattern
model - jadro aplikacie, ktore pracuje s datami
view - pohlad - okno, formular
presenter - logicky spojovnik medzi view a modelom

MVC - model, view, controller

Na view nesmieme posielat Listy vysledkov, posleme vysledky v stringoch. O to sa postara controller alebo presenter (VYSSIE NIKDY).

# Prednaska 8
## Heap file
- implicitna neutriedena tabulka na disku -> neefektivne vyhladavanie
- seek() -> nastav sa na miesto v pamati
- budem appendneme alebo ak sa nenaseekujeme na koniec tak prepiseme stare data
- do binarneho suboru mozeme zapisovat pomocou kniznice
- mazanie v strede nie je zvycajne podporovane -> nastavime cast pamate na neplatnu
- bitset pre platnost a 0 pre neplatny a 1 pre platny
- SEMKA -> drzime si pocet platnych zaznamov a neplatne zoradime na koniec
- mozme si aj pamatat pre jednotlivy ci je platny neplatny

## Hashovanie
- priame hashovanie - kluc je hash
### HashTable
Riesenie kolizii:
- implementovana pomocou otvoreneho adresovania - probingu - zle
- implementovane pomocou retazenia
	- overflow oblast - buckety
	- pomocna struktura na indexe (linkedlist alebo strom)
### HashFile
- staticke hashovanie
- neutriedeny subor pomocou transformacie kluca
- pocet lievikov (velkost clustra - metadata) / velkost bloku pamate
**preplnujuce bloky** 
- pamatame si bud index alebo adresu a pomocou nich sa zretazujeme na blok neskor v pamati, toto mozme opakovat kolko chceme, efektivita klesa
- porovnavame kluce pomocou equals
- duplicity nie su povolene
- neplatna adresa/ na prazdny blok = -1
- ked vymazeme vsetky zaznamy z bloku, tak mozme drzat v operacnej pamati volne bloky
- na konci mozme skratit, skontrolujeme aj predosli blok ci nie je prazdny, nesmieme zabudnut na prestavnie referencii na tieto bloky
- preplnujuce bloky su v osobitnom subore
## Dynamicke hashovanie
- binarny znakovy strom - trie - ten je v operacnej pamati
- aj manazovanie volnych blokov je v operacnej pamati
- na liste stromu je index, ktorym sa mozme naseedovat do suboru na chcene miesto a zistime, ci sa tam dany zaznam nachadza
- prazdne bloky nebudu existovat ozkaz v extronom uzle bude -1
### Implementacia dynamickeho hashovania
Trieda DynHash:
- DynHash(velkost clustra na disku, ) - v konstruktore otvarame zapisovanie a vytvorime nejaky destruktor na zavretie writeru/readeru
- root na vrchol trie (trie implementovany len cez 2 triedy internal a external node)
- blockCount
- binary file
- record -> prazdny zaznam na pomoc so ziskavanim metadat
- pre testovanie sekvencny vypis, kde deserializujeme binarny subor na kontrolu, klasicky vypis triedy a atributov s hodnotami

Trieda Block:
- validCount -> pocet platnych recordov int
- records[] -> v recordoch bude blockCount z dynhash zaznamov
- funckia getSize() virtualna abstrakta -> int
- getBytes() -> byte[]
- fromBytes(byte[])

Trieda Record
- funckia getSize() -> int
- getHash() -> bitset
- getBytes() -> byte[]
- fromBytes(byte[])
- byteArray v operacnej pamati na konverziu medzi bytom a atributmi
- newRecord() -> Record
- equals -> 0/1

Interface
- funckia getSize() -> int
- getBytes() -> byte[]
- fromBytes(byte[])

Da sa spravit recovery operacia na trie, ak sa nekorektne ulozi

# Prednaska 10
## Rozsiritelne hashovanie
- v operacnej pamati bude dynamicke pole celych cisel namiesto TRIE
- zdojnasobenie adresara nam prida cifru na binarnej urovni (do pola):
	- 0, 1 -> 00, 01, 10, 11
	- poravnavame adresy na zaklade cifry naviac: 1 -> 2
	- adresy sa posunu na dalsi blok
- nevyhodou je, ze mozme rozdelit posledny bit a budeme mat maximalnu velkost pola, aj ked tam mame malo zaznamov -> vysoke vyuzitie operacnej pamate

## Linearne hashovanie
- vyuziva malo RAM, fixna velkost pouzitej pamate
- drzime si bloky v subore
- mame pointer na split, ktory drzi miesto ktore budeme dalej rozdelovat (nemusi byt plne)
- modulo zvacsujeme 2x na druhy hash, aby bloky pripojime na koniec
- posuvame split pointer po indexe, ak je hash hodnota mensia ako split pointer pouzivame aj druhu hashovaciu funckiu
- v pamati je split pointer a 1 modulo, pripadne odkaz ne preplnujuce bloky
- drzime index a z neho si pocitame adresu pomocou velkosti bloku
- skracujeme na konci a prehashujeme polovicnou hash funkciou toho bloku
- zvacsovanie a skracovanie nastane pri prekroceni nejakeho skracovacieho/zvacsovacieho faktoru
	- treba podmienky navrhnut rozumne, da sa to zacyklit xd
- split prida vzdy jeden blok na koniec, ale mozme splnat podmienku rozsirenia v cykle
- preplnujuci subor je velmi vyuzity oproti ostatnym hashovacim suborom

## Externe triedenie
- 2x citam, 2x zapisujem
- neutriedeny subor -> subor s rastucimi monotoniami -> roztriedeny subor
- nacitavame do buffru a zapisujeme do monotonie, az kym namame vacsie hodnoty
	- ked minieme vytvarame novu monotoniu
## Utriedeny subor
- mozme nechat medzery, kde bud mozme zapisat alebo lahsie posunieme data a nemusime posuvat vsetky data do konca -> nerobime to kompaktne, vhodne ak robime malo insertov
- mozme pouzit binarne vyhladavanie, ale!
- lepsie je interpolacne hladanie, kde namiesto stredu odhadujeme poziciu na zaklade rozsahu klucov, napr.: ± 30% suboru, a skontrolujem vacsi/mensi ako pri bisekcii
### Nesuvysli utriedeny subor
- odkazuje sa na dalsi blok zoradenia -> vyhladavanie neefektivne

# Cvicenie 10
- BIN alebo TXT súbor, z ktorého načítam databázu a v ktorom budem mať riadiace informácie (metadáta).
- Treba dve inštancie `DynHashFile` – jednu podľa GPS a druhú podľa ID.
- Nová aplikácia, vyhádzať zbytočné časti ako KDStrom, QuadStrom a podobne.
- Namiesto stromov tam bude hešovanie, použijeme staré GUI.
- Treba skrátiť súbor, ak máme na konci prázdny blok. Nesmieme mať prázdny blok na konci.
- Manažment voľných blokov na disku – buď pamätať adresy, alebo zreťazenie.
- Vytvoríme triedu, ktorá obsahuje dva POI, pričom držíme informáciu o tom, či sú informácie platné.
- Pre každú operáciu v dokumentácii napíšeme, koľkokrát pristupujeme do súboru.
- Výpis na tlačidlo, nie automatizovaný.
- Výpis spraviť zvlášť pre POI triedy, aby sa to dalo dobre kontrolovať.

# Prednaska 11
## Indexovy utriedeny subor
index je suvisly utriedeny a drzi kluc, a odkaz na blok
blok je nesuvisli utriedeny podla kluca

## B strom
- podobny ako 2-4 strom, ale na disku a je to m-n strom
- m-n strom sa neoplati robit v pamati :)
- mozme konecne robit intervalove vyhladavanie na subore :)
- 
## B+ strom
- mozme implementovat ako 2 subory (B-strom a neutriedeny subor) alebo 2 typy vrcholov v jednom subore (fyzicky su rovnako velke)
- interne bloky/index nema data, iba kluce. data su na listoch

## Subor s uplnym indexom
- neutriedeny subor a nad nim si vybudujem take indexy, ake chcem

## R strom
- najdolezitejsi strom na skusku
- implementuje sa aj v pamati aj na disku (ako jedina co sme preberali)
- pravouholnik zvacsujeme tak, aby sme zvacsili najmenej ako sa da
- zavisle od poradia vkladania prvkov
- reinsert pri delete na prestava strom na lepsi tvar (ak degeneroval pri insertoch), data su v neutriedenom subore, cize nerobime zbytocne zapisi a citania :)
### Packed R strom
### R*
### R+
### PR (Priority R tree)

Uz aj toto bude na teste 3 a urcite aj na skuske

# Cvicenie 11
- spytaj sa na pridanie update do dynhashfile - mozme
- spotreba ram pri exporte do csv, je potrebne postupne nacitavat zaznamy a zapisovat ich do csv - mozme aj do dynhashfile

- pre oba subory spravi sekvencny vypis v GUI
- bolo by dobre pridat testovanie na string