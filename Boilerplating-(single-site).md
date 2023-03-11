# Boilerplate rundown

## Imports and helper functions

![image](https://user-images.githubusercontent.com/32421263/222850034-2974d219-fc82-47ba-93ea-5db38f848edb.png)

* fs: write json data to a file
* puppeteer: puppeteer
* robotsParser: parses the robots.txt file of each site so that if the current site being scraped is not indexed, do not scrape it and leave immediately to avoid being blocked

![image](https://user-images.githubusercontent.com/32421263/222852119-83ccf615-570c-46eb-972c-32bc42abb32b.png)

noIndex: sometimes, the site isn't on the robots.txt but they will have a robots meta tag with a "noIndex" element, which means they don't want you to scrape it

![image](https://user-images.githubusercontent.com/32421263/222852019-ff623963-6333-4827-9812-6e0e5297b547.png)

Writing the json data scraped to a file

## Main function

The setup to scrape robots, noIndex, and to open the page is at the beginning. There's a section to edit in code to scrape each individual component. 

At the end, once the information is collected, it gets written to the json file along with a timestamp of when it was scraped to keep track of how old the data is. 

To run the script, do ```node [filename].js```. Make sure you're cded into the correct folder and also if you changed branches, you might need to reinstall puppeteer and robots-parser.