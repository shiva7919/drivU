
---

<img width="1698" height="920" alt="Image" src="https://github.com/user-attachments/assets/2b6b9eef-ecba-4a5d-88c5-106614ca37b9" />

## USER Screen Doc
### Screen 1: Trip Setup (One Way)
- **Purpose:** Allows the user to define a single, point-to-point trip by selecting pickup and drop-off locations.
- **UI Components:**
    - Map View (Interactive background).
    - "Pick up location" Input Field.
    - "Where to" Input Field.
    - "One Way" Toggle/Pill (Visual indicator, implied as default selected state).
    - "Drop Pin on Map" Button.
    - "Confirm" Button (Primary Call to Action).
- **User Interaction & Logic:**
    - *On Load:* Map centers on device GPS location. "Pick up location" field attempts to auto-fill with "Current Location" (if permissions granted).
    - *On Tap (Drop Pin on Map):* User can manually adjust the pickup point by dragging the map. The address at the center crosshair updates the "Pick up location" field.
    - *On Tap (Confirm):* Validates that "Where to" is not empty and not identical to "Pick up location." If valid, sends API request and navigates to **Screen 2: Waiting to confirm**.
    - *Input Validation:* "Where to" field must contain text (min 2 characters). Cannot match "Pick up location" string exactly.
- **State Management:**
    - *Loading State:* Disabled "Confirm" button with a loading spinner while fetching route estimates.
    - *Error State:* "Unable to find route. Please check address." toast message.
- **Edge Cases:**
    - *GPS Permission Denied:* "Pick up location" field remains blank; user must type address manually. Map defaults to a generic city view.
    - *Offline Mode:* "Confirm" button displays "No internet connection" error.
- **Navigation:** Clicking 'X' (not pictured, but standard OS back) dismisses the flow. Clicking 'Confirm' goes to **Screen 2**.

### Screen 2: Waiting to Confirm
- **Purpose:** Displays the selected ride details while the system searches for a nearby driver to accept the request.
- **UI Components:**
    - Map View (Displaying **Drive Path** overlay).
    - **Car Model** Text (e.g., "Suzuki Swift").
    - **Transmission Type** Text (e.g., "Manual").
    - **Drive Route** Text (Summary of origin/destination).
    - **Cancel Ride** Button.
    - Animated "Searching" Indicator (Inferred, not explicitly listed but standard).
- **User Interaction & Logic:**
    - *On Load:* The app establishes a real-time connection (WebSocket/SSE) to the driver dispatch service. The **Drive Path** (route polyline) is drawn on the map.
    - *On Tap (Cancel Ride):* Immediately transitions to **Screen 3: Reason for Cancellation**.
    - *On Event (Driver Found):* The screen state changes from "Waiting" to "Driver Confirmed" and transitions to **Screen 6 (Trip Tracking)** .
- **State Management:**
    - *Searching State:* **Cancel Ride** button is active.
    - *Found State:* Screen automatically navigates away.
    - *No Drivers Available:* After a set timeout (e.g., 120s), UI displays "No drivers nearby. Please try again." with a "Retry" button that reloads Screen 1.
- **Edge Cases:**
    - *App Backgrounded:* If a driver accepts while the app is in the background, a high-priority push notification must wake the app directly to **Screen 6**.
- **Navigation:** Clicking **Cancel Ride** goes to **Screen 3**.

### Screen 3: Reason for Cancellation
- **Purpose:** Collects structured feedback when the user manually aborts the ride request process.
- **UI Components:**
    - Header: "Reason for Cancellation".
    - List of predefined options (Inferred: Wait time too long, Changed destination, Driver too far).
    - Text Input Field (Inferred for "Other" reason).
    - **Submit** Button (Enabled only when a reason is selected).
- **User Interaction & Logic:**
    - *On Load:* Predefined cancellation chips are displayed.
    - *On Tap (Submit):* Sends the cancellation reason to the backend and clears the active ride session. Returns user to **Screen 1**.
    - *Input Validation:* At least one radio button/chip must be selected for **Submit** to be interactive.
- **State Management:**
    - *Submitting State:* **Submit** button shows a loading spinner and is disabled to prevent double-tapping.
    - *Success State:* Brief "Ride Cancelled" confirmation appears before navigation.
- **Edge Cases:**
    - *User Closes Screen:* If user presses back or swipes away without submitting, the ride request should **remain active** (Screen 2 state is preserved).
- **Navigation:** **Submit** -> Navigates back to **Screen 1**. System Back -> **Screen 2**.

### Screen 4: Developer Testing & Automation Panel
- **Purpose:** **[Developer Testing Note / Hidden Feature]** A debug utility screen used by QA to simulate edge cases and test plugin attachments without affecting production data.
- **UI Components:**
    - Title: "Automation Status".
    - Toggle: "User profile status: Inactive / Active".
    - Log Output: "Plugin Attachments" list.
    - Interactive Element: "[searching]" Field (Simulates database query delay).
    - "Reset" or "Clear" Button (Inferred).
