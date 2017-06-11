## Loading CSV file

To load CSV file, use ChoCSVReader component to parse it. Sample below shows how to load CSV file (Emp.csv)

``` txt
1,Tom
2,Carl
3,Mark
```

### Load using iterator

``` csharp
foreach (var e in new ChoCSVReader("Emp.csv"))
    Console.WriteLine(e.ToStringEx());
```
### Load using loop

``` csharp
var reader = new ChoCSVReader("Emp.csv");
object rec = null;
 
while ((rec = reader.Read()) != null)
    Console.WriteLine(rec.ToStringEx());
```
### Load using POCO object
``` csharp
public class Employee
{
    [ChoCSVRecordField(1)]
    [Required]
    public int Id
    {
        get;
        set;
    }
    [ChoCSVRecordField(2)]
    [DefaultValue("XXXX")]
    public string Name
    {
        get;
        set;
    }

    public override string ToString()
    {
        return "{0}. {1}.".FormatString(Id, Name);
    }
}
``` 
``` csharp
foreach (var e in new ChoCSVReader<Employee>("Emp.csv"))
    Console.WriteLine(e.ToStringEx());
```