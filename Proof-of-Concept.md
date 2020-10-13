To see if this is a project that is worth pursuing further we are going to create a proof of concept - this will help us to:

1. Estimate time of completing the project
2. Create reliable and informed research questions 
3. Help shape the eventual analysis that we might do to answer 2

Explanation for proof of concept: 

1. There is a small csv with demographic information about candidates [here](https://github.com/BITS-Research/access-2020-localelections/blob/main/localcandidate-sample.csv) - Let's call this Demographic Data CSV. 
2. In the csv you will see there is a `Campaign website` variable -  this contains a url of each candidates homepage. 
3. We want to generate an accessibility report based on this url - this will tell us things about the ability for a site to use screen readers effectively, etc. 
4. One of the best tools for doing this is called AXE - https://github.com/dequelabs/axe-core - Depending on what kind of setup you are most comfortable using (e.g. python + selenium, NPM, etc) there are a number of ways to feed urls to axe and get a table of results back. 
5. Ultimately, what we would want to do is append this table to the existing Demographic Data CSV - so that we have all the information in one comprehensive dataset. 

Tasks: 
- Explore Axe and relevant tools linked off of the repositories page. 
- Create an wiki page in this repository that proposes to use the demographic dataset and a web accessability tool to create reports
- Create reports for at least 10 of the candidates in the Demographic Data CSV, and post that to Github.
- Schedule a meeting with Nic to discuss results and next steps 
