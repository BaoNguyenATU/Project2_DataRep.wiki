#Welcome to the Project2_DataRep wiki!

This is an application that shares recipes from people around the world. It takes inspiration from the fictional restaurant from a popular game, Final Fantasy VII, named Seventh Heaven. 

It enables users to input the recipes of their favorite meals. It can even take in and display the recipes, pictures, and video tutorials of how the meals are made.  

It gathers data from an API from MealDB.com and displays it for other users to view and maybe even try out the recipe.

In depth details of the meals such as ingredients, instructions, video instructions are available to help users make their meals. Information regarding what category the meal is and what area it's from is displayed to users.


This application is ideal for anyone who wants to explore meal data, whether you're a developer looking for a sample project, a foodie exploring recipes, or a student learning about React, APIs, and Express.


##FEATURES
1. Use the MealDB API to retrieve meal data.
2. View detailed information about meals (ingredients, instructions, classifications, etc.).
3. Put pictures of meals and links to related videos on display.
4. Remove meals from the backend as a way to deal with meal deletion.
5. Responsive design that works on both mobile and desktop computers.
6. Show error warnings and loading spinners to let users know how the app is doing.

##Technologies Used
React.js: A JavaScript library for building user interfaces.
Axios: A promise-based HTTP client for making API requests.
React Bootstrap: A library for Bootstrap components in React.
Express.js: A Node.js framework for building backend services (optional, used for custom API requests).
MongoDB: A NoSQL database used for storing meal data (optional, if you're using the backend).
MealDB API: An external API used to fetch meal data.

##How to Use
When the app is running, you will be greeted with a list of meals fetched from the MealDB API. You can:

1. View meal details: Click on a meal to see more information, including ingredients and instructions.
2. Delete a meal: If you have a backend API configured, you can delete a meal, which will remove it from your database.
3. Loading Animation: While the data is being fetched, a loading spinner will be displayed. If an error occurs during fetching, an error message will be shown.