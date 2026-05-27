# 🍔 CanteenGo (FoodOrdering System)

![CanteenGo Banner](canteengo_banner.png)

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM-4285F4?style=for-the-badge)](https://developer.android.com/topic/libraries/architecture/viewmodel)
[![Database](https://img.shields.io/badge/Database-Room_SQLite-073042?style=for-the-badge&logo=sqlite&logoColor=white)](https://developer.android.com/training/data-storage/room)

An elegant, robust, and offline-first Android application designed to streamline college and corporate canteen food ordering. **CanteenGo** brings the canteen's entire menu straight to the user's fingertips—reducing queues, organizing order history, and providing a modern, smooth ordering experience.

---

## 📖 Table of Contents
- [✨ Key Features](#-key-features)
- [🏛️ Architectural Design (MVVM)](#️-architectural-design-mvvm)
- [🛠️ Tech Stack & Libraries](#️-tech-stack--libraries)
- [📡 Reactive Data Flow](#-reactive-data-flow)
- [🗄️ Database Structure](#️-database-structure)
- [🚀 Setup & Installation](#-setup--installation)
- [🔮 Future Roadmap](#-future-roadmap)

---

## ✨ Key Features

- **🍔 Interactive Digital Menu:** Food items categorized neatly into four main counters (Beverages, Fast Food, North Indian, South Indian).
- **🛒 Dynamic Cart Management:** Add items directly from the list, modify quantities, and review active selections instantly.
- **🔄 Live Lifecycle-Aware Updates:** UI dynamically refreshes menu lists, active carts, and totals asynchronously using Android LiveData.
- **📦 Order History & Tracking:** Easily view current order status and track historical purchases offline.
- **⚡ Offline-First Architecture:** App keeps cart and order records intact even when closed or completely offline.
- **🎨 Premium Visual Experience:** Dynamic dark-mode-ready layouts, fast image-caching with **Glide**, and modern typography.

---

## 🏛️ Architectural Design (MVVM)

CanteenGo strictly implements the **Model-View-ViewModel (MVVM)** design pattern to enforce clean Separation of Concerns (SoC), improve testability, and minimize memory leaks.

```mermaid
graph TD
    UI[View: Activity/Fragment] <--> |Observes LiveData| VM[ViewModel: Menu/Cart/OrderVM]
    VM <--> |Requests Data| Repo[Repository: OrderRepository/MenuRepository]
    Repo <--> |Background Thread Query| DB[(Room local database)]
    Repo <--> |Unsplash API Seed| Mock[Mock Menu Seed Data]
```

### Component Structure
* **`ui` (View):** Activities (`MainActivity`, `ProfileActivity`), Fragments (`MenuFragment`, `CartFragment`, `PaymentFragment`, `OrderHistoryFragment`), and list adapters (e.g., `MenuAdapter`).
* **`viewmodel` (ViewModel):** Exposes observable data streams (`LiveData`) that bind dynamically to the UI.
* **`repository` (Repository):** Manages the data source abstraction layer, deciding whether to fetch from local cache (Room) or mock seeds.
* **`db` & `model` (Model):** Defins Room entities (`CartItemEntity`, `MenuItemEntity`, `OrderEntity`) and standard POJOs.

---

## 🛠️ Tech Stack & Libraries

- **Room Persistence:** An SQLite object-mapping library providing offline-first local data storage.
- **LiveData & ViewModels:** Enables reactive data flows that are lifecycle-aware, eliminating typical background thread crashes and memory leaks.
- **Navigation Component:** Safe-args transitions and consistent Backstack management via a Single-Activity setup.
- **ViewBinding:** Replaces `findViewById` to provide type-safe, null-safe XML element access with zero runtime performance cost.
- **Glide:** Dynamic, smooth image loading and caching from online URLs.
- **Retrofit & Gson:** Pre-configured in the dependencies to allow easy transition to REST API endpoints.

---

## 📡 Reactive Data Flow

Accessing SQLite databases directly on the Main (UI) thread in Android triggers `Application Not Responding (ANR)` errors. CanteenGo eliminates this using **reactive data-streaming** combined with multi-threaded execution:

1. **Background Thread Pool:** `AppDatabase.java` initializes a dedicated thread pool:
   ```java
   public static final ExecutorService databaseWriteExecutor = Executors.newFixedThreadPool(4);
   ```
2. **Dynamic Observable Stream:** Database queries return asynchronous `LiveData` wrappers:
   ```java
   @Insert(onConflict = OnConflictStrategy.REPLACE)
   void insert(CartItemEntity item);
   ```
3. **UI Lifecycle Binding:** In the UI (e.g. `CartFragment.java`), elements observe changes in the ViewModel:
   ```java
   cartViewModel.getCartItems().observe(getViewLifecycleOwner(), items -> {
       // Automatic UI update when database changes!
   });
   ```

---

## 🗄️ Database Structure

The application's relational data is managed locally through **Room Database** utilizing 3 main entities:

| Entity / Table | Purpose | Main Fields |
| :--- | :--- | :--- |
| **`MenuItemEntity`** | Caches the available food menu | `id`, `name`, `description`, `price`, `category`, `imageUrl` |
| **`CartItemEntity`** | Represents the active cart items | `id`, `name`, `price`, `quantity`, `imageUrl` |
| **`OrderEntity`** | Stores historical/active order receipts | `id`, `itemsJson`, `totalPrice`, `timestamp`, `status` |

---

## 🚀 Setup & Installation

### Prerequisites
- **Android Studio** (Koala | Ladybug or newer recommended)
- **Android SDK** 34+
- **JDK 17**

### Running the App
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/yaminikshetty/FoodOrderingsysytem.git
   cd FoodOrderingsysytem
   ```
2. **Open in Android Studio:**
   - Launch Android Studio and click **Open**.
   - Navigate to the project root directory and click **OK**.
3. **Sync and Run:**
   - Wait for Android Studio to finish indexing and syncing Gradle files.
   - Choose your emulator or physical Android device.
   - Click the green **Run (Play)** button to install and launch.

---

## 🔮 Future Roadmap

- [ ] **💳 Live Payment Gateways:** Integrate UPI / Stripe / Razorpay for direct payments.
- [ ] **🔔 Push Notifications:** Notify users in real-time when orders are ready.
- [ ] **☁️ Cloud Sync Backend:** Connect the app to a live Firebase database or REST API to enable real-time order tracking for canteen staff.
- [ ] **📈 Canteen Dashboard:** Create a web dashboard or separate app interface for canteen operators to manage and complete incoming orders.

---
Created with ❤️ by [Yamini K Shetty](https://github.com/yaminikshetty).
