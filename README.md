# 🏥 MediHealth - Smart Doctor Appointment Platform  

**MediHealth** is a full-stack web application designed to modernize healthcare by simplifying the process of **doctor appointment booking**. It provides three levels of access: **Patient**, **Doctor**, and **Admin**, each with unique features. The platform also integrates **Stripe and Razorpay** for secure online payments.  

Built on the **MERN stack (MongoDB, Express.js, React.js, Node.js)**, MediHealth ensures a seamless, reliable, and scalable healthcare experience.  

---

## ⚡ Tech Stack  

- **Frontend**: React.js  
- **Backend**: Node.js, Express.js  
- **Database**: MongoDB  
- **Authentication**: JSON Web Token (JWT)  
- **Payment Gateways**: Stripe, Razorpay  

---

## 🔑 Key Features  

### 1. Three-Level Authentication  

- **Patient Login**:  
  - Register, log in, and book appointments.  
  - Manage appointments (view, reschedule, cancel).  
  - Pay securely via Cash, Stripe, or Razorpay.  
  - Maintain a personalized profile (name, email, DOB, gender, address, profile photo).  

- **Doctor Login**:  
  - Dashboard with earnings, number of patients, and latest bookings.  
  - Manage profile (fees, availability, address, description).  
  - View detailed appointment list with patient details and payment mode.  

- **Admin Login**:  
  - Full control to manage doctors and appointments.  
  - Dashboard with key stats: doctors, patients, appointments, latest bookings.  
  - Add new doctors (image, specialty, experience, fees, etc.).  
  - Cancel or complete any appointment.  

---

## 📌 Main Pages  

### 🏠 Home Page  
- Search doctors by specialty.  
- View featured/top doctors.  
- Informational sections: About Us, Privacy Policy, Contact Us.  
- Footer with navigation links.  

### 🩺 All Doctors Page  
- List of available doctors.  
- Filter by specialty.  
- Navigate to doctor profile for booking.  

### 📄 About Page  
- Vision & mission of MediHealth.  
- **Why Choose MediHealth**:  
  - Efficiency in appointment management.  
  - Convenience with online payments.  
  - Personalized user experience.  

### 📞 Contact Page  
- Contact details and office address.  
- Explore careers at MediHealth.  

### 📅 Doctor Appointment Page  
- Doctor profile: picture, qualifications, experience, description.  
- Appointment booking form (date, time, payment method).  
- Related doctors displayed.  
- Requires account login for booking.  

### 👤 User Profile  
- View and edit personal profile.  
- Upload profile photo.  
- See upcoming and past appointments.  
- Logout option.  

### 📊 Admin Panel  
- Dashboard with analytics (doctors, patients, appointments).  
- Add new doctor profile.  
- Manage doctors list (edit/delete).  
- View and manage all appointments.  

### 👨‍⚕️ Doctor Dashboard  
- Track total earnings.  
- View all appointments with patient details.  
- Mark appointments as completed or cancelled.  
- Update availability and profile details.  

---

## 💳 Payment Integration  

- **Cash**  
- **Stripe**  
- **Razorpay**  

Ensures safe and seamless transactions within the booking workflow.  

---

## 🚀 Project Setup  

To run MediHealth locally:  

1. **Clone the Repository**  
   ```bash
   git clone https://github.com/your-username/medihealth.git
   cd medihealth
2. **Install Dependencies**  
   ```bash
   npm install
   cd client
3. **Configure Environment Variables**
Create a .env file in the root directory with:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_API_KEY=your_stripe_api_key
RAZORPAY_API_KEY=your_razorpay_api_key


4. **Run the Application**

npm run dev

## 📦 Folder Structure
medihealth/
├── client/          # React.js Frontend
├── server/          # Node.js + Express Backend
├── models/          # MongoDB Schemas
├── controllers/     # Business Logic
├── routes/          # API Endpoints
├── middleware/      # Auth & Error Handlers
├── config/          # DB & Payment Configs
├── utils/           # Helper Functions
├── public/          # Static Assets
└── .env             # Environment Variables

## 🤝 Contributing

We welcome contributions from developers, designers, and healthcare enthusiasts.

Fork the repository

Create a new feature branch

Submit a Pull Request 🚀

## 🌟 Acknowledgements

MongoDB, Express.js, React.js, Node.js for the robust MERN stack.

Stripe & Razorpay for smooth payment integration.

Open-source community for resources and inspiration.