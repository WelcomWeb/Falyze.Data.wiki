## Entities
Falyze.Data need to know your POCOs to be able to handle the mapping from and to the database - and this is done easily via inheritence. Your POCOs should implement `Falyze.Data.Entity`:

    public class Product : Falyze.Data.Entity {}

If your POCO is named differently than the table they reference, we need to explicitly tell Falyze.Data in which table the entity resides:

    [Falyze.Data.Table(TableName = "product_list")]
    public class Product : Falyze.Data.Entity {}

To enable deletion and updates to an entity with automatic referencing, Falyze.Data also needs to know the primary key of the table. This is not always a necessity - but should be viewed as good programming practice:

    [Falyze.Data.Table(TableName = "product_list")]
    [Falyze.Data.Pk(Field = "Id")]
    public class Product : Falyze.Data.Entity {
        public Guid Id { get; set; }
    }

Two full example entities:

    [Falyze.Data.Table(TableName = "product_list")]
    [Falyze.Data.Pk(Field = "Id")]
    public class Product : Falyze.Data.Entity {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public float Price { get; set; }
        public Guid CategoryId { get; set; }
    }

    [Falyze.Data.Table(TableName = "product_categories")]
    [Falyze.Data.Pk(Field = "Id")]
    public class Category : Falyze.Data.Entity {
        public Guid Id { get; set; }
        public string Name { get; set; }
    }

And the SQL to create the mapping tables:

    CREATE TABLE [dbo].[categories] (
        [Id] [uniqueidentifier] NOT NULL,
        [Name] [nvarchar](255) NOT NULL,
        CONSTRAINT [PK_categories] PRIMARY KEY CLUSTERED 
        (
            [Id] ASC
        )
    );

    CREATE TABLE [dbo].[product_list] (
        [Id] [uniqueidentifier] NOT NULL,
        [Name] [nvarchar](255) NOT NULL,
        [Price] [decimal](5, 2) NOT NULL,
        CONSTRAINT [PK_product_list] PRIMARY KEY CLUSTERED 
        (
            [Id] ASC
        )
    );

    CREATE TABLE [dbo].[product_in_categories] (
        [ProductId] [uniqueidentifier] NOT NULL,
        [CategoryId] [uniqueidentifier] NOT NULL,
        CONSTRAINT [PK_product_in_categories] PRIMARY KEY CLUSTERED
        (
            [ProductId] ASC,
            [CategoryId] ASC
        )
    );

## Database connection
Falyze.Data only need a connection string to a SQL Server instance to work;

    var context = new Falyze.Data.FalyzeContext("Server=.\SQLEXPRESS;Database=MyDB;User ID=MyUser;Password=MyPassword;");

## Entity mapping
### Create a product

    var product = new Product {
        Id = Guid.NewGuid(),
        Name = "My First Product",
        Price = 124.50
    };
    context.Create<Product>(product);

### Create a category and add a mapping for the product to it

    var category = new Category {
        Id = Guid.NewGuid(),
        Name = "My Category"
    };
    context.Create<Category>(category);

    context.Execute("insert into product_in_categories (ProductId, CategoryId) values(@ProductId, @CategoryId)", new {
        ProductId = product.Id,
        CategoryId = category.Id
    });

### Retrieve all products

    var products = context.Select<Product>();

### Retrieve all products with attached category ID

    var products = context.Select<Product>(
            "select " +
                "p.Id as Id, " +
                "p.Name as Name, " +
                "p.Price as Price, " +
                "c.Id as CategoryId " +
                "from product_list as p " +
                    "left outer join product_in_categories as pic " +
                        "on pic.ProductId = p.Id " +
                    "left outer join categories as c " +
                        "on c.Id = pic.CategoryId"
    );

## API

##### `FalyzeContext.Select<T>()`
##### `FalyzeContext.SelectAsync<T>()`

Selects all rows in data source for entity `T`, either synchronous or asynchronous.

---

##### `FalyzeContext.Select<T>(dynamic selector)`
##### `FalyzeContext.SelectAsync<T>(dynamic selector)`

Select all rows matching the selector;

    var rows = await context.SelectAsync<Product>(new { CategoryId = "21" });

---

##### `FalyzeContext.Select<T>(string sql[, dynamic selector])`
##### `FalyzeContext.SelectAsync<T>(string sql[, dynamic selector])`

Specify your own SQL query to select rows from the data source, and optionally add parameters;

    var rows = await context.SelectAsync<Product>("select * from my_table where CategoryId = @CategoryId order by CreatedAt desc", new { CategoryId = "21" });

---

##### `FalyzeContext.Single<T>(dynamic selector)`
##### `FalyzeContext.SingleAsync<T>(dynamic selector)`

Select only one row from the datasource;

    var product = await context.SingleAsync<Product>(new { Id = "21" });
---

##### `FalyzeContext.Create<T>(T)`
##### `FalyzeContext.CreateAsync<T>(T)`

Create an entity and store it in the data source.

---

##### `FalyzeContext.Update<T>(T)`
##### `FalyzeContext.UpdateAsync<T>(T)`

Update an entity in the data source. The entity needs to have a primary key specified (via the `Pk` attribute).

---

##### `FalyzeContext.Delete<T>(T)`
##### `FalyzeContext.DeleteAsync<T>(T)`

Delete an entity in the data source. The entity needs to have a primary key specified (via the `Pk` attribute).

---

##### `FalyzeContext.Execute(string sql[, dynamic selector])`
##### `FalyzeContext.ExecuteAsync(string sql[, dynamic selector])`

Execute arbritary SQL, with optional parameters;

    await context.ExecuteAsync("update my_table set Active = @Active", new { Active = false });