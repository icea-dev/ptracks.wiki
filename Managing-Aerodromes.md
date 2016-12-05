The _aerodoromes_ table is located on `data/tabs/tabAer.xml`, which is organized as follows:

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE aerodromos>
<aerodromos VERSION="0001" CODE="1961" FORMAT="NEWTON">

    <aerodromo nAer="SBRJ">
    ...
    </aerodromo>

</aerodromos>
```

Each _aerodrome_ is an entry `<aerodromo nAer="NAME">...</aerodromo>` on this XML file. In order to add new aerodromes, just add more entries to this file. It is required to add at least one runway to the aerodrome.

As an example, below it is shown how to add a real aerodrome to the database.

![SBBR](https://github.com/contemmcm/ptracks/wiki/figs/sbbr.png)

```
<aerodromo nAer="SBBR">
    <nome>BRASÍLIA</nome>
    <elevacao>3479</elevacao>
    <coord>
        <tipo>L</tipo>
        <cpoA>-15.88066</cpoA>
        <cpoB>-47.94051</cpoB>
    </coord>

    <pista nPst="29L">
        <rumo>86</rumo>
        <coord>
            <tipo>L</tipo>
            <cpoA>-15.88066</cpoA>
            <cpoB>-47.94051</cpoB>
        </coord>
    </pista>

    <pista nPst="11L">
        <rumo>266</rumo>
        <coord>
            <tipo>L</tipo>
            <cpoA>-15.861615</cpoA>
            <cpoB>-47.897473</cpoB>
        </coord>
    </pista>

    <pista nPst="29R">
        <rumo>86</rumo>
        <coord>
            <tipo>L</tipo>
            <cpoA>-15.86351</cpoA>
            <cpoB>-47.92738</cpoB>
        </coord>
    </pista>

    <pista nPst="11R">
        <rumo>266</rumo>
        <coord>
            <tipo>L</tipo>
            <cpoA>-15.87864</cpoA>
            <cpoB>-47.90880</cpoB>
        </coord>
    </pista>

</aerodromo>
```