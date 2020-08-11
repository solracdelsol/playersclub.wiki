Welcome to the playersclub wiki!

3 OR 4 FEATURES

Features of a great production readme:
Brief explanation of what the app is and does
Link to live site
Discussion of technologies used
Delve deep into ~2 features that show off your technical abilities. Discuss both the challenges faced and your brilliant solutions.
Code snippets to highlight your best code (markdown code snippets, NOT screenshots)


Pitfalls to avoid:
Do not list out every single feature on your app.
No screenshots; only screen clippings. i.e. Don't show your entire browser window and several other open tabs.
Don't refer to your app as your 'App Academy Full-Stack Project'. Present it as a professional site.
Don't wax on about the features that you didn't have time to implement. Simply list them at the bottom of the readme as future directions for the project.
Markdown rendering errors

-User Authentication on frontend and backend (after signup, redirect to create preferences page)
-Search feature
-API to fetch sports data (score, articles, etc.)
-Statistics available for a number of sports (specify sports)
-FEED CUSTOMIZATION
-Subscription to Sports/Teams



-Discussion of technologies used:
This project is an implementation of a purely Javascript app using the MERN stack for both frontend and backend.
-MongoDB
-Express for routing
-React for frontend
-Node.js for runtime environment

dependencies
-Axios for fetching requests.




Tables

---User---
username
email
password (digested
preferences = {sport, team} (fetch based on preferences, Object.values(preferences).map ???, default sample request of every sport if no preference, or geolocation sport data from the feed)

Sample State (Redux Store)
Reducers{
entities:{
  users
  

session
errors
UI
}

Routes(frontend/backend)
Frontend
signup -> '/signup'
login -> '/login'
home page -> '/home'
sports category page -> '/sports'
sports articles page-> '/sports/articles'




Backend


sports info would be available through consumer API
