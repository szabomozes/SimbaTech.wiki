<details><summary><h2>1. Kilépés a játékból</h2></summary> 
<p><strong>As a:</strong> Játékos</p> 
<p><strong>I want to:</strong> Kilépni a játékból</p> 
<table border="1"> 
<tr> <th>GIVEN</th> 
<th>WHEN</th> 
<th>THEN</th> </tr> 
<tr> <td>A játék fut, megjelenik</td> 
<td>A "Kilépés" gombra kattintok (default X gomb)</td> 
<td>Az alkalmazás bezáródik</td> </tr> 
</table>
</details>

<details><summary><h2>2. Nehézség választása</h2> </summary>
<p><strong>As a:</strong> Játékos</p> 
<p><strong>I want to:</strong> Beállítani a játék nehézségét</p> 
<table border="1"> 
<tr> <th>GIVEN</th> 
<th>WHEN</th> 
<th>THEN</th> </tr> 
<tr> <td>Az alkalmazás fut és a főmenü látható</td> 
<td>A főmenüben kiválasztok egy nehézségi szintet</td> 
<td>Megjelenik egy új, randomizált pálya alapállása</td> </tr> 
</table>
</details>

<details><summary><h2>3. Növény vásárlás</h2></summary>
<p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Növényt vásárolni</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>A boltban kiválasztok egy növényt és megvásárolom</td> <td>Levonódik az ára az egyenlegemből és elhelyezhetem a növényt</td> </tr> <tr> <td>A játék fut és nincs elérhető pénzem</td> <td>A boltban kiválasztok egy növényt és megvásárolom</td> <td>Nem sikerült megvásárolni</td> </tr> </table>
</details>

<details><summary><h2>4. Állat vásárlás</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Állatot vásárolni</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>A boltban kiválasztok egy állatot és megvásárolom</td> <td>Levonódik az ára az egyenlegemből és elhelyezhetem az állatot</td> </tr> <tr> <td>A játék fut és nincs elérhető pénzem</td> <td>A boltban kiválasztok egy állatot és megvásárolom</td> <td>Nem sikerült megvásárolni</td> </tr> </table>
</details>

<details><summary><h2>5. Dzsip vásárlás</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Egy dzsipet vásárolni</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>A boltban megvásárolok egy dzsipet</td> <td>A dzsip bekerül a járműveim közé és levonódik az ára az egyenlegemből</td> </tr> <tr> <td>A játék fut és nincs elérhető pénzem</td> <td>A boltban megvásárolok egy dzsipet</td> <td>Nem sikerült megvásárolni</td> </tr> </table>
</details>

<details><summary><h2>6. Tó építés</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Egy tavat építeni</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>Kiválasztom a tó építés opciót és elhelyezem a térképen</td> <td>Levonódik az ára az egyenlegemből és elhelyezhetem a tavat</td> </tr> <tr> <td>A játék fut és nincs elérhető pénzem</td> <td>Kiválasztom a tó építés opciót és elhelyezem a térképen</td> <td>Nem sikerült megvásárolni</td> </tr> </table>
</details>

<details><summary><h2>7. Út építés</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Utat építeni a parkban</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>Kiválasztom az út építés opciót és elhelyezem a térképen</td> <td>Az út megjelenik a kijelölt helyen és levonódik az ára az egyenlegemből</td> </tr> <tr> <td>A játék fut és nincs elegendő pénzem</td> <td>Kiválasztom az út építés opciót és elhelyezem a térképen</td> <td>Nem sikerült megvásárolni, az út nem épül meg</td> </tr> </table>
</details>

<details><summary><h2>8. Térkép mozgatása</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Belátni az egész pályát a térkép mozgatásával</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut</td> <td>Az egeret lenyomva tartva húzzuk</td> <td>A játékpálya a húzott irányba mozog</td> </tr> </table>
</details>

<details><summary><h2>9. Vadőr vásárlás</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Vadőrt vásárolni</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut és van elérhető pénzem</td> <td>A boltban kiválasztok egy vadőrt és megvásárolom</td> <td>A vadőr bekerül a személyzetbe és levonódik az ára az egyenlegemből</td> </tr> </table>
</details>

