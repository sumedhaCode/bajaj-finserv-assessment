Bajaj Finserv - Java Qualifier 1

Overview
This project is a Spring Boot application developed as part of the Bajaj Finserv Health hiring assessment.

The application performs the following tasks automatically on startup:

1. Sends a POST request to generate a webhook
2. Receives a webhook URL and JWT access token
3. Solves a SQL problem based on the given dataset
4. Sends the final SQL query to the webhook endpoint using the JWT token

---

## Tech Stack
- Java 17
- Spring Boot
- Maven
- RestTemplate

---

##  How It Works

### Step 1: Generate Webhook
- API:

- Sends:

{
  "name": "John Doe",
  "regNo": "REG12347",
  "email": "john@example.com"
}

## Step 2: Solve SQL Problem
## Step 3: Submit Result

## Final SQL Query
SELECT e1.EMP_ID, e1.FIRST_NAME, e1.LAST_NAME, d.DEPARTMENT_NAME, 
COUNT(e2.EMP_ID) AS YOUNGER_EMPLOYEES_COUNT 
FROM EMPLOYEE e1 
JOIN DEPARTMENT d ON e1.DEPARTMENT = d.DEPARTMENT_ID 
LEFT JOIN EMPLOYEE e2 
ON e1.DEPARTMENT = e2.DEPARTMENT 
AND e2.DOB > e1.DOB 
GROUP BY e1.EMP_ID, e1.FIRST_NAME, e1.LAST_NAME, d.DEPARTMENT_NAME 
ORDER BY e1.EMP_ID DESC;

## How to Run
Using Maven
mvn spring-boot:run
## Using JAR
java -jar target/demo-0.0.1-SNAPSHOT.jar
