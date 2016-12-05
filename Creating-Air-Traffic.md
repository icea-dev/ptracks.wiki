# Creating Air Traffic

The **air traffic** in _ptracks_ is one of the most fundamental concepts. Each traffic corresponds to a single aircraft and can be related to several pre-defined procedures described on the XML data files.

In this tutorial it shown how to create an exercise called SBBR001 that has an air traffic composed of two aircraft.

## Create the exercise file

Create a file called _SBBR0001.exe.xml_ on `data/exes/` directory as shown below:

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE exercicios>
<exercicios VERSION="0001" CODE="1961" FORMAT="NEWTON">

    <exercicio nExe="SBBR001">
        <descricao>My First Tutorial</descricao>
        <horainicio>06:00</horainicio>
    </exercicio>

</exercicios>
```

## Create the traffic file

Create a file called _SBBR0001.trf.xml_ on `data/traf/` directory as shown below:

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE trafegos>
<trafegos VERSION="0001" CODE="1961" FORMAT="NEWTON">

    <trafego nTrf="1">
        <designador>B737</designador>
        <ssr>0101</ssr>
        <indicativo>TAM9261</indicativo>
        <origem>SBBR</origem>
        <destino>SBGR</destino>
        <temptrafego>0</temptrafego>
        <procedimento>SUB1101</procedimento>
    </trafego>

    <trafego nTrf="2">
        <designador>B737</designador>
        <ssr>0102</ssr>
        <indicativo>GOL1234</indicativo>
        <origem>SBBR</origem>
        <destino>SBGR</destino>
        <temptrafego>1.3</temptrafego>
        <procedimento>SUB1101</procedimento>
    </trafego>

</trafegos>
```
## Create the procedures

On the traffic created above, it is mentioned two procedures, `SUB1101` and `SUB1102`, which represent the first procedures the aircraft will perform.

Below, you will find how to build specific procedures.

### Departures

The pre-defined departure procedures are located on `data/proc/tabSub.xml`.

```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE subidas>
<subidas VERSION="0001" CODE="1961" FORMAT="NEWTON">

  <subida nSub="1101">
    <nome>SBBR</nome>
    <aerodromo>SBBR</aerodromo>
    <pista>11R</pista>

    <breakpoint nBrk="1">
      <coord>
        <tipo>F</tipo>
        <cpoA>COCHO</cpoA>
      </coord>
      <altitude>4000</altitude>
      <razsub>5.2</razsub>
      <velocidade>230</velocidade>
    </breakpoint>

    <breakpoint nBrk="2">
      <coord>
        <tipo>F</tipo>
        <cpoA>LUZIANIA</cpoA>
      </coord>
      <altitude>12000</altitude>
      <velocidade>300</velocidade>
      <procedimento>TRJ1100</procedimento>
    </breakpoint>
  </subida>

</subidas>

```
### Trajectories

The pre-defined en-route trajectories procedures are located on `data/proc/tabTrj.xml`.

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE trajetorias>
<trajetorias VERSION="0001" CODE="1961" FORMAT="NEWTON">
    <trajetoria nTrj="1100">
        <descricao>SBBR-SBGR</descricao>
        <star>N</star>

        <breakpoint nBrk="1">
            <coord>
                <tipo>F</tipo>
                <cpoA>NITBU</cpoA>
            </coord>
            <altitude>39000</altitude>
            <velocidade>430</velocidade>
        </breakpoint>

        <breakpoint nBrk="2">
            <coord>
            <tipo>F</tipo>
                <cpoA>ARAXA</cpoA>
            </coord>
            <altitude>39000</altitude>
            <velocidade>430</velocidade>
        </breakpoint>

        <breakpoint nBrk="3">
            <coord>
                <tipo>F</tipo>
                <cpoA>NIMPU</cpoA>
            </coord>
            <altitude>29000</altitude>
            <velocidade>300</velocidade>
        </breakpoint>

        <breakpoint nBrk="4">
            <coord>
                <tipo>F</tipo>
                <cpoA>PIR</cpoA>
            </coord>
            <altitude>19000</altitude>
            <velocidade>200</velocidade>
            <procedimento>APX005</procedimento>
        </breakpoint>
    </trajetoria>
</trajetorias>
```

### Approaches

The pre-defined approach procedures are located on `data/proc/tabApx.xml`.

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE aproximacoes>
<aproximacoes VERSION="0001" CODE="1961" FORMAT="NEWTON">

    <aproximacao nApx="1">
        <aerodromo>SBSP</aerodromo>
        <nome>FINAL H3</nome>
        <pista>17R</pista>
        <ils>N</ils>
        <aproxperd>N</aproxperd>
        <espera>2</espera>
        
        <breakpoint nBrk="1">
            <coord>
                <tipo>D</tipo>
                <cpoA>IS</cpoA>
                <cpoB>2</cpoB>
                <cpoC>347</cpoC>
            </coord>
            <altitude>5200</altitude>
            <razdes>800</razdes>
        </breakpoint>

        <breakpoint nBrk="2">
            <coord>
                <tipo>F</tipo>
                <cpoA>IS</cpoA>
            </coord>
            <altitude>4300</altitude>
            <razdes>800</razdes>
        </breakpoint>

        <breakpoint nBrk="3">
            <coord>
                <tipo>D</tipo>
                <cpoA>IS</cpoA>
                <cpoB>4</cpoB>
                <cpoC>167</cpoC>
            </coord>
            <altitude>2895</altitude>
            <razdes>800</razdes>
        </breakpoint>

        <breakpoint nBrk="4">
            <coord>
                <tipo>D</tipo>
                <cpoA>IS</cpoA>
                <cpoB>5</cpoB>
                <cpoC>167</cpoC>
            </coord>
            <altitude>2631</altitude>
            <razdes>800</razdes>
        </breakpoint>
    </aproximacao>
</aproximacoes>
```

### Holds

The pre-defined holding procedures are located on `data/proc/tabEsp.xml`.

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE esperas>
<esperas VERSION="0001" CODE="1961" FORMAT="NEWTON">
    
    <espera nEsp="1">
        <fixo>BCO</fixo>
        <sentido>E</sentido>
        <rumo>270</rumo>    
    </espera>

    ...

</esperas>
```