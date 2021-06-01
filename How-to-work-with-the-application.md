# Welcome to the Docker-Engine-Api wiki!


I will explain in this wiki how to get the my Docker-Engine-Api running in at least two ways.
I personally like to use Docker + Docker Compose to get the Flask application working, So I'll cover that for sure. Pipenv is also a good option, but is more suitable for Directly running it on your machine. Of course, you can run it whatever way you see fit though :)

I want to make sure running the application goes as smooth as possible so, with the help of [Taichikuji](https://github.com/taichikuji)'s awesome files, making this project work will be a piece of cake 🍰!
<br />

## Docker
In order for this method to work, you need to have a couple of things installed on your system. <br />
This repository requires **git**. You can install git using the instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Next, we'll talk about Docker. If you don't have Docker and [want to install it](https://docs.docker.com/engine/install/), or you just want to know more about it, head over [here](https://docker.com/). <br />
Before we can actually start, we have to make sure to install Docker Compose as well. Read [this](https://docs.docker.com/compose/install/) to install. <br />

Alright, everything is set up! Let's clone the repository and navigate to the folder. Now this is the moment where Taichikuji's magic shines. In order to run the install script, we must first give permissions to *repull-git.sh*. <br />
`chmod +x repull-git.sh` (this is an example)<br /> 

Then, execute the file using bash. This is an important script that allows you to not worry about the commands. You just run it, and it should do it's job, which is: <br />

    1. It removes / stops older versions of the Docker Container for the project if found.
    2. It pulls from the repository the latest version of the project.
    3. It builds the newer version of the project inside of Docker through Docker Compose.
    4. It starts the Docker Container. It should work as intented.

If everything goes right, the Docker container should be up and running! ✨

## Running the project using Pipenv

Pipenv might not be as simple as just "running" the code, but it will make everything much easier to work with. <br />
Here's how you install [Pipenv](https://github.com/pypa/pipenv#installation).

If everthing went according to plan, we can start with the project. <br />
Once you have cloned the project, we'll open up a terminal and do this: `pipenv sync`. <br />
Then we play the waiting game... exciting! It should be done after it finishes the installation. <br />
to run the application through pipenv, use: `pipenv run python app.py`


