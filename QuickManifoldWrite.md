## Writing Manifold (Multi record) file

To create multi record file, use ChoManifoldWriter component to write it. Sample below shows how to create one.

First define POCO classes with specifications. Customer class is defined to create the records in CSV format, Order class is defined to create the records in fixed length format.

``` cs
    [ChoCSVRecordObject(";")]
    public class Customer
    {
        public string CustomerID { get; set; }
        public string CompanyName { get; set; }
        public string ContactName { get; set; }
        public string ContactTitle { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string Country { get; set; }

        public override string ToString()
        {
            return "Customer: " + CustomerID + " - " + CompanyName + ", " + ContactName;
        }
    }

    [ChoFixedLengthRecordObject]
    public class Order
    {
        [ChoFixedLengthRecordField(0, 8)]
        [ChoDefaultValue("() => DateTime.Now")]
        public string Field1 { get; set; }

        [ChoFixedLengthRecordField(8, 3)]
        public string Field2 { get; set; }

        [ChoFixedLengthRecordField(11, 3)]
        public int Field3 { get; set; }

        public override string ToString()
        {
            return "SampleType: " + Field2 + " - " + Field3;
        }
    }
``` 


### Load using iterator

``` csharp
using (var r = new ChoKVPManifoldReader(@"sample.txt")
                .WithCustomRecordSelector((l) =>
                {
                    if (l.Length == 90)
                        return typeof(FixedLengthEmp);
                    else
                        return typeof(CSVEmp);
                })
)
{
	foreach (var item in r)
	{
		Console.WriteLine(item.ToString());
	}
}
```
### Load using loop

``` csharp
using (var r = new ChoManifoldReader(@"sample.txt")
                .WithCustomRecordSelector((l) =>
                {
                    if (l.Length == 90)
                        return typeof(FixedLengthEmp);
                    else
                        return typeof(CSVEmp);
                })
)
{
	object rec;
	while ((rec = r.Read()) != null)
	{
		Console.WriteLine(rec.ToString());
	}
}
```
