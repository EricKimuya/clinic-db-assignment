# Clinic Booking System Database (Assignment)

## 📌 Assignment Info
This repository contains my solution for **Question 1: Build a Complete Database Management System**.  
The project implements a **Clinic Booking System** using MySQL.

- **Coursework Deliverable:** SQL schema file  
- **Submission Deadline:** 25th September 2025  

---

## 🎯 Objective
The goal of this assignment is to design and implement a **relational database** with:  
- Well-structured tables  
- Proper constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`)  
- Different types of relationships:  
  - **One-to-One** (Appointment → Visit Notes)  
  - **One-to-Many** (Patient → Appointments, Doctor → Appointments)  
  - **Many-to-Many** (Doctor ↔ Specialties)  

---

## 🗂️ Database Schema
The system includes the following entities:

- **Users** – staff accounts (admin, reception, doctor, nurse)  
- **Patients** – clinic patients  
- **Doctors** – registered doctors with license numbers  
- **Specialties** – medical specialties (e.g., Pediatrics, Dermatology)  
- **Doctor_Specialties** – junction table (many-to-many)  
- **Rooms** – clinic rooms for appointments  
- **Appointments** – patient bookings with doctors  
- **Visit_Notes** – one-to-one notes for each appointment  
- **Medications** – drug details  
- **Prescriptions** – issued during appointments  
- **Payments** – linked to appointments  

---

## 📂 Files
- `clinic_db.sql` → contains all SQL statements:
  - `CREATE DATABASE`
  - `CREATE TABLE`
  - Constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`)  
  - Indexes for optimization  
  - Seed data (default specialties, rooms, admin user)

---

## ⚙️ Setup Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/clinic-db-assignment.git
   cd clinic-db-assignment

2.Run the SQL file in MySQL:

    mysql -u root -p < clinic_db.sql

3. Verify that the database was created:
 
    SHOW DATABASES;
    USE clinic_db;
    SHOW TABLES;

📝 Example Queries

     View all patients:

        SELECT * FROM patients;


     Check appointments for a doctor:

        SELECT a.id, a.appointment_date, p.first_name, p.last_name
        FROM appointments a
        JOIN patients p ON a.patient_id = p.id
        WHERE a.doctor_id = 1;


    List doctors by specialty:

      SELECT d.first_name, d.last_name, s.name AS specialty
      FROM doctors d
      JOIN doctor_specialties ds ON d.id = ds.doctor_id
      JOIN specialties s ON ds.specialty_id = s.id;

✅ Deliverables

      A complete SQL schema in one file (clinic_db.sql).

      ERD relationships demonstrated: 1:1, 1:N, M:N.

      Proper database normalization and constraints applied.

👤 Author

Name: Eric Kimuya

Repository: GitHub Link

    

