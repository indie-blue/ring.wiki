**student table** and **Student model class**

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
public class Student
{
    @Id(autoGenerate = true)
    @Column(name = "_id")
    Integer id;

    @Column(name = "_name")
    String name;

    @ManyToOne(entity = School.class, foreignKey = "_school_id")
    @Cascade(insert = true, update = true, delete = true)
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

Save **student** object to database

```java
Student student = new Student();
student.setName("Student #1");

IRepository<Student> repository = new Repository<>(Student.class);
int id = (int) repository.save(student);
```

Get **student** by id, update or delete

```java
Student student =  repository.get(id);

student.setName("New student name");
boolean success = repository.update(student);

success = repository.delete(student);
```


Get **student** by id, use lazy-loading to get **school** object, update or delete on **student** will also update or delete **school**

```java
Student student =  repository.get(id);    // after this line, the school object in student is null because of lazy-loading
School school = student.getSchool();    // after this line, the school object in student will be fetched automatically from database

student.setName("New student name");
school.setName("New school name");

repository.update(student);
repository.delete(student);
```