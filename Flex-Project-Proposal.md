# NBA Bets

## Background and Overview

(insert short description)

## Functionality and MVP
1. User Authentication / Demo User

2. In-app currency
 * House user to reflect house winnings
 * Ability to add funds

3. User can bet on games
 * Create wager
 * Bets pay out based on real-life game results

4. Filter-able index of future/past games (main splash page)
 * Game (odds, teams, box score, game time, game location)
 * Box scores
 * News stories associated with game

5. Trash talk comment thread
 * users can create a comment
 * users can delete a comment
 * users can view comments for a specific game thread

6. Leaderboard to compete with your friends

## Technologies and Technical Challenges
* One technical challenge we thought of for our project is how we are going to make requests to our backend to get the API data. How often we want to do that because we are dealing with live data. There is going to be challenges when it comes to how often we want to refresh data and what that looks like to update state. Latency we get there is how we decide users from making a bet or taking out a bet.
* Another technical challenge we thought of for our project revolves around our bets currency. We would want it to be in different states, i.e. resolved (bet is complete, meaning game is over), unresolved (bet was made, still need to hold currency because game is not over). Basically, we need to manage state of our currency and bets and that might be a little tricky.

## Group Members and Work Breakdown

Monday (Dec 6)
* User Auth - Wes
* React User Auth Skeleton - Tyler
* Initial API Routes - Owen
* Sketch out Sample State and Schema - Ry

Tuesday (Dec 7)
* Bet's database and controller - Ry & Owen
* Frontend UI (Filterable Game index) - Tyler & Wes

Wednesday (Dec 8)
* Test betting logic - Ry and Owen
* Betting game history - Wes and Tyler

Thursday (Dec 9)
* Comments backend - Wes
* Backend and Fronend - Rest of team

Friday (Dec 10)
* Newsfeed -all

Saturday (Dec 11)
* Finish Production README.md

