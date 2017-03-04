#Loading FixedLength file

To load FixedLength file, use ChoFixedLengthReader component to parse it. Sample below shows how to load FixedLength file (Emp.txt)

``` txt
00001Tom       
00002Carl      
00003Mark      
```

Load using iterator

``` csharp
foreach (var e in new FixedLengthReader("Emp.txt"))
    Console.WriteLine(e.ToStringEx());
```
Load using loop

``` csharp
var reader = new ChoCSVReader("Emp.txt");
object rec = null;
 
while ((rec = reader.Read()) != null)
    Console.WriteLine(rec.ToStringEx());
```
