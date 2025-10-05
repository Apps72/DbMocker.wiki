## `MockTable.FromType` method

If you have existing data models in your main project, you can use the `MockTable.FromType` method. 
This method transforms your typed data into a `MockTable` object ready to be used with your test methods.

Example

```csharp
var conn = new MockDbConnection();

// Example of typed data
var samples = new[]
    {
        new { ID = 0, Name = "Scott" },
        new { ID = 1, Name = "Denis" },
    };

// Define the mocks
conn.Mocks
    .WhenTag("EMPLOYEES")
    .ReturnsTable(MockTable.FromType(samples));

// Call your factory method
var data = GetEmployees(conn);

// Asserts
Assert.AreEqual("Scott", data[0][1]);
```