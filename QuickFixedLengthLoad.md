## Loading FixedLength file

To load FixedLength file, use ChoFixedLengthReader component to parse it. Sample below shows how to load FixedLength file (Emp.txt)

``` txt
Id      Name      
1       Carl      
2       Mark      
```

### Load using iterator

``` csharp
foreach (dynamic e in new ChoFixedLengthReader("Emp.txt").WithFirstLineHeader())
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using loop

``` csharp
var reader = new ChoFixedLengthReader("Emp.txt").WithFirstLineHeader();
object rec = null;
 
while ((rec = reader.Read()) != null)
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load with field specs

``` csharp
foreach (var e in new ChoFixedLengthReader("Emp.txt").WithFirstLineHeader().WithField("Id", 0, 8).WithField(8, 10))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using POCO object
``` csharp
public partial class Employee
{
	[ChoFixedLengthRecordField(0, 8)]
	public int Id { get; set; }
	[ChoFixedLengthRecordField(8, 10)]
	public string Name { get; set; }
}
``` 
``` csharp
foreach (var e in new FixedLengthReader<Employee>("Emp.txt"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```

Please visit below article for detailed walk-through of Flat (FixedLength) file reader

[Cinchoo ETL - FixedLength Reader](https://www.codeproject.com/Articles/1166802/Cinchoo-ETL-FixedLengthReader)