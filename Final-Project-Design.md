Final Project Design
James LaRocque
November 24, 2020

Objectives:
1.	Take in parameters from the user to be used in a search for job listings.
2.	Extract the job title, job link, date, company name, email, and phone number from the web page
3.	Store all of this information into a dictionary.
4.	Output the dictionary into a csv file that can be used in some other format, like a spreadsheet, to keep track of jobs looked at and applied to. 

Implementation Design:
1.	Since the URL format for Indeed.com has a straightforward format I decided to make this a more general scraping tool by allowing the user to input a job title and a location they want to search. This will be done in the method `get_user_input()` which will prompt the user and take in two strings; `position` and `location` and return both.
2.	For this step we will use a method named `get_listings()` in which we will need to build the URL to search based on the user criteria from 1. Then we can use Beautiful Soup to extract the HTML format and parse it into a usable format. From inspecting the HTML on the page it looks like the individual job listings are tagged by id=”resultsCol”, so it looks like that’s where I need to start and find the tags I need for the other parameters so I can extract the data I need. Method will return the parsed HTML data.
3.	This method will be called `extract_data()`, but may have more than one method. I haven’t decided yet. It will break down the large data set from step 2 and get the specific data we need. We will need a list to contain the headers that will eventually be the keys for the dictionary and the columns for the spreadsheet. Then we will need more lists to contain the data for each parameter of interest. The we will create a dictionary with the header words as keys and the individual lists containing the data sets as values. Method will return the dictionary.
4.	Using this dictionary, and the CSV library, we will convert the dictionary into a CSV file which can be opened as a spread sheet. This will likely be done in a separate method named `convert_to_csv()`.

Method Signatures:
def get_user_inputs()
“””
Takes user input of two string variables representing the job title and location parameters to search the website for.
Input: two strings from user
Returns those strings
“””
def get_listings()
“””
Uses the strings from `get_user_inputs()` and uses the given parameters to build a URL. Then uses Beautiful Soup to get the HTML information for the job listings.
	Input: two strings
	Output: list containing all of the info from each job listing
“””
def extract_data()
“””
Extracts all of the data for the individual parameters; job title, URL link, date posted, and company, from the data gathered by Beautiful Soup.
Input: List of data gathered by `get_listings()`
Output: Dictionary with the parameters as keys and the extracted data for those parameters as the values
“””
def convert_to_csv()
“””
	Takes the dictionary from `extract_data()` and converts it to a CSV file
	Input: Dictionary
	Output: CSV file
“””

Libraries:
BeautifulSoup – Helps to parse HTML pages based on tags in the code
urllib – Builds a URL for you if you feed it parameters to use
requests – Used to retrieve the HTML data from the website

Data Sources:
Indeed.com
Proxy test files

Testing Cases:
def test_user_inputs()
“””
	(Not entirely sure this needs to be tested..?)
Call the method, give it two inputs, and test that both values returned are the same as the inputs given.
“””
def test_get_listings()
“””
Unsure of exactly how to test this. The method takes in two parameters, but then it only points directly to Indeed.com, so I can’t really test just a single case from a test file. I don’t see how I can test that this function has the correct data. I can only reliably test that it got data from the website, but not what that data is. I could exhaustively list all of the data it should have gotten from the site by inspecting the site, but the data may have changed by the time I test it. I may have to split the original method into two separate methods. One that generates the website and one that gets the data from the website. Then I can pass the website URL to it and then for testing I can pass the test file or page. The test page would have a single instance of a job listing, instead of a whole list of them, and I could easily test if the method return matches it.
“””
def test_extract_data()
“””
It would be easiest to test this by simple calling the get_listings() method on the test file/page and the running that through the extract_data() method and test if the output dictionary matches the expected dictionary. That’s not really a direct test of just one method and may not isolate problems with just this method. So I probably need to use the expected output of test_get_listings() and use it as the input for this test. Then test if the output of extract_data() matches the expected dictionary output.
“””

