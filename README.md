Author: Estifanie G. Fernando

Project Title: api-call

Description: This is my project for ELECTIVE 1. In this project I showed how to make API CALLS using the POSTMAN extension. I also have routes and controller.

Setup Instruction:

You need to clone this repository and open the project folder.

Then you need to install the LaravelHerd then use the SQLite Viewer so that you dont need to use the MySQL Apache.

After that you will go to the project folder and run the 'composer install'.

Next is you need to copy the .env.example to .env and you need to set your database details.

Then type in the terminal the php artisan key:generate.

And the php artisan migrate.

After that you need to start the local server in the terminal, you need to type the 'php artisan serve'.

Now open the http://127.0.0.1:8000/api/students in your browser to get the students table data.

After that we will now go to the POSTMAN.

POSTMAN INSTRUCTION:

You need to download the POSTMAN in the extension (note: you will see the logo of postman below the extensionand you need to click that to go to the POSTMAN UI) and sign in your github acc there.

Use the workspace that is connected to your github.

Then make a new collection for this project.

After that you will create a HTTPS REQUEST, i named mine this: GET /api/fetch-student-data GET /api/fetch-student-data-id POST /api/insert-student-data-id PUT /api/modify-all-fields-student-data PATCH /api/patch-fields-student-data-id DELETE /api/delete-student-data-id DELETE /api/delete-all-student-data Also take note: for POST, PUT, and PATCH requests, you need to choose the raw and the JSON body and add the needed fields.

Demo Tutorial: https://drive.google.com/drive/folders/1mUGJ1aKSedSxbv3P4hC4aI2fND9dqJWr?usp=sharing