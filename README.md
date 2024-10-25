# Asteriods+ : A Replica of Asteriods
### Jericho Orienza, Prince Nahar, Amy Ollomani, Iris Ye
![image](https://github.com/cis3296s24/prj--asteroid-replica/assets/93217801/ea454382-a95f-4d4f-930e-7448efa29b34)

## Description
​​The goal of this project is to recreate the popular Atari game, Asteroids. This classic arcade game has the user play as a spaceship moving around a 2D top view open space in which the user has to dodge and destroy asteroids hurdling towards them. Destroying an asteroid has the chance to drop a power up for the user such as extra life, deflector shields, and a big bomb. Along with survival mode, Asteroid Plus will include a co-op mode where you can play against a friend to see who can survive the longest! While Survival mode focuses on obtaining a high score through destroying as many ships and asteroids as possible, co-op mode limits player shooting and increases asteroid spawning. In co-op mode, the name of the game is to dodge, whose the better space pilot?! 

## How to Install and Run
### Prerequisites
Before installing Asteroids Plus, ensure you have the following installed on your system:
- Python (Download from [python.org](https://python.org))'=
- refer the rest of the instructions to How to build section at the end of this file
### Installation Instructions
#### Window Users
1. Download the latest binary from the Release section
2. Extract the zip file to your preferred location
3. Open command prompt and navigate to the extraced 'Asteroids+' folder:
   ```sh
   cd path\to\Asteroids+
4. Run the game with Python:
    ```sh
    python menu.py
#### macOS and Linux Users
1. The binary will not work due to security reasons, thereby please navigate to How to Install and Run section to execute the program through terminal or IDE

#### ENJOY PLAYING SPACE RIDER!

## How to contribute
Follow this project board to know the latest status of the project: [[http://...]([http://...])  ](https://github.com/orgs/cis3296s24/projects/62/views/2)

### How to build
- Ensure Python is installed
- Clone the repository in your desired folder
- Ideally create a virtual environment
- From the root directory:
-- Run the command
  ```sh
  pip install -r requirements.txt
  
- To run:
- If you have created a virtual environment, activate it
- Run the menu.py to compile and launch the Asteroids+ program

### Gathering a NewsAPI key to use the News menu
- To use the news menu, gather an API key from https://newsapi.org/register
- From the .env environment file, set the PYTHON_APP_NEWSAPI_KEY to this value