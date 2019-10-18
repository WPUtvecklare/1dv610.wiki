## UC1 Search for jobs

### Main scenario

1. Starts when a user wants to search for jobs
2. System asks for keyword and city
3. User provides keyword and city
4. System presents the jobs found based on the search criteria

### Alternate scenarios

3a. User provides input incorrectly
* System presents an error message
* Step 2 in Main scenario

## UC2 View jobs

### Preconditions

A search has been made (UC1)

### Main scenario

1. Starts when a user wants to see job listings
2. System presents the job results and the number of jobs found

### Alternate scenarios

2a. No jobs could be found
* System presents that no jobs were found
* Step 2 in UC1

## UC3 Apply job

### Preconditions

* A search has been made (UC1)
* Jobs has been presented (UC2)

### Main scenario

1. Starts when a user wants to apply a job
2. System presents a button for each job
3. User presses the button for the targeted job
4. System opens a new browser tab

### Alternate scenarios

4a. No URL were found
* System opens the user's mail client with email and heading provided