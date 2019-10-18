## Test Case 1.1 Navigate to page

Normal navigation to page, page is shown.

### Input
* Navigate to page

### Output
* A form for searching jobs is shown

## Test Case 1.2 Failed search for jobs without any entered fields

Make sure searching for jobs cannot happen without entering any fields

### Input:

* Testcase 1.1
* Make sure both keyword and city is empty
* Press "Search" button

### Output:

* Feedback: “Keyword is missing” is shown
* A form for searching jobs is shown

## Test Case 1.3 Failed search for jobs without keyword

### Input:

* Testcase 1.1
* Enter a city "Kalmar" and let keyword be empty
* Press "Search" button

### Output:

* Feedback: “Keyword is missing” is shown
* A form for searching jobs is shown

## Test Case 1.4 Failed search for jobs with too few characters in keyword

### Input:

* Testcase 1.1
* Enter an invalid keyword with less than 3 characters like "Ut" and leave city empty
* Click "Search" button

### Output:

* Feedback: "Keyword is too short. Minimum 3 characters." is shown
* A form for searching jobs is shown

## Test Case 1.5 Failed search for jobs with too few characters in city

### Input:

* Testcase 1.1
* Enter a valid keyword with at least 3 characters like "Utvecklare" and enter an invalid city like "Ma"
* Click "Search" button

### Output:

* Feedback: "City has too few characters. Minimum 3 characters."
* A form for searching jobs is shown

## Test Case 1.6 Failed search with too short characters in keyword and city

### Input:
* Testcase 1.1
* Enter an invalid keyword for city, like "Ut" and enter an invalid city, like "Ma"
* Click "Search" button

### Output:

* Feedback: "Keyword is too short. Minimum 3 characters. City has too few characters. Minimum 3 characters."
* A form for searching jobs is shown

## Test Case 1.7 Successful search with only keyword

### Input:

* Testcase 1.1
* Enter a valid keyword with at least 3 characters, like "Utvecklare" and leave city empty
* Click "Search" button

### Output:

* The amount of jobs found are shown as "Found X job listings". Job listings are shown below
* A form for searching jobs is shown

## Test case 1.8 Successful search with keyword and city

### Input:

* Testcase 1.1
* Enter a valid keyword and city with at least 3 characters: "Utvecklare" and "Kalmar"
* Click "Search" button

### Output:

* The amount of jobs found are shown as "Found X job listings". Job listings are shown below
* A form for searching jobs is shown
* The first job listed should have the field "City: Kalmar"