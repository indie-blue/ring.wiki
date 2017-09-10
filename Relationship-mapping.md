follow the example in [Mapping Java Class to Database Table](https://github.com/indie-blue/ring/wiki/Mapping-Java-Class-to-Database-Table), now we want to add a ManyToOne relationship between Student and School
```sql
CREATE TABLE student
(
    _id INTEGER PRIMARY KEY,
    _name TEXT,
    _school_id INTEGER
);
```

```java
@Table("student")
public class Student implements IEntity
{
    @Id(autoGenerate = true)
    @Column(name = "_id")
    Integer id;

    @Column(name = "_name")
    String name;

    @ManyToOne(entity = School.class, foreignKey = "_school_id")
    School school;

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

    public School getSchool()
    {
        return school;
    }

    public void setSchool(School school)
    {
        this.school = school;
    }
}
```

```java
School school = new School();
school.setName("School #2");
int schoolId = (int) school.insert();

Student student = new Student();
student.setName("Student #1");
student.setSchool(school);
int studentId = (int) student.insert();
```

When insert student ("Student #1"), it will also insert the school object ("School #2") in student