# **Association vs Aggregation vs Composition in Java**

For a Senior Java Developer with 9 years of experience, you should understand these concepts beyond definitions. Interviewers expect you to explain:

1. Object relationships and ownership.
2. Object lifecycle and dependency.
3. UML class diagrams and their symbols.
4. Java implementation with practical examples.
5. How these relationships are used in Spring Boot and microservices.
6. Why composition is often preferred over inheritance.

All three concepts describe relationships between objects. The main difference is **how strongly one object is connected to or owns another object.**

## **1. Understand the difference first**

Consider a real-world example involving a company.

- Association: A Teacher works with a Student.
- Aggregation: A Department has Employees.
- Composition: A House contains Rooms.

## **Three object relationships**

1\. Association

**Teacher ↔ Student**

Both objects exist independently. They interact with each other.

Teacher

Student

2\. Aggregation

**Department ◇ Employee**

Department has employees, but employees can exist without that department.

Department

Employee

3\. Composition

**House ◆ Room**

House owns its rooms in the model. The room lifecycle is dependent on the house.

House

Room

UML convention: ◇ hollow diamond = aggregation; ◆ filled diamond = composition. Diamonds are placed on the owning/whole side.

## **2. Association – Independent object relationship**

**Definition:** Association represents a relationship between two independent objects where one object communicates with or uses another object.

Neither object necessarily owns the lifecycle of the other.

### **Real-world example: Teacher and Student**

- A teacher teaches students.
- A student learns from a teacher.
- A teacher can exist without a student.
- A student can exist without a teacher.

### **UML diagram**

