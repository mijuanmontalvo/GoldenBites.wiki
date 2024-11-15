# Personal Learning Objetives

## 1. Research on Data Models

Data models define how data is structured and organized in a database. The main data models are as follows:

- **Relational Model**:  
  This model organizes data into tables (or relations) and uses keys to connect data in different tables. It is the most common and suitable model for structured data.

![image](https://github.com/user-attachments/assets/83ad286c-f638-4d8f-b3e2-07b26bce41ac)

- **Hierarchical Model**:  
  Organizes data in a tree structure, where each element has a unique parent. This model would not be very suitable for less flexible and uncommon booking applications.

![image](https://github.com/user-attachments/assets/c7caef03-823c-4da6-96c8-beb054cbccbc)

- **Network Model**:  
  Similar to the hierarchical model but allows multiple and more complex relationships between nodes. It is uncommon in modern databases and is not ideal for booking applications.

![image](https://github.com/user-attachments/assets/538dd273-1c2c-447a-a994-388efbb3fa96)

- **Documentary Model**:  
  Uses documents (such as JSON or BSON) to store data. It is useful for applications with non-homogeneous and complex data structures, although it lacks the normalization offered by relational databases.


- **Object-Oriented Database Model**

    The object-oriented database model defines the database as a collection of objects used in object-oriented programming (i.e. using languages ​​such as C++ or Java, for example). This database model also uses tables, but is not limited to them and allows very detailed information about each object to be stored.

    Objects are provided with a set of their own characteristics, which in turn differentiate them from similar objects. Similar objects can be grouped into a class and each object of this is an instance. Classes exchange data with each other through methods (messages).

![image](https://github.com/user-attachments/assets/042d4806-19a3-4f13-9c2b-c166c4659b57)

- **Entity-Relationship Model**

    The entity-relationship model is basically the previous step to a relational database model, since it is a diagram created through some basic elements and their relationship between them:

![image](https://github.com/user-attachments/assets/07d01a29-c036-479e-9b87-2cf81cfcc819)

---

## 2. Data Model Analysis

After reviewing the above data models, it is considered that for a web application about reservations, the relational model would be the most suitable model for the following reasons:

- **Normalized Data Structure**:  
  It allows you to store and manage data in a structured way and avoids data duplication, maintaining integrity.

- **Ease of Use with SQL**:  
  SQL allows complex queries, ideal for quickly obtaining data about reservations, users, and specific dishes.

- **Data Integrity**:  
  By using primary and foreign keys, it is easy to ensure that reservation data remains consistent, avoiding the creation of orphaned reservations or reservations without a connection to a user or dish.



---

## 3. Choosing and Implementing the Relational Model

Based on the above analysis, implementing the relational model is probably the best option for my web application about reservations.

### Implementation:

1. **Define Primary Tables**:  
   Create tables for Users, Dishes, and Reservations.

2. **Establish Relationships**:  
   - The Users table can be related to Reservations using a foreign key `user_id`.  
   - The Dishes table can be related to Reservations using `dish_id`.  
   - Each reservation would also have a date and time associated with it, indicating when the extra dish was requested.

# Demonstration of personal learning outcomes

After analyzing some database models, it has been established that the best data model for this project is the relational model. Below are some steps taken to apply the relational model to the website:

- **Creating the database in phpMyAdmin (MySQL):**

![image](https://github.com/user-attachments/assets/ad4d5583-3ec6-42f9-81c2-6d1159bc4944)

- **Database structure:**

![image](https://github.com/user-attachments/assets/e7a6bff0-c7f1-47fd-b658-9364bf3d27d9)

- **Database design::**

![image](https://github.com/user-attachments/assets/108468f3-38df-4c61-a644-24e13ea0a025)

## References

[Ayuda ley proteccion datos](https://ayudaleyprotecciondatos.es/bases-de-datos/modelos/#Modelo_de_base_de_datos_relacional)


