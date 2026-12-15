

1. Module roadmap
Here is the roadmap we will follow.

|Lesson	|Topic	|
|-------|-------|
|3.1|[**Spring Boot Project Setup**](./Phase3.1.md)|
|3.2|	[**Backend Package & Folder Structure**](./Phase3.2.md)|
|3.3|	[**Application Configuration & Environment Variables**](./Phase3.3.md)|
|3.4|	[**PostgreSQL Connection**](./Phase3.4.md)|
|3.5|	Understanding JPA & Hibernate|	
|3.6|Entity Structure & Mapping|	
|3.7|	Repository Layer|	
|3.8|	Service Layer|
|3.9|	Controller Layer & REST APIs|
|3.10|	DTOs (Data Transfer Objects)|
|3.11|	Validation|
|3.12|	Global Exception Handling|
|3.13|	Standard API Response Structure|
|3.14|	CORS Configuration|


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
