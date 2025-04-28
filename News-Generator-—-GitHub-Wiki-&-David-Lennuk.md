Project Description
![pilt](https://github.com/user-attachments/assets/41c189c7-0713-4f95-b91e-7b62b075f654)


News Generator is a web application that allows users to:

    Select a news category

    Generate a random news article

    Create their own custom news manually

    Edit and delete news directly in the browser

The project is intended for learning web development and practicing the Extreme Programming (XP) methodology.
How to Use
1. Running the Project

    Download or clone the repository:

    git clone https://github.com/your-repository/news-generator.git

    Open the index.html file in your browser.

    Note: No server is required — everything works locally through HTML/CSS/JS.

2. Working with the News Generator
Action	Description
Select a category	Choose the desired category from the dropdown list.
Generate a news article	Click the "Generate News" button to add a random news article from the database.
Write your own news	Enter a title and content, then click "Add Your News".
Edit a news article	Click the "Edit" button on the desired news item and update the content.
Delete a news article	Click the "Delete" button to remove a news item from the list.
3. Project Structure

/news-generator
├── index.html     # Main HTML page
├── style.css      # Steam-style CSS styling
└── script.js      # Logic for news generation and management

Extreme Programming (XP) in the Project

The News Generator project was developed following the principles of Extreme Programming (XP):
XP Principle	Implementation
Iterative Development	The project was built step-by-step: starting with a basic generator, then adding custom news creation, editing functionality, and design improvements.
Continuous Integration	Each new feature was immediately tested in the browser to prevent error accumulation.
Simplicity of Code	Code is divided into simple, single-responsibility functions (generateNews, addCustomNews, renderNews).
Manual Testing	After each iteration, buttons, forms, and news display were manually tested.
Refactoring	Code was simplified after adding new features to avoid duplication and improve readability.
Pair Programming (if working in a team)	Possible to work in pairs: one writes the code, the other reviews and suggests improvements.
Emphasis on Communication	Before each new feature, there was a discussion about how it should work and look (e.g., adding animations, applying Steam-style design).