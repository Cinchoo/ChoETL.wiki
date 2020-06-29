## Loading Yaml file

To load Yaml file, use ChoYamlReader component to parse it. Sample below shows how to load Yaml file (Emp.yaml)
```
emps:
    - id:   1
        name:   Tom

    - id:   2
        name:   Mark
```
### Load using iterator

``` csharp
foreach (dynamic e in new ChoYamlReader("Emp.yaml").WithYamlPath("$.emps[*]"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using loop

``` csharp
var reader = new ChoYamlReader("Emp.yaml").WithYamlPath("$.emps[*]");
dynamic rec;
 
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
foreach (var e in new ChoYamlReader<Employee>("Emp.yaml").WithYamlPath("$.emps[*]"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```

Please visit below article for detailed walk-through of Yaml reader

[Cinchoo ETL - Yaml Reader](https://www.codeproject.com/Articles/5270332/Cinchoo-ETL-Yaml-Reader)