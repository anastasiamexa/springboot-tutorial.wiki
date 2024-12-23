Advanced mappings in JPA/Hibernate allow you to define complex relationships between entities in a database.
# 1. @OneToOne Mapping
A `@OneToOne` relationship exists when one entity is associated with exactly one instance of another entity. As an example User and Profile, each User has one Profile.

**Entities:**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "profile_id", referencedColumnName = "id")
    private Profile profile;

    // Getters and Setters
}

@Entity
public class Profile {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String bio;
    private String avatarUrl;

    // Getters and Setters
}
```
`@JoinColumn` specifies the foreign key column (`profile_id`) in the `User` table.
# 2. @OneToOne Bi-Directional Mapping
A bi-directional `@OneToOne` mapping allows navigation from both sides of the relationship. As an example User ↔ Profile, the Profile also references the User.

**Entities:**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToOne(cascade = CascadeType.ALL, mappedBy = "user")
    private Profile profile;

    // Getters and Setters
}

@Entity
public class Profile {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String bio;
    private String avatarUrl;

    @OneToOne
    @JoinColumn(name = "user_id", referencedColumnName = "id")
    private User user;

    // Getters and Setters
}
```
The `mappedBy` attribute indicates that the `Profile` entity owns the relationship.
# 3. @OneToMany Mapping
A `@OneToMany` relationship occurs when one entity is associated with multiple instances of another entity. As an example Department and Employees, Department has many Employees.

**Entities:**
```java
@Entity
public class Department {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Employee> employees;

    // Getters and Setters
}

@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToOne
    @JoinColumn(name = "department_id", referencedColumnName = "id")
    private Department department;

    // Getters and Setters
}
```
**Fetch Types**
* Lazy Fetch (`FetchType.LAZY`):
  * Associated entities are not loaded until explicitly accessed.
  * Example: Employees of a department are loaded only when `getEmployees()` is called.
* Eager Fetch (`FetchType.EAGER`):
  * Associated entities are loaded along with the owning entity.
  * Example: All employees of a department are loaded immediately when a department is fetched.

**Join Fetch Example**
To optimize fetching, use `@Query` with `JOIN FETCH`.
```java
@Repository
public interface DepartmentRepository extends JpaRepository<Department, Long> {
    @Query("SELECT d FROM Department d JOIN FETCH d.employees WHERE d.id = :id")
    Department findByIdWithEmployees(@Param("id") Long id);
}
```
# 4. @OneToMany Uni-Directional
In a uni-directional `@OneToMany`, the relationship is defined in only one entity. As an example Cart and Items, a Cart contains multiple Items.

**Entities:**
```java
@Entity
public class Cart {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(cascade = CascadeType.ALL)
    @JoinColumn(name = "cart_id") // Foreign key in Item table
    private List<Item> items;

    // Getters and Setters
}

@Entity
public class Item {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String productName;
    private Double price;

    // Getters and Setters
}
```
# 5. @ManyToMany Mapping
A `@ManyToMany` relationship is when multiple entities are associated with multiple instances of another entity. As an example Students and Courses, a Student can enroll in multiple Courses, and a Course can have multiple Students.

**Entities:**
```java
@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses;

    // Getters and Setters
}

@Entity
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students;

    // Getters and Setters
}
```
**Join Table**
* `@JoinTable` defines a join table (`student_course`) with foreign keys for both entities.
* `joinColumns`: Foreign key for `Student`.
* `inverseJoinColumns`: Foreign key for `Course`.

# Summary of Relationships
| Mapping Type          | Cardinality  | Navigation   |        Example         |
|:---------------------:|:------------:|:------------:|:----------------------:|
| @OneToOne             |     1:1      |    Uni/Bi    |  User ↔ Profile        |       
| @OneToMany            |     1:N      |    Uni/Bi    |  Department ↔ Employees|
| @ManyToMany           |     N:M      |    Uni/Bi    |  Students ↔ Courses    |

These mappings allow modeling real-world relationships in a database.