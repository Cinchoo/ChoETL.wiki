## Loading CSV file

To load CSV file, use ChoCSVReader component to parse it. Sample below shows how to load CSV file (Emp.csv)

``` txt
Id,Name
1,Tom
2,Carl
3,Mark
```

### Load using iterator

``` csharp
foreach (dynamic e in new ChoCSVReader("Emp.csv").WithFirstLineHeader())
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using loop

``` csharp
var reader = new ChoCSVReader("Emp.csv").WithFirstLineHeader();
object rec = null;
 
while ((rec = reader.Read()) != null)
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using POCO object
``` csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
}
``` 
``` csharp
foreach (var e in new ChoCSVReader<Employee>("Emp.csv").WithFirstLineHeader())
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```

Please visit below article for detailed walk-through of CSV reader

[Cinchoo ETL - CSV Reader](http://www.codeproject.com/Articles/1145337/ChoETL-CSVReader)