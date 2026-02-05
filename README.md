# 🎨 Poster Marketplace

A sleek, lightweight e-commerce platform for poster enthusiasts. Built with **Python** and **Flask**, this application allows artists to list their work and buyers to browse unique collections.

---

## 📌 Project Overview

Poster Marketplace bridges the gap between digital art and physical decor. By leveraging a local **SQLite** backend and a responsive **Flask** frontend, the app provides a seamless experience for managing user accounts and product inventories.

### ✨ Key Features
* **User Authentication**: Secure sign-up/login flow to protect user data.
* **Artist Portal**: Easily upload, describe, and price your posters.
* **Dynamic Gallery**: Browse a curated list of available artwork.
* **Persistent Storage**: Reliable data management using SQLite (`sellers.db`).
* **Automated Image Handling**: Dedicated `uploads/` directory for high-quality image management.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.x, Flask |
| **Database** | SQLite |
| **Frontend** | HTML5, CSS3, Jinja2 |
| **Storage** | Local Filesystem (for assets) |

---

## 📂 Project Structure

```text
poster_marketplace/
├── app.py           # Flask entry point & routes
├── sellers.db       # Database (generated on first run)
├── requirements.txt # Project dependencies
├── order/           # Order processing modules
├── static/          # CSS, JS, and global assets
├── templates/       # Jinja2 HTML templates
├── uploads/         # User-uploaded poster images
└── seed_images/     # Initial placeholder images
🚀 Getting Started
Follow these steps to deploy a local instance of the Poster Marketplace.

1. Prerequisites
Python 3.8+ installed.

Git installed.

2. Clone the Repository
Open your terminal and run:

Bash
git clone [https://github.com/yashsoloman7/poster_marketplace.git](https://github.com/yashsoloman7/poster_marketplace.git)
cd poster_marketplace
3. Set Up a Virtual Environment (Recommended)
This keeps your global Python installation clean and avoids dependency conflicts.

Bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
4. Install Dependencies
Bash
pip install --upgrade pip
pip install -r requirements.txt
5. Launch the Application
Bash
python app.py
Note: On your first run, the application will automatically initialize sellers.db if it doesn't already exist.

6. Access the Marketplace
Open your web browser and navigate to: http://127.0.0.1:5000

🤝 Contributing
We love collaboration! To contribute:

Fork the project.

Create your Feature Branch (git checkout -b feature/AmazingFeature).

Commit your changes (git commit -m 'Add some AmazingFeature').

Push to the branch (git push origin feature/AmazingFeature).

Open a Pull Request.

📄 License
This project is open-source.
