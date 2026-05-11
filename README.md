💬 LAN Messager
A lightweight, offline messaging application that allows users to communicate with each other over a Local Area Network (LAN) — no internet required.

🌐 Overview
LAN Messager is a desktop chat application built with Python that enables real-time messaging between devices connected to the same network. It is designed for environments like offices, classrooms, or labs where internet access is unavailable or restricted, but local communication is needed.

✨ Features

📡 Works completely offline over LAN
💬 Real-time messaging between connected users
🖥️ Simple and clean desktop GUI built with Tkinter
🗄️ Message storage and history using MySQL
👥 View and chat with all active users on the network
🔒 No external server or internet connection needed


🛠️ Tech Stack
TechnologyPurposePythonCore application logicTkinterDesktop GUIMySQLMessage storage and user managementSocket (LAN)Network communication between devices

📋 Prerequisites
Make sure you have the following installed before running the app:

Python 3.x
MySQL Server
Required Python packages:

  pip install mysql-connector-python

⚙️ Setup & Installation

Clone the repository

bash   git clone https://github.com/MohmedhKA/LAN-Messager.git
   cd LAN-Messager

Set up the MySQL database

Start your MySQL server
Create the required database and tables (refer to the SQL script if provided)


Configure the connection

Update the database credentials and host IP in the config file or source code


Run the application

bash   python main.py

On other devices

Make sure all devices are connected to the same LAN/WiFi
Run the same application and connect using the host machine's local IP address




🚀 How It Works

One device acts as the host/server on the local network
Other devices connect to the host using its local IP address
Messages are sent and received in real time using Python sockets
All messages are stored in the MySQL database for history and reference
The Tkinter GUI provides a simple interface to send, receive, and view messages


📁 Project Structure
LAN-Messager/
│
├── main.py          # Entry point of the application
├── server.py        # Server-side socket handling
├── client.py        # Client-side socket handling
├── database.py      # MySQL connection and queries
├── gui.py           # Tkinter UI components
└── README.md        # Project documentation

📌 Use Cases

Classroom communication without internet
Office internal messaging on a private network
Lab environments with restricted internet access
Local multiplayer chat for events or LAN parties


🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

