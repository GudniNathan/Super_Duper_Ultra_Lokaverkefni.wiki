# Velkominn á wikisíðu Lokaverkefnisins míns, "Önnum Kafa"!

## Sjálfa síðuna er hægt að skoða hér: [gng.is](https://gng.is/)

# Höfundur
Guðni Natan Gunnarsson

# Verkefnalýsing
Þetta er vefur sem heldur utan um námsval hjá nemendum í framhaldsskólum. Hægt er að skoða þær brautir sem þú getur valið, og áfangana sem eru á hverri braut. Þegar þú skráir þig inn getur þú síðan planað hvaða áfánga þú ætlar að taka og á hvaða önnum. Þetta er gert gegnum eina af tvem leiðum.
- Flýtival: Flýtivalið setur fram einungis þá áfanga sem þú getur tekið á næstu önn. Þú velur áfanga, eins marga og þú villt (allt að 35 einingar), og ýtir svo á "Velja" hnappinn. Þá fara þessir áfangar inn í gagnagrunninn og þú getur skoðað hvað þú valdir á hverri önn á forsíðu.
- Áfangakort: Hér getur þú skoðað áfanga í einskonar sandkassa. Hér er hægt að betur sjá tengingarnar á milli áfanga. Þetta er nytsamlegt ef þú hefur spurningar eins og: "Hvaða áfanga þarf ég að taka til þess að geta tekið ROBO2RG05AU?" Þú einfaldlega færir músina yfir áfangann og kortið sýnir þér alla undanfara í rauðu. Það sem þú velur er ekki fært inn í gagnagrunninn.

Á forsíðunni getur þú síðan eytt þeim áföngum sem þú ert búinn að velja, heilli önn í einu, með því að smella á litla X hnappinn á hverri önn.

Verkefnið er byggt [Django](https://www.djangoproject.com/), en fleiri upplýsingar um hvernig ég gerði þetta eru [[hér|Django]]

Vefsíðan keyrir á MySQL gagnagrunni sem er hægt að finna hér: <https://mysql.gng.is/phpmyadmin>

Login kerfið felur lykilorð með [Argon2](https://en.wikipedia.org/wiki/Argon2) gegnum [porridge](https://github.com/thusoy/porridge) til að hafa sem minnsta hættu á því að lykilorð séu hökkuð.

Áfangakort er byggt með [D3](https://d3js.org/) og [ciena-dagre-d3](https://github.com/firodj/ciena-dagre-d3).

# Næstu skref
Það sem ég mundi örugglega gera næst væri að búa til síðu þar sem þú getur skoðað alla áfanga, skipt niður eftir skólum/brautum og fengið upplýsingar um þá í smáatriðum. Til dæmis:
- Nafn
- Einingarfjöldi
- Einhver lýsing á áfanganum
- Ef þú ert búinn að taka hann: Einkunn

Annað sem mér fannst vanta upp á skrifaði ég um á [issues síðunni](https://github.com/GudniNatan/Super_Duper_Ultra_Lokaverkefni/issues).

# Myndband
Hérna er hægt að sjá myndbandið fyrir þetta verkefni:  
<https://youtu.be/awLV5_vlI5w>