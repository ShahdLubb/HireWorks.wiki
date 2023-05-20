MySQL was chosen as the database technology due to its widespread usage, strong community support, and compatibility with various programming languages including python. Additionally, MySQL provides features such as data integrity, transactions, and scalability, which are essential for a job board platform that handles large amounts of data and concurrent user interactions. Using XAMPP, which is a popular web development stack, provides a convenient way to set up a local development environment that includes MySQL as the database management system. XAMPP integrates Apache as the web server, PHP as the server-side scripting language, and phpMyAdmin as the database administration tool, allowing for seamless development and testing of the API. By following this approach, you we ensure a reliable and efficient backend for our job board platform, leveraging the capabilities of MySQL and benefiting from the rich ecosystem of tools and resources available for it.


The following are the tables that have been designed for the project along with their respective fields:

1. Table: Employers
> Columns: employer_id (Primary Key), first_name, last_name, email, company_name, phone_number

2. Table: Candidates
> Columns: candidate_id (Primary Key), first_name, last_name, email, phone_number

3. Table: Jobs
> Columns: job_id (Primary Key), employer_id (Foreign Key referencing Employers.employer_id), title, description, salary, requirements, location, deadline

4. Table: Applications
> Columns: application_id (Primary Key), resume, job_id (Foreign Key referencing Jobs.job_id), candidate_id (Foreign Key referencing Candidates.candidate_id)


Relations between the tables in the Job Board Platform API project:
* The Employers table has a one-to-many relationship with the Jobs table. One employer can post multiple jobs.
* The Jobs table has a many-to-one relationship with the Employers table. Many jobs can belong to a single employer.
* The Jobs table has a one-to-many relationship with the Applications table. One job can have multiple applications.
* The Applications table has a many-to-one relationship with the Jobs table. Many applications can be for a single job.
* The Applications table has a many-to-one relationship with the Candidates table. Many applications can be submitted by a single candidate for different jobs.

These tables and their relations represent the basic structure for storing information related to employers, candidates, jobs, and applications in the job board platform. By utilizing these tables and their relationships, the API can perform CRUD operations and maintain the necessary data for job listings, job searches, and application submissions.