<details><summary><h2>10. Játék sebesség állítás</h2></summary>
 <p><strong>As a:</strong> Játékos</p> <p><strong>I want to:</strong> Módosítani a játék sebességét</p> <table border="1"> <tr> <th>GIVEN</th> <th>WHEN</th> <th>THEN</th> </tr> <tr> <td>A játék fut</td> <td>Rákattintok a sebesség megváltoztató ikonra</td> <td>A játék sebessége óra → nap → hét → óra sorrendben módosul</td> </tr> </table>
</details>

<details><summary><h2>11. Vadőrök irányítása</h2></summary>
<p><strong>As a:</strong> Játékos</p>
<p><strong>I want to:</strong> A vadőrök irányának meghatározása</p>

<table border="1">
  <tr>
    <th>GIVEN</th>
    <th>WHEN</th>
    <th>THEN</th>
  </tr>
  <tr>
    <td>A játék fut és van legalább egy vadőrünk</td>
    <td>Rákattintok egy vadőrre, aztán egy pontra a térképen</td>
    <td>A kiválasztott vadőr a megadott pont felé indul el</td>
  </tr>
</table>
</details>

<details><summary><h2>12. Vendégek elégedettsége</h2></summary>
<p><strong>As a:</strong> Játékos</p>
<p><strong>I want to:</strong> Figyelni a vendégek elégedettségére</p>

<table border="1">
  <tr>
    <th>GIVEN</th>
    <th>WHEN</th>
    <th>THEN</th>
  </tr>
  <tr>
    <td>A játék fut és vannak vendégek a parkban</td>
    <td>Megnézem a vendégek visszajelzéseit nap végén</td>
    <td>A másnapi jegyár ez alapján marad vagy módosul</td>
  </tr>
</table>
</details>

<details><summary><h2>13. Állatok táplálkozása</h2></summary>
<p><strong>As a:</strong> Játékos</p>
<p><strong>I want to:</strong> Megetetni a különböző fajta (növény- és húsevő) állatokat</p>

<table border="1">
  <tr>
    <th>GIVEN</th>
    <th>WHEN</th>
    <th>THEN</th>
  </tr>
  <tr>
    <td>A játék fut és van legalább egy növényevő állat</td>
    <td>Megeszik egy növényt (fa vagy bokor)</td>
    <td>A növény eltűnik, az állat már nem éhes</td>
  </tr>
  <tr>
    <td>A játék fut és van legalább egy húsevő állat</td>
    <td>Megeszik egy másik állatot, ami növényevő</td>
    <td>Az növényevő állat meghal és eltűnik, az húsevő állat már nem éhes</td>
  </tr>
</table>
</details>

<details><summary><h2>14. Állatok szaporodása</h2></summary>
<p><strong>As a:</strong> Játékos</p>
<p><strong>I want to:</strong> Új állat nemzése</p>

<table border="1">
  <tr>
    <th>GIVEN</th>
    <th>WHEN</th>
    <th>THEN</th>
  </tr>
  <tr>
    <td>A játék fut és legalább két azonos fajú állat van</td>
    <td>Találkoznak, utódot nemzenek</td>
    <td>Egy új állat keletkezik</td>
  </tr>
</table>
</details>

<details><summary><h2>15. A játék vége</h2></summary>
<p><strong>As a:</strong> Játékos</p>
<p><strong>I want to:</strong> Befejezni a játékot kilépés nélkül</p>

<table border="1">
  <tr>
    <th>GIVEN</th>
    <th>WHEN</th>
    <th>THEN</th>
  </tr>
  <tr>
    <td>A játék fut</td>
    <td>Túlélünk egy a szinttől függő időintervallumot (3, 6 vagy 12 hónap)</td>
    <td>Felugrik egy ablak, ami értesít a nyereségről, ki tudunk lépni a Menü-be</td>
  </tr>
<tr>
    <td>A játék fut</td>
    <td>Elpusztul az összes állat vagy csődbe megyünk</td>
    <td>Felugrik egy ablak, ami értesít a veszteségről, ki tudunk lépni a Menü-be</td>
  </tr>
</table>
</details>
