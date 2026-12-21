

1. Module roadmap
Here is the roadmap we will follow.

|Lesson	|Topic	|
|-------|-------|
|3.1|[**Spring Boot Project Setup**](./Phase3.1.md)|
|3.2|	[**Backend Package & Folder Structure**](./Phase3.2.md)|
|3.3|	[**Application Configuration & Environment Variables**](./Phase3.3.md)|
|3.4|	[**PostgreSQL Connection**](./Phase3.4.md)|
|3.5|	[**Understanding JPA & Hibernate**](./Phase3.5.md)|	
|3.6|   [**Entity Structure & Mapping**](./Phase3.6.md)|	
|3.7|	[**Repository Layer**](./Phase3.7.md)|	
|3.8|	[**Service Layer**](./Phase3.8.md)|
|3.9|	[**Controller Layer & REST APIs**](./Phase3.9.md)|
|3.10|	[**DTOs (Data Transfer Objects)**](./Phase3.10.md)|
|3.11|	[**Validation**](./Phase3.11.md)|
|3.12|	[**Global Exception Handling**](./Phase3.12.md)|
|3.13|	[**Standard API Response Structure**](./Phase3.13.md)|
|3.14|	[**CORS Configuration**](./Phase3.14.md)|


## 2. Our target backend architecture
By the end of this module, our backend will follow this structure:
```
backend/
│
├── src/main/java/com/aiskillplatform/
│   │
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── entity/
│   ├── dto/
│   ├── exception/
│   ├── config/
│   ├── security/
│   │
│   └── AiSkillPlatformApplication.java
│
├── src/main/resources/
│   └── application.properties
│
├── pom.xml
└── .gitignore
```
