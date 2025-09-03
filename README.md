# 💬 Simple Chat Simulation (Java Multithreading)

## 📌 Overview
This is a **multi-threaded Java application** that simulates a simple chat system using the `Thread` class.  
Each user is represented as a **thread** (`ChatUser`) that sends messages, and the system demonstrates key multithreading concepts such as:
- Thread **creation**  
- Thread **priorities**  
- **Suspending** and **resuming** threads  
- **Stopping** threads  
- Checking if a thread **isAlive()**  
- Using **join()** for synchronization  

---

## ⚙️ Features
- 👤 Each chat user runs on its own thread.  
- ⏸️ Ability to suspend and later resume a user.  
- 🛑 Gracefully stop users (threads).  
- 🏷️ Demonstrates thread priorities (`NORM_PRIORITY`, `MAX_PRIORITY`).  
- ✅ Uses `isAlive()` and `join()` to check and synchronize thread states.  

---

## 🏗️ Technologies Used
- **Language**: Java  
- **Libraries**: Core Java (`java.lang.Thread`)  

---

## 📜 How It Works
1. Two chat users (`Alice` and `Bob`) are created as threads.  
2. Both users start sending messages.  
3. After 2 seconds, Bob is suspended.  
4. After another 2 seconds, Bob is resumed.  
5. Finally, both Alice and Bob are stopped gracefully.  
6. Thread states are checked using `isAlive()`.  

---

## ▶️ How to Run
1. Clone this repository or download the file.  
2. Save the program as `SimpleChat.java`.  
3. Open a terminal/command prompt in the file location.  
4. Compile the program:  
   ```bash
   javac SimpleChat.java