[Association vs Aggregation vs Composition | by Asit Dhal | Medium](https://images.openai.com/static-rsc-4/R6wAdHpm1xa3vyjm_GMJOYgviVkxCMQWCaE_CA741duowFl01i57Bp5necax2binSqqBq5Eq_4DhMvfE80c6NzT9i7hStzWL8zncWo0f-_xKaUuLk3VKDAyaAj_-sjoa6C1QK-A5-y-Uxoh8Bz4jBlu0byNzgArRgMKaAPuMeKw?purpose=inline)

[medium.com](https://medium.com/%40back_to_basics/association-vs-aggregation-vs-composition-b6164208cafd?utm_source=chatgpt.com)

The association is represented by a simple line.

### **Java implementation**

```
class Student {

    private String name;

    public Student(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

class Teacher {

    private String name;

    public Teacher(String name) {
        this.name = name;
    }

    public void teach(Student student) {

        System.out.println(
            name + " teaches " + student.getName()
        );
    }
}

public class AssociationExample {

    public static void main(String[] args) {

        Teacher teacher = new Teacher("John");

        Student student = new Student("David");

        teacher.teach(student);
    }
}
```

Output:

```
John teaches David
```

### **What happens internally?**

1. We create a Teacher object.
2. We create a Student object.
3. We pass the Student object to the Teacher's method.
4. Teacher uses Student but does not control its lifecycle.

**Senior interview point:** Association can be unidirectional or bidirectional. The relationship does not automatically imply ownership.

For example, in a Spring Boot application, a service calling another service through an injected dependency can be considered an association at the object-design level.

## **3. Aggregation – Weak HAS-A relationship**

**Definition:** Aggregation is a specialized form of association where one object contains or references another object, but the contained object can exist independently.

In simple terms:

**A Department HAS Employees, but Employees can exist without the Department.**

### **Real-world example: Department and Employee**

Consider an IT company:

- A company has multiple departments.
- Each department has multiple employees.
- Employees can move from one department to another.
- If a department is closed, employees are not necessarily destroyed.

### **UML diagram**

```

+----------------+       ◇----------------+
|   Department   |       |    Employee    |
+----------------+       +----------------+
| departmentId   |       | employeeId     |
| departmentName |       | employeeName   |
+----------------+       +----------------+
       1                         *
       
◇ = Hollow diamond (Aggregation)

```

The hollow diamond is placed on the Department side because it is the whole containing the employees.

### **Java implementation**

```
import java.util.List;

class Employee {

    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

class Department {

    private String departmentName;
    private List<Employee> employees;

    public Department(
        String departmentName,
        List<Employee> employees
    ) {
        this.departmentName = departmentName;
        this.employees = employees;
    }

    public void displayEmployees() {

        System.out.println(
            "Department: " + departmentName
        );

        for (Employee employee : employees) {
            System.out.println(employee.getName());
        }
    }
}

public class AggregationExample {

    public static void main(String[] args) {

        // Employees created independently
        Employee emp1 = new Employee(101, "John");
        Employee emp2 = new Employee(102, "David");

        // Department receives existing employees
        Department department =
            new Department(
                "IT",
                List.of(emp1, emp2)
            );

        department.displayEmployees();
    }
}
```

Output:

```
Department: IT
John
David
```

### **What happens internally?**

1. Employee objects are created independently.
2. Department receives references to those existing employees.
3. Department maintains a collection of employees.
4. If the Department reference is removed, employees can still be referenced elsewhere.

For example:

```
Employee emp1 = new Employee(101, "John");

Department department =
    new Department("IT", List.of(emp1));

department = null;

System.out.println(emp1.getName());
```

Output:

```
John
```

The employee remains accessible because another reference still exists.

Senior interview point

Aggregation is about independent object lifecycles, not simply using a `List` or an object reference. Passing an existing object to a constructor is one common way to demonstrate aggregation.

## **4. Composition – Strong HAS-A relationship**

**Definition:** Composition is a strong form of association where one object owns another object's lifecycle.

In simple terms:

**A House HAS Rooms, and the Rooms are conceptually owned and managed by the House.**

### **Real-world example: House and Room**

- A house contains rooms.
- Rooms belong to that particular house.
- The House is responsible for creating and managing its rooms.
- In this domain model, rooms do not have an independent lifecycle outside their house.

### **UML diagram**

```

+----------------+       ◆----------------+
|     House      |       |      Room      |
+----------------+       +----------------+
| houseId        |       | roomName       |
| address        |       | roomType       |
+----------------+       +----------------+
       1                         *
       
◆ = Filled diamond (Composition)

```

The filled diamond is placed on the House side.

### **Java implementation**

```
import java.util.ArrayList;
import java.util.List;

class Room {

    private String roomName;

    public Room(String roomName) {
        this.roomName = roomName;
    }

    public String getRoomName() {
        return roomName;
    }
}

class House {

    private List<Room> rooms;

    public House() {

        rooms = new ArrayList<>();

        // House creates and owns its rooms
        rooms.add(new Room("Bedroom"));
        rooms.add(new Room("Kitchen"));
        rooms.add(new Room("Living Room"));
    }

    public void displayRooms() {

        for (Room room : rooms) {
            System.out.println(room.getRoomName());
        }
    }
}

public class CompositionExample {

    public static void main(String[] args) {

        House house = new House();

        house.displayRooms();

    }
}
```

Output:

```
Bedroom
Kitchen
Living Room
```

### **What happens internally?**

1. House object is created.
2. House constructor creates Room objects.
3. House maintains references to its rooms.
4. The House controls their creation and management.
5. When the House is no longer needed, its room references are also no longer retained by the House.

**Important Java technical point:** Java does not automatically destroy Room objects when House becomes unreachable. Garbage Collector reclaims them only when they are themselves unreachable. Composition is a domain-level ownership concept, not an automatic memory-management feature.

Senior interview point

Composition is particularly useful when an object should control the creation, ownership and lifecycle of its internal components.

## **5. Difference between Association, Aggregation and Composition**

This is one of the most important interview comparison questions.

| Feature          | Association                | Aggregation            | Composition          |
| ---------------- | -------------------------- | ---------------------- | -------------------- |
| Relationship     | General                    | Weak HAS-A             | Strong HAS-A         |
| Ownership        | Not implied                | Weak                   | Strong               |
| Object lifecycle | Independent or unspecified | Independent            | Owner-controlled     |
| UML symbol       | Simple line                | Hollow diamond ◇       | Filled diamond ◆     |
| Dependency       | Interaction                | Container relationship | Lifecycle dependency |
| Example          | Teacher–Student            | Department–Employee    | House–Room           |

### **Remember this simple rule**

**Association:** Knows or interacts with.

**Aggregation:** Has, but does not own the lifecycle.

**Composition:** Owns and manages the lifecycle.

## **6. Real-world Spring Boot examples**

For your 9 years of Java experience, interviewers may ask you to relate these concepts to enterprise applications.

Consider an e-commerce order management system.

\#chatgpt-mermaid-\_r_310\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_310\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_310\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_310\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_310\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_310\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_310\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_310\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_310\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_310\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_310\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_310\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_310\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_310\_ p{margin:0;}#chatgpt-mermaid-\_r_310\_ g.classGroup text{fill:rgb(83, 154, 248);stroke:none;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:10px;}#chatgpt-mermaid-\_r_310\_ g.classGroup text .title{font-weight:bolder;}#chatgpt-mermaid-\_r_310\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_310\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_310\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .nodeLabel,#chatgpt-mermaid-\_r_310\_ .edgeLabel{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .noteLabel .nodeLabel,#chatgpt-mermaid-\_r_310\_ .noteLabel .edgeLabel{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .edgeLabel .label rect{fill:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_310\_ .label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .labelBkg{background:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_310\_ .edgeLabel .label span{background:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_310\_ .classTitle{font-weight:bolder;}#chatgpt-mermaid-\_r_310\_ .node rect,#chatgpt-mermaid-\_r_310\_ .node circle,#chatgpt-mermaid-\_r_310\_ .node ellipse,#chatgpt-mermaid-\_r_310\_ .node polygon,#chatgpt-mermaid-\_r_310\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_310\_ .divider{stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_310\_ g.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_310\_ g.classGroup rect{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_310\_ g.classGroup line{stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_310\_ .classLabel .box{stroke:none;stroke-width:0;fill:rgb(222, 234, 251);opacity:0.5;}#chatgpt-mermaid-\_r_310\_ .classLabel .label{fill:rgb(83, 154, 248);font-size:10px;}#chatgpt-mermaid-\_r_310\_ .relation{stroke:rgb(143, 143, 143);stroke-width:1;fill:none;}#chatgpt-mermaid-\_r_310\_ .dashed-line{stroke-dasharray:3;}#chatgpt-mermaid-\_r_310\_ .dotted-line{stroke-dasharray:1 2;}#chatgpt-mermaid-\_r_310\_ [id$="-compositionStart"],#chatgpt-mermaid-\_r_310\_ .composition{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-compositionEnd"],#chatgpt-mermaid-\_r_310\_ .composition{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-dependencyStart"],#chatgpt-mermaid-\_r_310\_ .dependency{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-dependencyEnd"],#chatgpt-mermaid-\_r_310\_ .dependency{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-extensionStart"],#chatgpt-mermaid-\_r_310\_ .extension{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-extensionEnd"],#chatgpt-mermaid-\_r_310\_ .extension{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-aggregationStart"],#chatgpt-mermaid-\_r_310\_ .aggregation{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-aggregationEnd"],#chatgpt-mermaid-\_r_310\_ .aggregation{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-lollipopStart"],#chatgpt-mermaid-\_r_310\_ .lollipop{fill:rgb(222, 234, 251)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ [id$="-lollipopEnd"],#chatgpt-mermaid-\_r_310\_ .lollipop{fill:rgb(222, 234, 251)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_310\_ .edgeTerminals{font-size:11px;line-height:initial;}#chatgpt-mermaid-\_r_310\_ .classTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_310\_ .edgeLabel[data-look="neo"]{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_310\_ .edgeLabel[data-look="neo"] p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_310\_ .edgeLabel[data-look="neo"] rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_310\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_310\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_310\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_310\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_310\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_310\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_310\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_310\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_310\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_310\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_310\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}OrderService+createOrder()+cancelOrder()PaymentService+processPayment()Order-orderId-statusOrderItem-productId-quantityCustomer-customerId-nameAssociationCompositionAggregation11manymany

Let's understand each relationship.

**A. Association – OrderService and PaymentService**

OrderService calls PaymentService to process a payment.

```
@Service
class OrderService {

    private final PaymentService paymentService;

    OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

The services collaborate. OrderService does not own PaymentService's lifecycle; Spring manages the beans.

**B. Aggregation – Customer and Order**

A Customer can be associated with multiple orders. In a typical e-commerce domain, orders have their own identity and historical lifecycle. A customer account being deactivated does not necessarily mean its orders should be deleted.

**C. Composition – Order and OrderItem**

An Order generally owns its OrderItems. An OrderItem is meaningful as a line item within its parent order.

Example:

```
class Order {

    private final List<OrderItem> items =
        new ArrayList<>();

    public void addItem(
        String productId,
        int quantity
    ) {
        items.add(
            new OrderItem(productId, quantity)
        );
    }
}

class OrderItem {

    private String productId;
    private int quantity;

    public OrderItem(
        String productId,
        int quantity
    ) {
        this.productId = productId;
        this.quantity = quantity;
    }
}
```

The Order creates its own OrderItems and controls their collection.

**Important:** In a real application, ORM mappings, database cascade rules and business lifecycle rules must be designed consistently. A Java reference alone does not establish composition.

## **7. Advanced interview questions for 9 years of experience**

These are questions that can distinguish a senior-level understanding from a basic definition.

**Q1. Is every composition an association?**

Yes. Composition is a specialized form of association. It represents a stronger ownership relationship.

**Q2. Is every aggregation an association?**

Yes. Aggregation is a specialized form of association.

**Q3. What happens if the parent object is destroyed in aggregation?**

The child object can continue to exist independently if other references keep it reachable.

**Q4. What happens if the parent object is destroyed in composition?**

The child objects lose the ownership relationship with the parent. They become eligible for garbage collection only if no other references keep them reachable.

**Q5. Can composition be implemented using Java interfaces?**

Yes, but the relationship is not established by an interface itself. It is established through ownership and lifecycle design.

**Q6. Is a List inside a class always composition?**

No. A List only represents a collection. Whether it is aggregation or composition depends on object ownership and lifecycle requirements.

**Q7. Why prefer composition over inheritance?**

Composition provides flexibility because classes can collaborate through object references without creating rigid parent-child inheritance hierarchies.

**Q8. Can aggregation become composition?**

Yes. If business requirements change so that a parent exclusively owns and controls the child's lifecycle, the relationship can be redesigned as composition.

## **8. Test your understanding**

**5 scenario-based questions**

5/5 answered

**1. A university has multiple professors. Professors can work at another university if this university closes. Which relationship?**

Association

Aggregation

Composition

**Aggregation**

professors have independent lifecycles.

**2. A car contains an engine that is created and managed exclusively by the car in the domain model. Which relationship?**

Association

Aggregation

Composition

**Composition**

the car owns and manages the engine's lifecycle.

**3. A doctor treats a patient. Both can exist independently. Which relationship?**

Association

Aggregation

Composition

**Association**

they interact without implied ownership.

**4. An Order creates and manages its OrderItems. Which relationship?**

Association

Aggregation

Composition

**Composition**

Order controls its line items in this domain model.

**5. A Department references existing Employee objects. Employees can move to other departments. Which relationship?**

Association

Aggregation

Composition

**Aggregation**

employees exist independently of the department.

Check my answers

## **Score: 4/5**

## **9. What you should be able to explain in an interview**

At your experience level, prepare a two-minute answer like this:

"Association, aggregation and composition represent relationships between Java objects. Association is a general relationship where objects interact independently. Aggregation is a weak HAS-A relationship where the child can exist independently of the parent. Composition is a strong HAS-A relationship where the parent controls the lifecycle of the child. In UML, association uses a simple line, aggregation uses a hollow diamond and composition uses a filled diamond. In enterprise applications, we use these relationships to model domain entities, design object ownership and maintain proper application architecture."

**My recommendation:** Master these three concepts along with SOLID principles, especially Single Responsibility, Dependency Inversion and composition over inheritance. These are highly relevant when moving from Senior Java Developer to Lead Backend Engineer.
