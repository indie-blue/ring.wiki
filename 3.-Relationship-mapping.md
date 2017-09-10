## ManyToOne relationship
Lets follow the example in [Mapping Java Class to Database Table](https://github.com/indie-blue/ring/wiki/Mapping-Java-Class-to-Database-Table), now we want to add a ManyToOne relationship between Student and School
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
    @Cascade(insert = true)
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

Student student = new Student();
student.setName("Student #1");
student.setSchool(school);   // set reference
int studentId = (int) student.insert();
```

When insert student ("Student #1"), it will also insert the school object ("School #2")



## OneToMany relationship
Lets modify the School class so now it can contain a set of Student
```java
@Table("school")
public class School implements IEntity
{
    @Id(autoGenerate = true)
    @Column(name = "_id")
    Integer id;

    @Column(name = "_name")
    String name;

    @OneToMany(entity = Student.class, referencedColumn = "_school_id")
    @Cascade(insert = true)
    Set<Student> students;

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

    public Set<Student> getStudents()
    {
        return students;
    }

    public void setStudents(Set<Student> students)
    {
        this.students = students;
    }
}
```

```java
Set<Student> students = new HashSet<>();
for (int i = 1; i < 10; i++)
{
    Student student = new Student();
    student.setName("Student #" + i);
    students.add(student);
}

School school = new School();
school.setName("School #3");
school.setStudents(students);

int schoolId = (int) school.insert();    // this will insert all Student objects in Set<Student> students
```


## ManyToMany relationship
Lets create a **subject** table and **enrollment** table (join table) to create a **ManyToMany** relationship between **student** and **subject**.

```sql
CREATE TABLE subject
(
  _id INTEGER PRIMARY KEY,
  _name TEXT
);

CREATE TABLE enrollment
(
  _id INTEGER PRIMARY KEY,
  _subject INTEGER,
  _student INTEGER
);
```

```java
@Table("subject")
public class Subject
{
    @Id(autoGenerate = true)
    @Column(name = "_id")
    Integer id;

    @Column(name = "_name")
    String name;

    @ManyToMany(entity = Student.class, joinTable = "enrollment", foreignKey = "_student", referencedColumn = "_subject")
    @Cascade(insert = true)
    Set<Student> students;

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

    public Set<Student> getStudents()
    {
        return students;
    }

    public void setStudents(Set<Student> students)
    {
        this.students = students;
    }
}
```
Then modify the Student class so it can contain a set of Subject
```java
@ManyToMany(entity = Subject.class, joinTable = "enrollment", foreignKey = "_subject", referencedColumn = "_student")
@Cascade(insert = true)
Set<Subject> subjects;

public Set<Subject> getSubjects()
{
    return subjects;
}

public void setSubjects(Set<Subject> subjects)
{
    this.subjects = subjects;
}
```

Ring ORM can cascade recursively and detect duplicate, so lets run this code to see the magic
```java
Subject subject1 = new Subject();
Subject subject2 = new Subject();
Subject subject3 = new Subject();
subject1.setName("Subject #1");
subject2.setName("Subject #2");
subject3.setName("Subject #3");

Set<Subject> subjectsForStudent1 = new HashSet<>();
subjectsForStudent1.add(subject1);
subjectsForStudent1.add(subject2);
subjectsForStudent1.add(subject3);

Set<Subject> subjectsForStudent2 = new HashSet<>();
subjectsForStudent2.add(subject1);
subjectsForStudent2.add(subject2);

Set<Subject> subjectsForStudent3 = new HashSet<>();
subjectsForStudent3.add(subject2);
subjectsForStudent3.add(subject3);

Student student1 = new Student();
Student student2 = new Student();
Student student3 = new Student();
student1.setName("Student #1");
student2.setName("Student #2");
student3.setName("Student #3");
student1.setSubjects(subjectsForStudent1);
student2.setSubjects(subjectsForStudent2);
student3.setSubjects(subjectsForStudent3);

Set<Student> students = new HashSet<>();
students.add(student1);
students.add(student2);
students.add(student3);

School school = new School();
school.setName("School #4");
school.setStudents(students);

int schoolId = (int) school.insert();
```

After running **school.insert();**
* in **school** table, there will 1 new record which equivalent to **school**
* in **student** table, there will be 3 new records which equivalent to **student1**, **student2**, **student3**
* in **subject** table, there will be 3 new records which equivalent to **subject1**, **subject2**, **subject3**
* in **enrollment** table, there will be 7 new record which equivalent to
student1_subject1, student1_subject2, student1_subject3, student2_subject1, student2_subject2, student3_subject2, student3_subject3