## Writing Parquet file
To generate Parquet file, use the ChoParquetWriter component to generate it. Sample below shows how to create Parquet file (Emp.parquet)

![](https://github.com/Cinchoo/ChoETL/blob/master/ParquetSample1.PNG)

### Write list of objects

``` csharp
List<ExpandoObject> objs = new List<ExpandoObject>();
dynamic rec1 = new ExpandoObject();
rec1.Id = 1;
rec1.Name = "Mark";
objs.Add(rec1);
 
dynamic rec2 = new ExpandoObject();
rec2.Id = 2;
rec2.Name = "Jason";
objs.Add(rec2);
 
using (var parser = new ChoParquetWriter("Emp.parquet"))
{
    parser.Write(objs);
}
```

### Write each object

``` csharp
using (var parser = new ChoParquetWriter("Emp.parquet"))
{
    dynamic rec1 = new ExpandoObject();
    rec1.Id = 1;
    rec1.Name = "Mark";
    parser.Write(item);

    dynamic rec1 = new ExpandoObject();
    rec1.Id = 2;
    rec1.Name = "Jason";
    parser.Write(item);
}
```
### Write using POCO object
``` csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
}
``` 
``` csharp
List<Employee> objs = new List<Employee>();
objs.Add(new Employee() { Id = 1, Name = "Tom" });
objs.Add(new Employee() { Id = 2, Name = "Mark" });

using (var parser = new ChoParquetWriter<Employee>("Emp.parquet"))
{
    parser.Write(objs);
}
```


Please visit below article for detailed walk-through of Parquet writer

[Cinchoo ETL - Parquet Writer](https://www.codeproject.com/Articles/5271468/Cinchoo-ETL-Parquet-Writer)