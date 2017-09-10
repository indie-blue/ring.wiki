Sqlite
```sql
CREATE TABLE school
(
    _id INTEGER PRIMARY KEY,
    _name TEXT
);
```


```java
@Table("school")
public class School implements Insertable
{
    @Id(autoGenerate = true)
    @Column(name = "_id")
    Integer id;

    @Column(name = "_name")
    String name;

    public Integer getId()
    {
        return id;
    }

    public void setId(Integer id)
    {
        this.id = id;
    }

    public String getName()
    {
        return name;
    }

    public void setName(String name)
    {
        this.name = name;
    }
}
```

```java 
School school = new School();
school.setName("School #1");
int id = (int) school.insert();   // implements Insertable
```

You can modify the model to implement the interface **Updateable** to get the **update()** method,

implement the interface **Deleteable** to get the **delete()** method,

or you can implement the interface **IEntity**, which provide all three methods **insert()**, **update()**, **delete()**

**Note**
* primary key in database must be an integer number equivalent to Java Integer or Long
* id field in Java class must be of type Integer or Long
