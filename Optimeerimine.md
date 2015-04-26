# Optimeerimine  
Pagespeed analüüs:
* algne [Desktop](https://github.com/MuradPats/veebipatsid/blob/master/valimised/Algnedesk.png), [mobile](https://github.com/MuradPats/veebipatsid/blob/master/valimised/Algnemobile.png)  
* pärast optimeerimnst [Desktop](https://github.com/MuradPats/veebipatsid/blob/master/valimised/Desktop%20l%C3%B5pp.png),[Mobile](https://github.com/MuradPats/veebipatsid/blob/master/valimised/mobile%20l%C3%B5pp.png)  

Muuta tuli kuidas leht laadides .css ja javascript faile laeb. Kõige rohkem aitas mahukate piltide vähendamine. Vähendasime võimalikult palju HTML CSS ja javascript faile. htaccess faili sai muudetud, et enableda Leverage cahcing. Enablesime ka compressioni config failis(võib olla ajutiselt väljalülitatud, testimise ajal echome mõningaid asju). Kõige rohkem muutis PageSpeedi näitajat piltide mahu vähendamine. HTML CSS vähendamine(minify) andis juurde kõigest 2 palli. Compressimine andis juurde 1.
## Andmemahud  
* algne  
Object type Size (bytes):Download @ 56K (seconds):Download @ T1 (seconds)
HTML:	    4541	:1.11	:0.22  
HTML Images: 97322	:9.61	:0.53  
CSS:	1248	: 0.45	:0.21  
* pärast optimeerimist  
Object type Size (bytes):Download @ 56K (seconds):Download @ T1 (seconds)  
HTML:	    1837	:0.57	:0.21  
HTML Images: 6322	:1.46	:0.23  
CSS:	1248	:0.45	:0.21  
css faili ei hakanud optimeerima, sest see vahetub hiljem täielikult välja  


PageSpeedi poolt pakutavad lahendused 
Leverage browser caching- Tehtud  
Optimize images - Tehtud  
Enable compression - hetke versioonile ei sobi sest kandidaatide leht echob sõnumi kui kasutaja pole sisse logitud
Minify CSS - Tehtud
Minify HTML - Tehtud  minify - kustutasime tage, whitespace ja kommentaare seal kus neid vaja ei olnud
Minify Javascript - Tehtud  
Optimize CSS Delivery: Ei sobi meile, sest css tuleks eraldi failis hoida et validaatori testid läbida.  
tools.pingdom näitab probleemiks redirectimisi. Siin on tegu facebooki sisselogimisega  