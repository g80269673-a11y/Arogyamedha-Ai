# आरोग्यमेधा AI (ArogyaMedha AI) — Healthcare Dashboard

A single-file (`index.html`) role-based healthcare web application designed around **आरोग्यमेधा AI (ArogyaMedha AI)**, supporting standard user workflows (medicine dispensing via voice/text + QR order payment, prescription camera/upload helper, medicine history, hospital/pharmacy/specialist map finder, and a multilingual AI health assistant) alongside administrator controls (Admin Dashboard, inventory preview, Medical Dispenser slot testing and voice manual review, and hardware connectivity).

## Key Features

### 1. Authentication & Role-Based Access Control

* **Standard User Flow:** Sign in or create an account with an email/Gmail address and optional location setup. Standard users access the Overview, Medicine Dispenser, Prescription Scanner, Medicine History, Hospital Finder, and AI Health Assistant.
* **Admin Flow:** Designated administrator credentials are verified via SHA-256 and open the **Admin Dashboard** directly, revealing management views (**Admin Dashboard**, **Medical Dispenser**, and **Machine Connectivity**) while keeping user-only dispenser ordering separated.
* **Session & Profile Display:** Displays the active user's name, email/Gmail address, and role (`USER` or `ADMIN`) in the interface.

### 2. User Medicine Dispenser ("Talk & Dispense" + QR Order Flow)

* **Voice & Text Selection:** Users can speak or type symptoms/needs (such as stomach pain, headache, fever, or cough) to highlight the matching slot or open the order flow.
* **Order QR Payment Modal:** Displays order details (Order ID, medicine item, slot, and amount) along with the order payment QR code (`Screenshot 2026-12-16 151001.png` with fallback handling).
* **Animated Dispensing Sequence (`0%` → `100%`):** Confirming payment runs a multi-step progress indicator, sends `SLOT1`–`SLOT4` when hardware/bridge is connected or runs a visual simulation when no physical hardware is attached, and logs completed dispenses into **Medicine History**.

### 3. Prescription Scanner & Map Directories

* **Prescription Helper:** Capture a photo via device camera or upload an image file, organize medicine/specialist items, and search nearby pharmacies or doctors on Google Maps.
* **Hospital & Specialist Finder:** Search hospitals, medical shops/pharmacies, clinics, and specialist doctors by city, area, PIN code, or current geolocation.

### 4. Multilingual AI Health Assistant

* Runs locally in the browser with a built-in knowledge base covering common medicine/health topics and step-by-step arithmetic, with language selection, voice input (`SpeechRecognition`), and optional spoken responses (`speechSynthesis`).

### 5. Admin Hardware & Machine Connectivity

* **Slot & Gate Controls:** Send `SLOT1`–`SLOT4`, motor stop (`X`), and `CLOSE` commands, plus test voice symptom matching in manual-review mode (highlighting slots for admin review without automatic dispensing).
* **Connectivity Options:** Supports Web Serial (`9600` baud), Bluetooth serial/HC-05 workflows, WebSocket bridge connections (`ws://` / `wss://`), and simulated status toggling.

## Publishing & Browser Notes

* **Static Hosting:** Because the app is contained in `index.html`, you can host it on platforms such as Netlify Drop or GitHub Pages. If using an external QR image file (`Screenshot 2026-12-16 151001.png`), upload it alongside `index.html` with matching file naming.
* **Hardware & Speech APIs:** Web Serial, microphone speech recognition, and geolocation depend on browser support (such as Chrome or Edge) and secure contexts (`https://` or `localhost`).

## Disclaimer

This project is a healthcare prototype for educational and demonstration purposes only. It does not provide medical diagnosis, prescription advice, or verified live pharmacy stock/pricing. Always consult a qualified doctor or licensed pharmacist for medical decisions.
