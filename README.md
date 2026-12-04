<div align="center">
  <h1>WMS — Warehouse Management System</h1>
  <p>
    <img src="https://img.shields.io/badge/Java_17-74070D?style=for-the-badge&logo=openjdk&logoColor=FCF7E9" alt="Java 17" />
    <img src="https://img.shields.io/badge/JavaFX_21-46462A?style=for-the-badge&logo=java&logoColor=FCF7E9" alt="JavaFX 21" />
    <img src="https://img.shields.io/badge/Maven-240B0C?style=for-the-badge&logo=apachemaven&logoColor=F3E3B2" alt="Maven" />
    <img src="https://img.shields.io/badge/MVC_Architecture-74070D?style=for-the-badge" alt="MVC Architecture" />
  </p>

  <p align="center"><img src="assets/dashboard.png" alt="WMS Current Stock Dashboard" width="60%" /></p>
  
</div>

---

### Overview

A desktop **Warehouse Management System (WMS)** built with **Java 17** and **JavaFX 21**. Originally prototyped as a state-machine console application, the project evolved into a full GUI desktop application featuring a custom frameless window, dark-themed CSS styling, and automatic JSON local storage.

---

### Key Features

* **Live Stock Dashboard:** Interactive `TableView` displaying zero-padded 5-digit item IDs (`00001`), product names, quantities, and categories.
* **Item Cataloging:** Dedicated registration form with input validation against empty fields and negative quantities.
* **Stock Movement Tracking:** Separate workflows for recording **Stock Entries (`+`)** and **Stock Exits (`-`)**, preventing negative inventory balances.
* **Safe Item Removal:** Modal confirmation dialog (`ConfirmationDialogView`) with keyboard `ESC` support before deleting records.
* **JSON Data Persistence:** Custom lightweight JSON serialization (`stock.json`) in `StockService` that automatically saves and restores inventory state and ID sequences across sessions.
* **Custom Frameless Window:** Custom `TitleBarView` supporting window dragging, double-click maximize/restore, and 8-directional edge resizing.

---

### Project Architecture (MVC)

The codebase separates UI rendering, business rules, and data models into distinct packages:

| Package / File | Responsibility |
| :--- | :--- |
| **`App.java`** | Entry point initializing the transparent `Stage`, `MainView`, `MainController`, and `style.css`. |
| **`model/Item.java`** | Core domain entity encapsulating item ID, name, quantity, and category. |
| **`service/StockService.java`** | Business logic for CRUD operations, stock validation, and `stock.json` file I/O. |
| **`controller/MainController.java`** | Event routing, view switching, form validation, and user feedback handling. |
| **`view/*`** | Modular JavaFX components (`MainView`, `RegisterItemView`, `StockUpdateView`, `RemoveItemView`, `ConfirmationDialogView`, `TitleBarView`). |
| **`scripts/`** | Silent Windows launcher (`launch.vbs` + `.bat`) to start the JavaFX app without a background terminal window. |

---

### How to Build & Run

**Prerequisites:**
* **Java Development Kit (JDK) 17** or higher
* **Apache Maven 3.8+**

**Running via Maven (All Platforms):**
~~~bash
# Clone the repository
git clone https://github.com/gaiakaa/wms-console.git
cd wms-console

# Compile and launch the JavaFX application
mvn clean javafx:run
~~~

**Quick Launch on Windows:**
* Run the included `.bat` launcher script in the root directory, which executes `mvn javafx:run` silently via `scripts/launch.vbs`.

---

<div align="center">
  <sub>Part of <a href="https://github.com/gaiakaa"><strong>gaiakaa</strong></a>'s Software Architecture & Systems portfolio</sub>
</div>
