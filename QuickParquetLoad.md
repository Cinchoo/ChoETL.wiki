## Loading Parquet file

To load Parquet file, use ChoParquetReader component to parse it. Sample below shows how to load Parquet file (Emp.parquet)

![](https://github.com/Cinchoo/ChoETL/blob/master/ParquetSample1.PNG)

### Load using iterator

``` csharp
foreach (dynamic e in new ChoParquetReader("Emp.parquet"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```
### Load using loop

``` csharp
var reader = new ChoParquetReader("Emp.parquet");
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
foreach (var e in new ChoParquetReader<Employee>("Emp.parquet"))
    Console.WriteLine("Id: " + e.Id + " Name: " + e.Name);
```

Please visit below article for detailed walk-through of Parquet reader

[Cinchoo ETL - Parquet Reader](https://www.codeproject.com/Articles/5270332/Cinchoo-ETL-Parquet-Reader)