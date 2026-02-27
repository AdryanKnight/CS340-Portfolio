CS 340 Portfolio

Adryan Knight
Southern New Hampshire University
CS 340 – Client/Server Development

Project Two – Grazioso Salvare Dashboard

This repository contains my final dashboard project for CS 340. The project is a MongoDB-driven interactive dashboard created for Grazioso Salvare, a search-and-rescue dog training organization. The dashboard allows users to filter and analyze animal shelter data to identify dogs suitable for different rescue training categories.

The system connects a MongoDB database to a Dash-based web interface using a custom Python CRUD module. The dashboard includes interactive filtering controls, a dynamic data table, a geolocation map, and a data visualization chart.

This project demonstrates full-stack client/server development using MongoDB, Python, and Dash.

Files Included

ProjectTwoDashboard.ipynb
Final dashboard application containing the interactive user interface and database queries.

CS 340 Project Two.docx
Project documentation including screenshots and explanations of the dashboard functionality.

Technologies Used

Python

MongoDB

PyMongo

Dash (Plotly Framework)

dash_leaflet

Jupyter Notebook

Maintainable, Readable, and Adaptable Programs

Writing maintainable and readable programs requires clear structure and modular design. In this project, I developed a CRUD Python module that connected the dashboard widgets to the MongoDB database. Separating database operations into a dedicated module made the program easier to understand and maintain. Instead of embedding database queries directly in the dashboard code, all database interactions were handled in one location.

The advantage of using a CRUD module is that it allows the same database functionality to be reused in multiple programs. This reduced duplication and made debugging easier. The modular structure also made the dashboard easier to update because changes to the database connection only needed to be made in one file.

In the future, this CRUD Python module could be reused for other database-driven applications such as inventory systems, customer management tools, or analytics dashboards.

Problem-Solving Approach as a Computer Scientist

When approaching problems as a computer scientist, I focus on breaking complex problems into smaller parts and testing each step individually. During this project, I first ensured that the MongoDB database connection worked correctly before building the dashboard features. After verifying that the database queries returned the correct data, I connected those queries to the dashboard widgets and visualizations.

This project differed from earlier assignments because it required integrating multiple technologies including MongoDB, Python, and Dash. Instead of writing a single program, I designed a complete system that met the client requirements for Grazioso Salvare.

In future projects, I would follow a similar structured approach by first identifying client requirements, designing the database structure, testing queries, and then building the user interface.

Role of Computer Scientists

Computer scientists design systems that allow organizations to store, manage, and analyze data efficiently. Their work is important because modern organizations depend on reliable software systems to support decision-making and daily operations.

The dashboard developed for Grazioso Salvare demonstrates how computer science can improve efficiency by allowing users to quickly search and analyze animal shelter data. Instead of manually reviewing records, the organization can use the dashboard to identify suitable rescue dogs quickly and accurately.

Projects like this help companies make better decisions by turning large amounts of data into useful information. This demonstrates the importance of computer science in solving real-world problems.

Portfolio Artifact Description

This project was selected as a portfolio artifact because it demonstrates multiple important computer science skills including:

Database integration

Python programming

Data querying

Interactive dashboard design

Client requirement implementation

Modular software design

The project represents a complete client/server system and demonstrates practical software development skills that are applicable in real-world environments.
