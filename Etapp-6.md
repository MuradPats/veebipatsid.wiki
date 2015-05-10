* [Etapp 6 tag](https://github.com/MuradPats/veebipatsid/releases/tag/v6)  
* [Testkeskkond](http://patsid.cs.ut.ee/) 
* [Projektiplaan](https://github.com/MuradPats/veebipatsid/wiki/Projektiplaan)  
Kujundus, sisu ja loogika on eraldatud 09.05 - 1p ?  
HTML ja CSS valiidsus 09.05 - 2p ?  validaator näitab kahtlaseid erroreid(kandidaadid.php ja avaleht.html) kandidaadid.php näitab et doctype deklareerimata, kuigi see on deklareeritud ja avaleht.html näitab et linkil ei ole hrefi kuigi see on järgmisel real olemas  
Automaattestid 09.05 - 1p ?   
Jõudlustestid 09.05 - 1p ?  
Võrguühenduseta kasutatav vähemalt osa funktsionaalsust 0,6? avalehel on 3 linki mis javascriptiga toovad esile erineva teksti  
* [Jõudlustestid](https://github.com/MuradPats/veebipatsid/blob/master/valimised/Untitleddocument.pdf)  
* Automaattestid  
Tegime automaattestid Selenium IDE 2.9.0 Firefox plugin-iga. Pildid testidest ja testi kood 
on [SIIN](https://github.com/MuradPats/veebipatsid/tree/master/valimised/testid). 
Automaattestide juures tuleb silmas pidada, et Autentimise testil tule testis ära muuta kasutajaandmed ning asendada need valiidsete facebook login andmetega. Hääletamise ja kandideerimise puhul on eeldatud et ollakse enne sisse loginud. Kui teste jooksutada kõik korraga, siis tuleks autentimise test panna kandideerimise ja hääletamise omast ette poole, siis on see tingimus täidetud. Hääletamise ning kandideerimise puhul ta kontrollib, kas vastavasse tabelisse tekkis üks rida juurde või mitte. Selle jaoks tuleb muuta, et ta kontrolliks tabelist rida, mille arvuks on juba olemasolevate ridade arv + 1.