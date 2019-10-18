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

* Feedback: "City has too few characters. Minimum 3 characters"
* A form for searching jobs is shown