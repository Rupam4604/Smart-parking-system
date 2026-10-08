# 🚗 Smart Parking System

A web-based Smart Parking System developed using Python and Flask to simplify parking management. The application allows users to submit parking requests, view parking station information, and register parking stations with capacity and pricing details.

## 📌 Project Overview

Finding and managing parking spaces can be challenging in busy areas. This project aims to make parking information and station management more convenient through a web application backed by an SQLite database.

## ✨ Features

* **Parking Requests:** Submit vehicle and parking-related information.
* **Parking Station Registration:** Register stations with manager details, address, capacity, and parking rates.
* **Station Information:** Retrieve parking station details through an application endpoint.
* **Database Management:** Store parking requests and station records using SQLite.
* **Station Confirmation:** Generate a downloadable text confirmation file after station registration.
* **Web Interface:** Access different parking-related pages through a Flask application.
* **Input Validation:** Check required station registration fields before saving data.

## 🛠️ Technologies Used

| Technology              | Purpose                             |
| ----------------------- | ----------------------------------- |
| Python                  | Backend programming                 |
| Flask                   | Web application framework           |
| SQLite                  | Database management                 |
| HTML / CSS / JavaScript | Web interface                       |
| Jinja2 Templates        | Dynamic page rendering              |
| Git & GitHub            | Version control and project hosting |

## 📂 Project Structure

```text
Smart-parking-system/
│
├── app.py                  # Main Flask application
├── parking.db              # SQLite database
├── requirements.txt        # Python dependencies
├── Templates/              # HTML templates
├── downloads/              # Generated confirmation files
└── README.md               # Project documentation
```

*Note: The `downloads/` directory is created automatically when the application runs.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Rupam4604/Smart-parking-system.git
```

### 2. Navigate to the project directory

```bash
cd Smart-parking-system
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🔄 Application Workflow

1. Launch the Flask web application.
2. Open the parking interface.
3. Submit parking request information or register a parking station.
4. Store the submitted information in the SQLite database.
5. Retrieve available station information through the application.
6. Generate and download the station registration confirmation when applicable.

## 🎯 Learning Outcomes

This project provides practical experience with:

* Python backend development.
* Flask routes and HTTP requests.
* SQLite database operations.
* HTML template rendering.
* Form handling and input validation.
* File generation and downloads.
* Organizing and documenting a software project.

## 🚀 Future Improvements

* Integrate real-time parking slot detection using IR or ultrasonic sensors.
* Add an ESP32 or Arduino-based hardware monitoring system.
* Implement secure user authentication and administrator access.
* Display live parking availability on a dashboard.
* Add QR-code-based vehicle entry and exit.
* Implement automated parking fee calculation.
* Deploy the application to a cloud hosting platform.

## 👨‍💻 Author

**Rupam Ghosh**

B.Tech in Electronics & Communication Engineering

* GitHub: [@Rupam4604](https://github.com/Rupam4604)
* Project Repository: [Smart Parking System](https://github.com/Rupam4604/Smart-parking-system)

## 📄 License

This project is intended for educational and portfolio purposes. Add a specific open-source license if you wish to define reuse and distribution permissions.
