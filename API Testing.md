
# Test Environment
The test environment for this project was meticulously set up to ensure the most accurate and reliable results. The backend of the web server was developed using Java version 19, with Spring Boot version 3.1.0 as the primary framework. This combination provided a robust and efficient platform for building and testing the application. The detail info is displayed below:

<div align="center">

| Technology | Version |
| --- | --- |
| Java | 19.0 |
| Spring Boot | 3.1.0 |
| MongoDB | 6.0.8 |
| Flask | 2.2.3 |

</div>

# Test Summary
The testing process encompassed both integration testing to validate code logic and performance testing to assess the system's responsiveness under load.
## User Stress Testing
Stress testing was performed to evaluate the backend's ability to handle a high volume of concurrent requests. The test scenario simulated 100 users hitting the server within a 2-minute window, with the request rate ramping up at the 1-minute mark.

- **Total Requests Sent:**  1400
- **Requests Per Second:**  11.09
- **Average Response Time:**  1203 ms
- **Error Rate:**  0.14%
<p align="center">
    <img src="Assets/Stress_Testing.png" alt="Project Structure" width=85% height=85%/>
</p>

## Code Logic Validation Testing

Integration tests were conducted to ensure the correctness and reliability of the APIs. Specific validations included:

- **Response Status Code:** Ensuring a 200 OK status code for successful requests.
- **Response Structure:** Verifying that the response contains the required fields:
    - `Msg`: A non-empty string indicating the status message.
    - `Code`: A non-negative integer representing the response code.
    - `Data`: Either null or an object containing relevant data.
- **Field Validations:** Additional checks were performed on specific fields such as:
    - `attraction_name`: A non-empty string.
    - `predictionDays`: Validating the value.
    - `attraction_id`: A non-empty string.
    - `businessRate`: A number between 0-100.
    - ... (additional validations as required)

<p align="center">
    <img src="Assets/testing-logic.png" alt="testing image" width=60% height=60%/>
</p>


