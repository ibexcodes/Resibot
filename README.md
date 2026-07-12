# ResiBots - Smart Student Accommodation Finder
<p align="center">
  <img src="https://github.com/ibexcodes/Resibot/blob/main/bcf9539a-1313-4ff3-ae51-81992c1f5861-2.png" width="200" alt="ResiBots Logo">
</p>

**ResiBots** is a specialized Android application designed to address the housing challenges faced by students in Gaborone, Botswana. The platform serves as a centralized marketplace where students can find, view, and reserve verified accommodations near their campuses.

---

## Key Features

### Advanced Filtering & Search
- **Category-Based Browsing:** Quickly switch between Studios, Apartments, Houses, and Shared Rooms.
- **Dynamic Filters:** Filter by monthly rent, deposit amount, location (Gaborone West, Broadhurst, Tlokweng, etc.), and availability date.
- **Smart Search:** Search by amenities, title, or specific neighborhoods.

### Campus-Centric Navigation
- **Automatic Distance Calculation:** Instantly see how far a property is from major institutions like **BAC**, **UB**, **Botho**, and **BUAN**.
- **One-Click Directions:** Open Google Maps directly from the app to view walking or transit routes to campus.

### Seamless Reservations
- **Instant Booking:** Secure a spot with a single tap, generating a unique reference number for tracking.
- **Real-Time Status:** Properties are marked as "Reserved" immediately to prevent double bookings.
- **Search Alerts:** Get notified when new properties matching your budget become available.

---

## Tech Stack

- **Language:** [Kotlin](https://kotlinlang.org/)
- **Architecture:** MVVM (Model-View-ViewModel) with Clean Architecture principles.
- **Database:** [Room Persistence Library](https://developer.android.com/training/data-storage/room) for local SQLite data management.
- **Concurrency:** [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html) & [Flow](https://kotlinlang.org/docs/flow.html) for reactive UI updates.
- **UI:** Material Design 3, Fragment Navigation, and custom ViewComponents.
- **Notifications:** Android Notification Manager for search match alerts.

---

## Project Structure

- `com.example.resibots.data`: Entities, DAOs, and AppDatabase.
- `com.example.resibots.ui`: Fragments and Activities (Home, Filter, Listings, Details).
- `com.example.resibots.viewmodel`: ListingViewModel for shared state management.
- `com.example.resibots.utils`: Distance calculation and notification helpers.


. **Open in Android Studio:**
   - Import the project and let Gradle sync.
. **Run the App:**
   - The database is pre-seeded with 50+ diverse listings across Gaborone for immediate testing.
   - Use the sample credentials or create a new student account.

---

## Database Schema

The app utilizes three primary entities:
- **User:** Stores student credentials and institution details.
- **Listing:** Contains property details (Price, Location, Type, Amenities, Image Resources).
- **Reservation:** Links users to listings with a reference number and timestamp.

---

## Motivation

Finding affordable, safe, and close-to-campus housing is a major stressor for students in Botswana. ResiBots aims to eliminate "house hunting" fatigue by providing transparency in pricing, location, and availability, ensuring every student finds their "home away from home" efficiently.

---

## License
This project was developed for academic purposes as part of the Android Development curriculum.
