# 🎴 Pokémon Card Generator  

A **dynamic Pokémon card generator** built using **HTML**, **TailwindCSS**, and **Vanilla JavaScript** that displays random Pokémon data from the [PokéAPI](https://pokeapi.co/). Each card shows detailed Pokémon stats, abilities, type, and description — all styled dynamically based on the Pokémon type.

---

## 🚀 Features

- 🎲 **Random Pokémon Generator** — Fetches and displays a random Pokémon each time you click the “Random Card” button.  
- 🧠 **Live API Integration** — Uses real-time data from the PokéAPI.  
- 🌈 **Dynamic Type Coloring** — Automatically adjusts the background and text colors based on the Pokémon’s type (Fire, Grass, Water, etc.).  
- 🧍 **Detailed Pokémon Info** — Displays name, ID, type, weight, height, abilities, description, and base stats (HP, ATK, DEF, SPD).  
- ⚡ **Responsive Layout** — Built with TailwindCSS for clean, mobile-friendly design.  
- 🔄 **Smooth Dynamic Updates** — Re-renders all stats and visuals seamlessly without refreshing the page.  

---

## 🧩 Tech Stack

- **HTML5** – Structure and layout  
- **TailwindCSS** – Styling and responsive design  
- **JavaScript (ES6)** – Logic, event handling, and API calls  
- **PokéAPI** – Free Pokémon data source  

---

## 📦 Setup & Usage

### 1. Clone the Repository  
bash
git clone https://github.com/your-username/pokemon-card-generator.git
cd pokemon-card-generator

### 2. Run the App

Simply open the index.html file in your browser — no server required!

## ⚙️ How It Works

The app randomly selects a Pokémon ID (1–898).

It fetches Pokémon data and species details using the PokéAPI endpoints:

https://pokeapi.co/api/v2/pokemon/{id}

https://pokeapi.co/api/v2/pokemon-species/{id}

The card updates dynamically with the Pokémon’s name, image, abilities, type color, stats, and flavor text.

## 🧠 Example Output

Each time you click "Random Card", you’ll see a new Pokémon like Bulbasaur, Pikachu, or Charizard, with unique stats and colors.

## 🖼️ Screenshot
 
There are 3 screenshot of how the api works.

1. ![App Screenshot](./IMAGES/1.png)
2. ![App Screenshot](./IMAGES/2.png)
3. ![App Screenshot](./IMAGES/3.png)

### 🌟 Future Improvements

# Add a search bar to find specific Pokémon.

# Show Pokémon evolution chain.

# Include sound or animation effects on load.