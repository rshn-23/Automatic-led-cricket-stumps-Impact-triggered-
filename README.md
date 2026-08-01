# Low-Cost Automatic LED Cricket Stump & LED Bail Prototype

> A low-cost, impact-triggered LED wicket indication system designed for local cricket players using tennis balls, hard tennis balls, and rubber balls.

## 👨‍💻 Author

**G R ROSHAN**

## 📌 Project Overview

This project consists of two separate prototypes:

1. **Automatic LED Cricket Stump**
2. **Automatic LED Bail**

Both prototypes use the same magnetic sensing principle and electrical circuit, while having different mechanical arrangements.

The objective was to develop a simple, affordable and durable LED wicket indication system for local cricket players without relying on expensive commercial LED wicket systems.

The prototype was developed for approximately **₹450**.

---

## 🎯 Project Objective

The main objective of this project is to bring an affordable form of LED wicket technology to everyday/local cricket players.

The system is designed for use with:

- Tennis balls
- Hard tennis balls
- Rubber balls

It is **not designed for leather cricket balls**.

---

## 💡 Key Idea

The prototype uses a **12 mm Normally Closed (NC) reed switch** together with **two permanent magnets**.

The two-magnet arrangement was developed after encountering a component mismatch during construction.

### Magnetic Mechanism

The system uses:

- 🧲 **Fixed Magnet** – positioned near the reed switch
- 🧲 **Moving Magnet** – attached to the moving part of the wicket mechanism

The magnetic fields from the two magnets control the operating state of the reed switch.

When the moving component is displaced, the moving magnet changes its position relative to the reed switch. This changes the magnetic field at the reed switch and causes the required switching action for the LED indication.

This same principle is used in both the stump and bail prototypes.

---

## 🔌 Circuit

The prototype uses a simple electrical circuit consisting of:

- 9 V battery
- 12 mm NC reed switch
- LED
- Permanent magnets
- Connecting wires

### Important Note

The prototype was built without an external resistor.

---

## 🧩 Why Two Magnets?

The two-magnet arrangement was one of the key problem-solving aspects of the project.

An NC reed switch was obtained instead of the originally intended configuration. Rather than abandoning the project or immediately replacing the component, the magnetic arrangement was redesigned.

A fixed magnet was used near the reed switch, while another magnet was incorporated into the moving mechanism.

This allowed the NC reed switch to be used effectively for the intended LED-triggering mechanism.

---

## 🏗️ Prototype Development

The prototypes were developed and tested through repeated real-world use.

### Development

- Designed and assembled independently
- Low-cost construction
- Approximately ₹450 development cost
- Magnetic switching mechanism
- Compact LED indication system
- Designed for local cricket use

---

## 🧪 Real-World Testing

The LED stump prototype was tested extensively in actual local playing conditions.

### Testing Conditions

- Used approximately **4+ hours per day**
- Used for approximately **1.5 months**
- Transported approximately **4 km** to the playing ground in a bag
- Exposed to balls travelling at high speed during local play
- Tested with tennis balls
- Tested with hard tennis balls
- Tested with rubber balls
- Tested in temperatures of approximately **42°C**
- Exposed to mild drizzle
- Used during night street cricket
- Stored unused for approximately one month

### Durability

After approximately 1.5 months of heavy use, the prototype continued to function properly.

During the testing period:

- No battery replacement was required
- No wires were replaced
- No electronic components were replaced
- Waterproofing tape was replaced when it became dirty/worn

The prototype could also be used as a **normal non-LED stump during daytime**, allowing flexibility between normal and LED-enabled play.

---

## 🏏 Separate Stump and Bail Prototypes

The LED stump and LED bail are **two separate prototypes**.

They should not be considered as one combined prototype.

However, both prototypes:

- Use the same basic circuit
- Use the same NC reed-switch approach
- Use two magnets
- Use magnetic switching
- Provide LED indication when the mechanical condition changes

The mechanical implementation differs between the two.

---

## 💰 Cost

Approximate prototype development cost:

**₹450**

The project was intentionally developed using inexpensive and easily available components.

The goal was to explore whether useful sports technology could be created at a fraction of the cost of commercially available LED wicket systems.

---

## ⚙️ Features

- Low-cost design
- Impact-triggered LED indication
- Magnetic sensing
- Two-magnet mechanism
- 12 mm NC reed switch
- 9 V battery operation
- No external resistor used in the prototype
- Suitable for tennis/rubber/hard tennis ball cricket
- Daytime normal-stump functionality
- Tested under real-world conditions
- Designed and built as an independent prototype

---

## 🧠 Engineering Challenges

### Challenge 1 — NC Reed Switch

The reed switch available for the project was NC rather than the originally expected configuration.

### Solution

Instead of replacing the component, the magnetic arrangement was redesigned using two magnets.

This became an important part of the prototype's engineering approach.

---

### Challenge 2 — Mechanical Integration

The electronic components had to be fitted into a compact cricket-wicket structure while allowing the mechanism to respond reliably to ball impact.

The design was repeatedly tested and adjusted until it worked reliably during actual play.

---

## 📊 Results

After extensive real-world use, the LED stump prototype continued to operate successfully.

The prototype demonstrated that a simple magnetic switching mechanism can be used to create a low-cost LED wicket indication system for local cricket.

The project also demonstrated practical engineering skills including:

- Circuit assembly
- Magnetic sensing
- Mechanical design
- Problem solving
- Prototyping
- Field testing
- Iterative improvement

---

## 📷 Project Documentation

The repository can contain:

```text
Automatic-led-cricket-stumps-Impact-triggered/
│
├── README.md
├── LICENSE
│
├── Documentation/
│   └── Automatic_Stumps_v1_2026.pdf
│
├── Circuit/
│   ├── Bail_Circuit.png
│   └── Bail_Circuit_Dismissed.png
│
├── Images/
│   └── Prototype.png
│
└── Videos/
    ├── Bails_V2.mp4
    ├── Stump_Close_Up.mp4
    └── Stumps_Reliability.mp4
