![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Maintained](https://img.shields.io/badge/maintained-yes-brightgreen)

# 🎬 Movie Booking System
A **Python-based GUI application** for managing cinema ticket bookings with a modern, user-friendly interface built using **Tkinter**.
It allows users to view movies, book tickets, check bookings, refund tickets, and generate a bill — all inside a clean graphical interface.

![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/home.png?raw=true)
![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/booking.png?raw=true)
![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/bookinghistory.png?raw=true)
![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/refund.png?raw=true)
![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/bill.png?raw=true)
![Image Alt](https://github.com/simitha2002/Movie-Ticket-Booking-System---Python/blob/master/screenshots/exit.png?raw=true)


## 📋 Table of Contents

1. Features
2. Screenshots
3. Installation
4. Usage
5. Project Structure
6. Technologies Used
7. How It Works
8. Future Enhancements
9. Contact

### ✨ Features
**Core Functionality**

- **🎥 View Movies:** Browse all available movies with complete details

  - Movie ID, Title, Language
  - Showtime and Price
  - Available Seats (real-time updates)


- **🎫 Book Tickets:** Easy and intuitive ticket booking

  - Select movie by ID
  - Choose number of seats
  - Automatic seat availability check
  - Random discount coupon system (10% or 20% off)


- **📜 View Bookings:** Complete booking history

  - Booking ID and Movie details
  - Number of seats booked
  - Total amount paid
  - Booking status (Booked/Refunded)


- **💰 Refund System:** Process ticket refunds seamlessly

  - Enter booking ID to refund
  - Automatic seat restoration
  - Status update to "Refunded"


- **🧾 Generate Bills:** Detailed receipt generation

  - Complete transaction details
  - Subtotal, discount, and final amount
  - Professional receipt format


- **👋 Exit Tab:** Graceful application closure

  - Thank you message
  - Confirmation before exit

#### Technical Features

- Persistent data storage using CSV files
- Real-time seat availability updates
- Auto-generated sequential booking IDs
- Input validation and error handling
- Modern dark-themed UI with golden accents
- Responsive design with tabbed navigation

### 📸 Screenshots

**Main Interface**

The application features a clean, modern interface with six main tabs:

**1. View Movies Tab**

- Displays all available movies in a sortable table
- Shows movie ID, title, language, showtime, price, and available seats

**2. Book Ticket Tab**

- Simple form to enter movie ID and number of seats
- Automatic coupon application for lucky customers
- Real-time booking confirmation

**3. View Bookings Tab**

- Complete history of all bookings
- Status tracking for each booking

**4. Refund Ticket Tab**

- Easy refund processing by booking ID
- Automatic seat restoration

**5. Generate Bill Tab**

- Professional receipt generation
- Detailed breakdown of charges

**6. Exit Tab**

- Friendly goodbye message
- Confirmation dialog before closing

### 🚀 Installation
#### Prerequisites

- Python 3.7 or higher
- Tkinter (usually comes with Python)

#### Setup Steps

1. Clone the repository
2. Create required CSV files
3. Update file paths in the code (if needed)
4. Run the application

### 💻 Usage
#### Booking a Ticket

1. Click on the **"View Movies"** tab to see available movies
2. Note the Movie ID of your preferred movie
3. Navigate to the **"Book Ticket"** tab
4. Enter the Movie ID
5. Enter the number of seats you want to book
6. Click **"Book Ticket"**
7. The system will automatically apply a discount coupon if you're lucky!
8. A confirmation message will show your Booking ID and total amount

#### Viewing Bookings

1. Go to the **"View Bookings"** tab
2. See all past and current bookings with their status
3. Click **"Refresh"** to update the list

#### Processing a Refund

1. Navigate to the **"Refund Ticket"** tab
2. Enter the Booking ID you want to refund
3. Click **"Process Refund"**
4. Confirmation message will appear
5. Seats will be automatically restored to the movie

#### Generating a Bill

1. Go to the **"Generate Bill"** tab
2. Enter the Booking ID
3. Click **"Generate Bill"**
4. View the detailed receipt with all transaction information

#### Exiting the Application

1. Click on the **"Exit"** tab
2. Click **"Exit Application"**
3. Confirm in the dialog box

### 📁 Project Structure

---
```
Movie-Ticket-Booking-System-Python/
│
├── notebooks/
│   └── Ticket Booking System.ipynb   # Main application file
│
├── data/
│   ├── movies.csv       # Movie file
│   └── bookings.csv     # Booking records (auto-generated)
│
├── screenshots/
│   ├── home.png
│   ├── booking.png
|   ├── bookinghistory.png
│   ├── refund.png
|   ├── bill.png
│   └── exit.png
│
└── README.md           # Project documentation

```
---

### 🛠️ Technologies Used

**Core Technologies:**
- **Python 3.x** - Core programming language
- **Tkinter** - GUI framework for desktop application
- **CSV Module** - Data storage and management
- **Random Module** - Coupon generation system

**Development Tools:**
- **Jupyter Notebook** - Interactive development environment

### 🔧 How It Works

#### Data Flow

1. **Initialization**

- Application loads movies from movies.csv
- Checks for existing bookings.csv or creates new one
- Sets booking counter based on last booking ID


2. **Booking Process**

- Validates movie ID and seat availability
- Randomly selects a discount coupon (or none)
- Calculates subtotal, discount, and final amount
- Creates booking record
- Updates seat availability in movies.csv
- Saves booking to bookings.csv


3. **Refund Process**

- Locates booking by ID
- Updates status to "Refunded"
- Restores seats to movie inventory
- Updates both CSV files


4. **Discount System**

- **DISCOUNT10**: 10% off total amount
- **DISCOUNT20**: 20% off total amount
- **No Coupon**: Full price
- Approximately 33% chance for each outcome

#### File Structure
**movies.csv Format:**

movie_id,title,language,showtime,price,seats

**bookings.csv Format:**

booking_id,movie_id,title,language,showtime,price,seats_booked,subtotal,discount,total_amount,coupon,status

### 🎯 Future Enhancements

- User authentication and login system
- Seat selection interface (visual seat map)
- Payment gateway integration
- Email confirmation for bookings
- Movie poster/image display
- Search and filter functionality
- Database integration (SQLite/MySQL)
- Multiple cinema halls support
- Booking cancellation with time constraints
- Admin panel for movie management
- Booking statistics and analytics
- QR code generation for tickets

### 👨‍💻 Author

Simitha Ummer

- GitHub: https://github.com/simitha2002
- Email: simithau@gmail.com
- LinkedIn: http://www.linkedin.com/in/simitha-ummer-69a848350

### 🙏 Acknowledgments

- Thanks to the Python community for excellent documentation
- Inspired by real-world cinema booking systems
- Built as a learning project for GUI development with Tkinter
