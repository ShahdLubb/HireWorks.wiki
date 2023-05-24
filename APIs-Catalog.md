Job Board Platform APIs
The project consists of several APIs that collectively form the Job Board Platform. These APIs include a Job Listings API, which allows employers to post job listings with details such as title, description, requirements, and salary range. A Job Search API enables job seekers to search for jobs based on filters like job title, location, and salary range, as well as save job searches for future reference. An Application Submission API enables job seekers to apply for jobs by submitting their resumes and cover letters, with employers being able to view and manage job applications through the platform. Additionally, the platform integrates with external APIs to provide additional functionality, enhancing the overall user experience and expanding the capabilities of the Job Board Platform.
  
  
  *Catalog APIs*
  
  | URI  | Method | Description |
| ------------- | ------------- | ------------- |
| (http://127.0.0.1:8000/jobs/)  | GET  | query all the job listings <topic>, returns JSON object representing job listings information.  |
| (http://127.0.0.1:8000/jobs/location/New%20York)  | GET  | query all the job listings where the location is NewYork |
| (http://127.0.0.1:8000/jobs/title/Data Analyst)  | GET  | | query all the job listings where the title is Data Analyst |
| (http://127.0.0.1:8000/jobs/salary/70000)  | GET  | query all the job listings where the salary equals Data 70000$ |
| (http://127.0.0.1:8000/jobs/salary/50000/70000)  | GET  | query all the job listings where the salary is in range of 50000$-70000$ |
| (http://127.0.0.1:8000/jobs/apply/)  | POST |   | apply for the job by submitting the resumes and cover letters |
| /update/<itemNumber>  | PATCH  | change quantity or price or both for the specified book, new quantity or new price or both should be sent through request body in JSON format.  |