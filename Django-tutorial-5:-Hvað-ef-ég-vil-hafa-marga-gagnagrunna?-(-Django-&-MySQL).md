Hver er lausnin ef þú villt hafa marga gagnagrunna?

Kannski ertu að reyna að tengast við gagnagrunn sem einhver annar gerði?
Eða hugsanlega villtu bara geyma gagnagrunnin þinn á annarri tölvu en vefþjónnin.

Django er hannað utan um það að þú notir admin síðuna sem er í raun alveg bökuð inn í local gagnagrunninn. Svo þú verður þá að hafa tengda fleiri en einn.


## Settings.py

## Að tengja legacy (fortilbúnar) töflur við django

## Að fá allar upplýsingar í admin síðu

## Beinar tengingar við gagnagrunn (Stored Procedures tengingar)

## Django og MySQL vesen sem þú þarft að hafa áhyggjur af

Ef þú ætlar að hafa gagnagrunn fyrir Django síðuna þína mæli ég helst með að nota [Postgress](https://www.postgresql.org/). Django er hannað utan um það. Það er hægt að velja milli þriggja annara tegunda af gagnagrunnnum:
 - Innifalda SQLite gagnagrunninn (ekki mælt með fyrir production, aðeins einkanot)
 - Oracle SQL
 - MySQL 

Ég neyðist til þess að nota MySQL gagnagrunn því GSF2B3U er í MySQL. Það er fullt af hlutum sem Django styður ekki í MySQL. Það er gott að skoða alltaf [documentation-ið](https://docs.djangoproject.com/en/1.8/ref/databases/), en hérna eru nokkur vandamál sem ég lenti í við vinnslu á þessu:
- Composite key not supported
- Django admin bætir 's´fyrir aftan nöfn á öllum töflum, jafnvel þótt þær séu núþegar í fleirtölu
- Það þurfti að gera models.py skrá sem í raun skilgreinir gagnagrunninn alveg upp á nýtt! Síðan þarf að lagfæra þessa skrá í hvert skipti sem gagnagrunnurinn breytist. Ég mæli með að nota [inspectdb](https://docs.djangoproject.com/en/1.8/howto/legacy-databases/) til að aðeins létta lífið. Það er samt alls ekki fullkomið og þú þarft að lagfæra auto-generated skránna í hvert skipti sem eitthvað breytist. En pirrandi!