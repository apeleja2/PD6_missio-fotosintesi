# 🌻 Missió Fotosíntesi: La successió a la natura (PCMAT — PD 6)

> **Recurs educatiu interactiu d'indagació matemàtica** dissenyat per a la **Proposta Didàctica 6: *Fibonacci a la natura* (Tasca 5: *I a la natura?*)** del programa **PCMAT** (Pensament Computacional i Matemàtiques).

---

## 🎯 Finalitat pedagògica

Aquest laboratori virtual acompanya l'alumnat en la descoberta de les regularitats geomètriques i numèriques amagades en el creixement de les plantes. A partir de l'experimentació guiada, l'observació visual i la formulació de conjectures, els infants investiguen **com s'organitza la natura perquè les fulles, les pipes i les escates encaixin de manera perfecta i rebin la màxima llum del sol**.

L'activitat evita donar la resposta d'entrada (*zero spoilers*) i transforma l'aula en un laboratori botànic conduït per la **Dra. Flora**, tot seguint el procés de construcció de l'aprenentatge del PCMAT:

**Intuïció ➔ Evidències ➔ Model matemàtic ➔ Decisió argumentada**

---

## ✨ Característiques principals de l'aplicació

* **Pantalla única sense desplaçament vertical (*no-scroll*):** Dissenyat per projectar-se a la pissarra digital o treballar-hi des d'ordinadors portàtils i tauletes sense perdre de vista mai ni el visor botànic ni els controls.
* **Visor botànic multi-espècie:** Permet observar el mateix patró matemàtic aplicat a tres elements reals de la natura:
  * 🪴 **Planta (fulles)**
  * 🌻 **Gira-sol (pipes)**
  * 🌲 **Pinya (escates)**
* **Control del ritme de creixement:**
  * 🌱 **D'una en una:** Mostra l'aparició pausada i uniforme de cada nou brot perquè l'alumnat pugui comptar quants elements passen abans de repetir posició o formar espirals.
  * ⚡ **De cop:** Genera l'estructura completa instantàniament per comparar patrons de manera ràpida.
  * ↻ **Repetir:** Reinicia l'animació de creixement de l'angle seleccionat.
* **🌈 Pintar espirals (connexió directa amb la Tasca 5):** Acoloreix les famílies d'espirals del gira-sol i de la pinya perquè l'alumnat pugui comptar les espirals dextrògires i levògires i comprovar que sempre corresponen a **nombres de Fibonacci consecutius** (per exemple, **8 i 13** o **13 i 21**).
* **Acompanyament dinàmic de la Dra. Flora:** Ofereix retroacció immediata adaptada a cada repte i incorpora un sistema de **4 pistes progressives** sota demanda perquè cada grup pugui avançar segons les seves necessitats sense rebaixar la demanda cognitiva.

---

## 🧭 Estructura didàctica en 3 reptes

L'aplicació s'organitza en tres reptes independents o seqüencials accessibles tant des de la **pantalla d'inici** com des de la **barra superior**:

### 🔍 Repte 1: Detectius de les Ombres (9 comprovacions)
* **Objectiu:** Posar a prova els tres angles treballats a la fitxa PCMAT (**90°**, **120°** i **144°**) en cadascuna de les tres espècies (**Planta**, **Gira-sol** i **Pinya**), completant una matriu de **9 proves** (3 angles × 3 espècies) amb un indicador visual de progrés per a cada element.
* **Descoberta:** Quan l'angle de gir divideix exactament una o diverses voltes completes de 360°, els brots s'alineen en **braços o fileres rectes** (4 braços a 90°, 3 braços a 120° i 5 braços a 144°), tapant-se els uns als altres i desaprofitant la llum solar.

### ☀️ Repte 2: Caçadors de Llum — Ratlles o Espirals?
* **Objectiu:** Explorar l'interval dels **angles obtusos** (entre **90° i 180°**) amb l'etiqueta de classificació geomètrica en temps real (*agut, recte, obtús, pla, còncau*) i capturar **4 casos diferents** fent servir el botó **📸 Analitzar aquest dibuix**:
  * **2 angles obtusos que dibuixin ratlles rectes** (per exemple, 108°, 120°, 135° o 144°), on l'aplicació explica quantes voltes completes de 360° fan cada cert nombre de brots.
  * **2 angles obtusos que ocupin molt espai** (més del **85%** d'aprofitament de llum) sense deixar grans buits.
* **Descoberta:** El percentatge de llum roman ocult fins que l'alumne observa el patró visual i prem **Analitzar aquest dibuix**, fomentant la formulació d'hipòtesis abans de la verificació numèrica i la comparació entre les 3 espècies.

### 🏆 Repte 3: El Gir Mestre (Ajust de precisió)
* **Objectiu:** En entrar al Repte 3, el marcador s'inicialitza automàticament a **90,0°** i s'amaga el cursor lliscant per promoure el càlcul mental i l'estimació per intervals. L'alumnat utilitza els 8 botons de precisió (**-5°**, **-1°**, **-0,5°**, **-0,1°**, **+0,1°**, **+0,5°**, **+1°**, **+5°**) guiant-se pel **Radar d'aproximació** fins a clavar el **100% de llum solar**.
* **Descoberta:** En assolir exactament **137,5°** (**l'Angle d'Or**), s'obre la finestra de celebració que connecta la troballa amb la **Proporció Àuria** (1,618) i convida a activar **🌈 Pintar espirals** per comptar-les sobre el gira-sol i la pinya.

---

## 🛠️ Ús tècnic i desplegament

* **Tecnologia:** Aplicació web autocontinguda en un únic fitxer HTML5, CSS3 i JavaScript pur (Canvas 2D + Web Audio API), sense dependències externes ni instal·lació.
* **Execució:** Només cal obrir el fitxer `index.html` amb qualsevol navegador web modern (Chrome, Firefox, Edge, Safari) o publicar-lo directament mitjançant **GitHub Pages**. Funciona tant en línia com fora de línia (*offline*).
* **Dinàmica a l'aula:** L'aplicació web (`index.html`) es complementa amb una **fitxa d'activitats annexa** (lliurada en paper o format digital a part) que els infants van completant a mesura que investiguen i resolen els 3 reptes al simulador.
* **Botons de gestió a l'aula:**
  * **🏠 Inici:** Torna a la pantalla de presentació de la Dra. Flora i selecció de reptes.
  * **🔄 Reiniciar:** Esborra tot el progrés registrat per iniciar una nova sessió amb un altre grup.
  * **🏆 Descoberta:** Un cop trobat l'angle de 137,5°, permet reobrir en qualsevol moment l'explicació matemàtica final per fer la posada en comú amb el grup classe.

---

## 👩‍🏫 Autoria

Creat amb IA per **Aurora Pelejà** — *Mentoria PCMAT*.
