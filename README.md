
# Steam Deal Finder

My app helps gamers on a budget decide which Steam games to buy by comparing prices, player ratings, and the amount of gameplay they can get for their money.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026). https://colab.research.google.com/github/krisharma192/Steam_Deal_Finder/blob/main/steam_best_game_picker.ipynb#scrollTo=2Y1Q7uPC9BxX
> 

## Problem
Buying video games can be expensive, especially for gamers on a budget. With thousands of games available on Steam, it can be difficult to find affordable games that are highly rated and provide enough gameplay to be worth the money. My app helps gamers compare their options and find games that offer the best value.

## What it does
My app answers three questions:
1. **Budget:** Which highly rated games fit within the user's budget?
2. **Gameplay Value:** Which games give players the most hours of gameplay for their money?
3. **Positive Reviews:** Which affordable games have the highest number of positive reviews?

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- Outside tool - MatPlotLib
- a Python package used to create graphs and charts. I use it to create a bar chart comparing the top five Steam games based on their average hours of gameplay per dollar. This helps answer Sub-Question 2 by making it easier for users to see which games provide the most gameplay value for their money.

## How to run it
1. Open `steam_best_game_picker.ipynb` from this GitHub repository.
2. Click "Open in Colab" to open the notebook in Google Colab.
3. Make sure `steam_games.csv` is available for the notebook to load.
4. Select Runtime → Run all to execute the entire program.
5. The program will display the top five games for each of the three sub-questions using a $20 budget.
6. A Matplotlib bar chart will show which games provide the most gameplay hours per dollar.
7. The final section will compare player ratings, gameplay value, and positive reviews to recommend the five best overall games.

## Example output

**Sub-question 1 (Budget and Ratings):** The app identifies the highest-rated Steam games within a $20 budget by comparing their percentage of positive reviews. All five games in the final recommendation have at least 97% positive reviews, showing that affordable games can still be highly rated.

**Sub-question 2 (Gameplay Value):** The app calculates average gameplay hours per dollar to determine which games offer the most entertainment for their price. Among the final five recommendations, Slay the Spire provides the most gameplay value at 12.98 hours per dollar, followed by The Binding of Isaac: Rebirth at 11.06 hours per dollar.

**Sub-question 3 (Positive Reviews):** The app compares the total number of positive player reviews. Stardew Valley has the most positive reviews among the final recommendations, with 841,413, followed by The Binding of Isaac: Rebirth with 324,110.

**Final Recommendation (Cell 6):** The app combines player ratings (40%), gameplay value (40%), and positive-review counts (20%) into an overall score. The five highest-scoring games within a $20 budget are Stardew Valley (0.97), Vampire Survivors (0.96), People Playground (0.95), The Binding of Isaac: Rebirth (0.94), and Slay the Spire (0.94).

**For the Gamer:** Based on these results, I recommend **Stardew Valley** as the best overall choice. It costs $14.99, has 98% positive reviews, and provides an average of 5.42 hours of gameplay per dollar. It also has the highest overall score of 0.97, making it the strongest combination of player ratings, gameplay value, and positive feedback according to the app's ranking system.



## AI Use Disclosure
- **I used AI tools:** Yes
- **Tools:** ChatGPT
- **What I asked:** I used AI to help implement Matplotlib for my gameplay value chart, troubleshoot minor coding errors, and improve the wording of my project descriptions.
- **What I added, changed, or fixed in the AI's output:** I reviewed the suggested code, made adjustments to fit my project, and checked that the functions and visualizations worked correctly. Also to make the README look aesthetically pleasing. 
- **What I designed and wrote entirely myself:** I developed the project idea, chose the three sub-questions, and wrote most of the code including determining what information would be useful for recommending games.
- **I understand every line of code I am submitting:** Yes

## Author
Krish Sharma
