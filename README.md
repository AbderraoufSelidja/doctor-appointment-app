# doctor-appointment-app

## Project Overview

The **Doctor Appointment Scheduling App** is a mobile application designed to connect patients with healthcare providers, allowing them to easily search for doctors, book appointments, and manage prescriptions.  
Developed as part of the **Techniques de Développement Mobile (TDM)** module in the **2CS SIL** program at the Higher National School of Computer Science (ESI), the project integrates essential healthcare scheduling features while ensuring smooth user experience and real-time updates.


My main contribution to this project was the **Prescription Management** module with **Offline Mode and Synchronization**.


## Features

### My Contribution — **Prescription Management with Offline Mode**

- **Offline Mode with Synchronization**  
  - If offline, prescriptions are stored locally on the device.  
  - When internet connection is restored, all locally stored data is automatically synchronized with the server.  
  - When the internet connection is restored, the app automatically synchronizes the data with the server to ensure consistency across devices.
  - Ensures that prescription data is always up-to-date across devices.

- **Digital Prescription Creation**
  - Doctors can create detailed prescriptions including medication names, dosages, frequency, and special instructions.
  - They can also create prescriptions even without an internet connection; they are stored locally on the device.  

  ![Screenshot 1](./assets/1.png)  
  ![Screenshot 2](./assets/2.png) 

- **Prescription History**
  - Patients have access to their complete prescription history in the app.
  - They can also view their prescriptions offline, as the app caches previously loaded prescriptions locally.  

  ![Screenshot 5](./assets/5.png)
  ![Screenshot 3](./assets/3.png)  
  ![Screenshot 4](./assets/4.png)
  ![Screenshot 6](./assets/6.png)  
  

  
## Technologies Used
- **Frontend:** Kotlin (Jetpack Compose)
- **Backend:** REST API (FastApi)
- **Local Storage:** SQLite / Room Database
- **Synchronization:** WorkManager for background syncing
- **Other Tools:** PDF generation