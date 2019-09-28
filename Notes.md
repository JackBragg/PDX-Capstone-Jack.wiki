Welcome to the PDX-Capstone-Jack wiki!

This is where I keep a log of my musings, good ideas, bad ideas, and concerns.

***Start***

***fill me in***

9/18/2019: Worked into api section. Moved from recipepuppy to edamam because rp wasn't going to give me a useable json, just a link. Edamam gives me everything I'm looking for as well as already does a search based on the number of calories, nutrients, diet, and so on. So the entire project core has shifted. Now I'm going to build on top of this api to make a user friendly tracker with great selections. This is great because it allows me to bring in all the other 'little' ideas that I've been coming up with.
     Major feature: plugging in time of day and avg eating habits with recipe suggestion. 
          - ex: {normal_eat_time : [730am, 1245pm, 530pm]} time_now = 515pm -> recipe should be dinner, and very quick to   make. follow dietary restrictions, suggest based on total prep/cook time and favorite ingredients because more likely to make an immediate decision if it has a favorite ingredient.


9/27/2019: Been sick, made some progress. My direction was to finish the user model plug in and connect the suggestion api to the user data. I debated between making it a seprate page or a modal. After talking with the team, they made really good arguments for the modal. The "Pride" of my ideas kept me from immediately agreeing. But after building the modal I found that the data should be able to be rapidly changed and a modal on the dashboard is the best method. Taking that to heart I'm thinking of making the suggestion modal also activate from the auto suggestion pic. But, I think this will be too much since there would have to be a tutorial explaining how to access the search param's modal. So I think I'll just keep it connected to the original recipe. Also, a lot of the recipes do not have a cooking time, I could probably use NLP for adding to the type of meal and guessing but that would be a large functionality and require substantial ramp up time.
    - Part II: _search_hits()
I decided to make the FitAFSite.static.FitAFSite.js.index.js -> _search_hits() to take in all 10 hits in the response from the api because having it only take one at a time will create three functions and place the loop in the api call FUNCTION. this way only creates 2 functions. This one, and a separate one for the general meal search.
    - Part III: cooktime
Should I make a default for cooktime for the api results that don't have a cooktime? I decided 'no' because then a lot of the results would be incorrect and the returns from the fastest meals would be wrong more often. I'll have to limit the suggested recipes to those with cooktime included.
    - left off at: index.js line 203
I'll need to do more than find the best recipe that's closest to remaining daily_cals. I'll also need to figure out how many meals the user has eaten compared to their average. I think I should allow them to tell me how many meals they will generally eat, then allow them to add foods to each different meal list. So a user eating 6 meals a day would have a meal list divided into six sections. I need to be careful, this is starting to become a bit more complicated for the user. This functionality will either require an advanced user or a tutorial, probably both. For now, I'll allow a catch-all that wont allow above a certain percentage of their daily-cal goal for the suggestion.

9/28/19: bugs n stuff
A bug exists where the search modal is sending to the api twice. It occurs because the api is being called when the modal is being opened. it is also called when it is closed, so i think i will make the search button close that modal and open a new one with the result. this will keep my api calls down while keeping functionality that same. however, the suggestion will need to be updated, so I think I will place it on a timer or on specific calorie limits. eg: the user just entered a significant meal, the api will not be auto-called for the next hour. the user can still manually search, and there is still a suggestion on hold. actually, now that i wrote that, I think that one last call will be made after sig meal entry so as to update the suggestion, THEN it wont be called for the next hour. That way the user has an idea of what to make next!