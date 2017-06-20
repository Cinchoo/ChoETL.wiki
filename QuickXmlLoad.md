## Loading Xml file

To load Xml file, use ChoXmlReader component to parse it. Sample below shows how to load Xml file (Emp.xml)

``` xml
<Employees>
    <Employee Id='1'>
        <Name>Tom</Name>
    </Employee>
    <Employee Id='2'>
        <Name>Mark</Name>
    </Employee>
</Employees>
```

### Load using iterator

``` csharp
foreach (dynamic e in new ChoXmlReader("Emp.xml"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using loop

``` csharp
var reader = new ChoXmlReader("Emp.xml");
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
foreach (var e in new ChoXmlReader<Employee>("Emp.xml"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```

Please visit below article for detailed walk-through of Xml file reader

[Cinchoo ETL - Xml Reader](https://www.codeproject.com/Articles/1171289/Cinchoo-ETL-XmlReader)