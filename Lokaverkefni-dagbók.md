**Dagbók**<br>
Verkefni hófst 09.04.2019<br>
Öll kóðun fór fram í test.py skjalinu (veit ekki alveg af hverju), færðum það síðan yfir í lokaverkefni.py í lokin.<br>

**09.04:** [Kóðinn eftir 9. apríl](https://github.com/KolbeinnIn/Reiknirit/commit/f507ecc916c8ae1d0352515ba55719c2567f5a8e#diff-3765d91b5d4f89e316ba939def7da9b3)<br>
Kolbeinn byrjaði á að breyta heilduninni yfir í diffrun, var í raun mjög einfalt, öll if skilyrði komin og átti bara eftir að breyta því sem bætist í lokaútkomuna, x2 verður þá 2x^1 frekar en (1/3)*x^3. Ágúst gerði lista af öllum þeim reglum og formúlum sem við ætlum að gera.<br>

**26.04 og 30.04:** [Kóðinn eftir 30. apríl](https://github.com/KolbeinnIn/Reiknirit/commit/018809671ba8da22c8ed83588dfabe2541eda0f3#diff-3765d91b5d4f89e316ba939def7da9b3)<br>
Byrjuðum á sin,cos,tan og öllu því. Hófum það með því að finna það sem var inni í sviganum, skella því í diffrun fallið ásamt því sem var fyrir framan diffruðu, sin cos og tan var diffrað með dictionary, {"sin":"cos", "cos", "-sin"...}, þegar það var key, þá breyttist það í value, cos varð -sin.<br>

**03.05:**<br>
Föttuðum að þegar diffrunin þurfti að nota keðjuregluna virkaði bara á einn sviga, dæmi: sin(x) virkaði en sin(sin(x)) virkaði ekki, við löguðum það hér, það virkar með endalaust sin, cos, tan og sitthvað, sin(sin(sin(sin(x2+5x)))) var aðal leiðin sem við testuðum, notuðum endurkvæmni fyrir þetta, þess vegna virkar að gera endalaus sin. Fyrst þegar við löguðum það kom rétt útkoma en svigarnir voru ekki beint réttir, Kolbeinn lagaði það með seinna committi dagsins eftir að hann kom heim (sést [hér](https://github.com/KolbeinnIn/Reiknirit/commit/28fa51c58f90329c0013aeed224f9e8c51252f13#diff-3765d91b5d4f89e316ba939def7da9b3)).<br>

**04-05.05**<br>
Bætt inn rúmmáli snúða og breyttum fundamental leiðinni sem við tökum inn fall fyrir heildunina, aðallega fyrir rúmmál og flatarmál milli tveggja falla.<br>
Gerðum einnig allskonar lítil tweaks við kóðann t.d. í stað þess að sleppa því að taka * fyrir framan - aftast þegar dæmi sem þurfti keðjuregluna settum við bara sviga í staðinn, dæmi: sin(-x2) yrði cos(-x2)-2x en þarna vantar * á milli þannig útkoman væri cos(-x2)(-2x), það reyndist erfitt að taka út "*" bara á ákveðnum stöðum.<br>
Verkefni klárað.

**06.05**<br>
Kóði commentaður aðeins meira og óþarfa print skipanir fyrir debugging teknar út.<br>

**07.05**<br>
Minor bug í rúmmál snúða lagað.

