# Chapter 1 - Hibernate

Hibernate is the mapping of the data variables in java into the table fields.
<img width="1276" height="678" alt="image" src="https://github.com/user-attachments/assets/19abdc83-da38-478f-a8ca-9963fd83a4f3" />

Hibernate can also query on a database without needing to construct a SAQL query, instead using an HQL query with an almost object oriented querying
<img width="1252" height="222" alt="image" src="https://github.com/user-attachments/assets/1846ca20-efb9-4518-ae0e-a4af24831a7d" />


# Chapter 2 - DTO
DTO is a Data Transferrable Object, its purpose is instead of managing/handling the data on the DB using a query we can use the DTO instead, this will provide an object oriented workflow.

Main Class - EntityName_DTO
Ex.
<img width="918" height="135" alt="image" src="https://github.com/user-attachments/assets/2c11f59e-d71e-4a02-bcb1-690f0b3ba8da" />

Parent Class - AbstractDataTransferObject<E extends BusinessEntity<E>>
As you can see by the Type Generic Casting its an F-Bounded Polymorphism

## Chapter 2.1 - F-Bounded Polymorphism
This is a good blog to understand this F-Bounded Polymorphism [blog-f-bounded-polymorphism](https://www.fbounded.com/blog/f-bounded-polymorphism)

Basically there is a parent class for the DTO, Entity, etc. which are used by the framework to create this different BusinessEntities in the OUAF framework, now this generic class for every entity need to return correct type of object, so using F-bounded polymorphism we are setting a type for the generic type class methods to return.

AbstractDataTransferObject<E extends BusinessEntity<E>> for example for this one this AbstractDataTransferObject is getting Extended by the BatchJobQueue_DTO 

<img width="895" height="83" alt="image" src="https://github.com/user-attachments/assets/97bf53cb-fd1b-41a3-92a3-b68c6236bf8f" />

Which at the very top of the parent list goes into F-bounded polymorphism

<img width="867" height="92" alt="image" src="https://github.com/user-attachments/assets/26cf2863-4618-4b4e-bbb7-9c1d193e37b6" />

So basically, for this BusinessEntity generic class we are passing itself as a type, so that if we inherit this class we are supposed to declare the object type of the child class itself.

## Chapter 2.2 - BatchJobQueue
<img width="1143" height="156" alt="image" src="https://github.com/user-attachments/assets/8ff3bdd1-604e-43c3-8da9-be51ea8483fd" />
  We are creating the DTO for the BatchJobQueue when we are scheduling a job
  
### Chapter 3.3 - New Entity Creation on the AbstractEntityClass
<img width="845" height="248" alt="image" src="https://github.com/user-attachments/assets/a61508a3-a318-4f0c-92d6-4b0750c6e277" />
Something weird is going on here we are creating the entity on a runnable class but then calling this method

<img width="845" height="248" alt="image" src="https://github.com/user-attachments/assets/7dc4eeb5-c8d3-44ed-8deb-07b36cc548a9" />

