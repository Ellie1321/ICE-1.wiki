#Coding Exercise
#Page content was pulled from SpaceX.com, it showed the information extracted from the page. The urllib command is used to scan URLs. I later used the Urllib tool to scan the website, SpaceX.com, and subtract information from the site.
#After getting the output with a lot of html tags. The BeautifulSoup command was used to take away all the tags. This made the Url becomes smaller, the url became more clearer to read. 
#The code was then used to create tokens. Tokenization is converting something containing sensitive data into non-sensitive data that can be of equal value.
#At this point I wanted the information turned into numbers by checking the frequency of the tokens. Then words will get assigned a number and that number would show the frequency of the word.
#The following command will create a graph with the information provided by tokenizing and checking frequency.
#Then a command use stop words in the English language then another command will add another graph with only the now new more condensed information. This new graph will only show the top 10 entries in the list, since it was set to only do that.
#Lasty a pie chart was also created as another visual view of the first we referred to numpy as np. Then we gave the pie chart a format of how many top entries it will show on the list with the information taken from the last graph provided. Finally, we told it to show percentages. 

Answer to questions in project:
1.	We use stopwords because it can be useless data. 
2.	Based on the frequency distribution graph the top ten words are the, {, 9Falcon, HeavyDragonStarshipHuman, to, SpaceX@media, (max-width:, 700px), #feature, .background, background-position-x:, night;, }, }spacex, LogoFalcon, SpaceflightRideshareSHOPFalcon, SpaceflightRideshareMissionLaunchesCareersUpdatesShopRecent, LaunchCRS-23, MissionREWATCHRecent, and LaunchTransporter-2. The values are from 1 to 4. “the” being the only one with a value of 4. Six of the 10 are of 1 value. Finally from the 2nd place to the 5th place they are all of value 2.
3.	This will be included in the Jupyter Notebook and I have also explained in the “#Code Exercise” part of this document.