- **User Interaction & Logic:**
    - *On Load:* Reads the current build variant. **This screen is only accessible via a secret gesture (e.g., triple-tap on version number) or a direct debug scheme URL.**
    - *On Tap (Inactive Toggle):* Sets a local override flag `user_status = INACTIVE`. This forces **Screen 1** to show a "Account inactive" error if the user tries to proceed.
    - *Logic:* The `[searching]` text indicates a simulated network latency loop for testing loading spinners.
- **State Management:** All toggles are stored in volatile memory (cleared on app termination).
- **Edge Cases:** **CRITICAL:** This screen and its associated logic **MUST NOT** be included in the Production build variant. Use a compiler directive (`#if DEBUG`) to isolate it.
- **Navigation:** Back gesture returns to the previous screen (usually App Settings or Screen 1).

### Screen 5: Share Your Ride
- **Purpose:** Allows the user to send a live tracking link of their upcoming trip to emergency contacts or friends.
- **UI Components:**
    - Header: "Share Your Ride".
    - Map Thumbnail (Static preview of **Drive Path**).
    - Contact Picker List.
    - **Share** Action Button (Opens native OS Share Sheet).
    - **Go** Button (Primary Call to Action).
- **User Interaction & Logic:**
    - *On Load:* The system checks for contact permissions and displays recent contacts if available.
    - *On Tap (Go):* Confirms the safety contact selection and initiates the ride tracking session. This action triggers the transition to **Screen 6**.
    - *Input Validation:* At least one contact must be selected OR the system "Share Link" action must be performed to enable the **Go** button.
- **State Management:**
    - *Permission Denied:* UI falls back to a "Share Link" button only, allowing the user to copy a link manually.
- **Edge Cases:**
    - *User Profile Inactive:* If the debug override from **Screen 4** is active, tapping **Go** displays a non-dismissible modal: "Ride sharing unavailable. Account inactive."
- **Navigation:** Clicking **Go** navigates to **Screen 6**.

### Screen 6: Trip Tracking (Driver En Route)
- **Purpose:** Real-time monitoring of the vehicle's approach and the active journey.
- **UI Components:**
    - Live Map View (Driver location updates).
    - **Car Model** and License Plate Card.
    - **Transmission Type** Badge.
    - **Drive Route** Progress Bar.
    - **Cancel Ride** Button (Visible until driver arrives).
    - "Contact Driver" Icons (Call/Message).
- **User Interaction & Logic:**
    - *On Load:* Map camera frames both driver and pickup pins. Polling begins for driver GPS (every 5-10s).
    - *On Tap (Cancel Ride):* If ride hasn't started (pre-pickup), navigates to **Screen 3**. If ride has started, cancellation is disabled.
- **State Management:**
    - *Background Mode:* Must utilize **Foreground Service (Android)** or **Live Activities (iOS)** to keep the map updated and prevent app suspension.
- **Edge Cases:**
    - *Driver GPS Lost:* Display a banner warning: "Driver location inaccurate. Please contact driver."
- **Navigation:** Ride completion automatically transitions to **Screen 7**.

### Screen 7: Trip Completion & Rating
- **Purpose:** Final summary of the trip including fare payment and driver feedback.
- **UI Components:**
    - Fare Breakdown Card.
    - 5-Star Rating Input.
    - Tip Selection Chips (Inferred).
    - Payment Method Chip.
    - **Submit** Rating Button.
    - **Go** / **Done** Button (Returns to Home).
- **User Interaction & Logic:**
    - *On Load:* Final receipt is rendered. User can adjust tip percentage.
    - *On Tap (Submit):* Sends the rating and tip to the server.
    - *On Tap (Go):* Dismisses the flow and returns the user to **Screen 1** (Main Booking Screen).
- **State Management:**
    - *Offline Rating:* If network is unavailable, rating data is stored in local cache and queued for submission when connectivity returns.
- **Navigation:** **Go** -> Pops all screens and returns to **Screen 1**.

---

### API Endpoint Requirements (Proposed)

| Method | Endpoint | Description | Relevant Screen |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/ride/estimate` | Returns fare preview and polyline for **Drive Path**. | Screen 1 |
| `POST` | `/api/v1/ride/request` | Creates a ride entity. Returns `ride_id` and connection details for real-time updates. | Screen 2 |
| `GET` | `/api/v1/ride/:id/status` | Polling fallback for **Car Model**, **Transmission Type**, and ETA. | Screen 2, 6 |
| `POST` | `/api/v1/ride/:id/cancel` | **Body:** `{ "reason": "string" }`. | Screen 3 |
| `POST` | `/api/v1/tracking/share` | **Body:** `{ "ride_id": "string", "recipients": [] }`. Returns public tracking URL. | Screen 5 |
| `POST` | `/api/v1/ride/:id/rating` | **Body:** `{ "score": number, "tip_amount": number }`. | Screen 7 |

