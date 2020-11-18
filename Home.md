Web-Scraping job listings
James LaRocque
November 14, 2020

Motivation:

My motivation for this project is probably something we are all either looking to do currently, or will be looking to do by the time we graduate. Find a job. It feels extremely tedious to search several job listing sites almost daily hoping there is a new job listing that can be applied to. Having a program that would provide you with updates taken from several sites seems like it would be very beneficial. 

Objectives: 

1. Get job listings based on keyword criteria from several different job hosting sites
2. get links to the job postings
3. get a timestamp of when the job was posted
4. put it all into a format that you can easily read

Approach: 

The first step should be determining which websites to scrape for information and then determining what format the data is in so that it can be extracted from the chosen sites. Websites use html tags to determine which data goes where, so we need to figure out which tags go with the information we want. For this project we want the listings that correspond to the job title we are interested in. From those listings we want a link to the listing, the date of the listing, and maybe an email address to send a resume to. All of the data should be in plain text format already, so we will be dealing with strings mainly, and likely some lists. They may or may not contain some odd characters. 

Expected Results:

The expected results will be an easily readable list of available jobs with a url pointing to listing, posting dates, and an email address to send a resume to. Haven't decided how I want to format the output yet. Since this will likely be run daily it would be a good idea to archive the listings in a file to compare searches. The new searches could also be compared to previous days so that you don't get duplicates every day.

After the data has formatted and stored in a file you could email the contents to yourself daily, text yourself alerts, stick it in a spreadsheet to keep track of. There are many possible applications of the data depending on personal preference. I believe that I am going to opt for the spreadsheet to keep track of the data. That way I can also add additional columns to keep track of jobs that I have already applied to and when I applied to them.

New Python Packages/Modules:

Beautiful Soup looks like a good html parsing tool that allows you to search for certain tags that are associated with the information you want to extract. You can also just list all of the existing tags on the website and explore their content.

Scrapy seems to be a larger scale toolset for implementing web scraping applications. It has a lot of tools for extracting sets of data and easily formatting it into whatever form you want. It may be a little too involved for the goals of this project, but I'm going to look into it.

Investigate Python packages or modules that will be useful to your project. 
Find and list helpful references with good examples.
Present  realistic plans to make use of useful Python packages/modules. 
