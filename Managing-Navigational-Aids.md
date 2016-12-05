A **navigational aid** (or navaids) is a type of marker with known coordinates which aids pilots and air traffic controllers during flight travels. In Brazil, the list of all Navaids can be found in http://www.aisweb.aer.mil.br (click [here](http://static.aisweb.decea.gov.br/downloads/fixos.xls) to download it).

```
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE fixos>
<fixos VERSION="0001" CODE="1961" FORMAT="NEWTON">

  <fixo nFix="ABAE">
    <descricao>ABAE</descricao>
    <coord>
      <tipo>K</tipo>
      <cpoA>S:14:15:54.00</cpoA>
      <cpoB>W:039:08:13.80</cpoB>
    </coord>
  </fixo>

  ...

</fixos>
```

For _Degrees Minutes Seconds_ format, use **type K**:

```
<fixo nFix="ABASE">
    <descricao>ABASE</descricao>
    <coord>
        <tipo>K</tipo>
        <cpoA>S:05:43:48.60</cpoA>
        <cpoB>W:037:46:10.20</cpoB>
    </coord>
</fixo>
```
For _Degrees Lat Long_ format, use **type L**:

```
<fixo nFix="ABASE">
    <descricao>ABASE</descricao>
    <coord>
        <tipo>L</tipo>
        <cpoA>-5.7301667</cpoA>
        <cpoB>-37.7695000</cpoB>
    </coord>
</fixo>
```