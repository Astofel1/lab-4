# WAD621S – Lab 4: Registration → Profile Cards

- **Name:** Astofel Jelukeni Matheus  
- **Student Number:** 223061069  
- **Module:** WAD621S  
- **Assignment:** Lab 4 (Registration → Profile Cards)  

---

## Project Description
This lab implements a **student registration system** using **HTML, CSS, and JavaScript**.  

- Users fill in a **registration form** with details such as name, email, programme, year, interests, and a photo.  
- The system validates inputs (required fields, email format, year selection).  
- On successful submission:
  - A **profile card** is dynamically generated and displayed.  
  - A corresponding row is added to the **summary table**.  
- Each profile card and table row includes **Edit** and **Remove** buttons.  
- Profiles are also **persisted in LocalStorage**, so they remain even after the page is refreshed.  

---

##  Features
- Accessible form with labels and aria-live feedback  
- Inline validation with error messages  
- Profile card creation (DOM manipulation)  
-  Summary table synchronized with cards  
-  Remove action to delete entries  
-  **Edit action** → load data back into form, update card + table row  
-  **LocalStorage persistence** → profiles are saved and restored on page load  

**Stretch Goals (implemented):**
-  Persist profiles using LocalStorage (done )  

**Stretch Goals (optional, not yet implemented):**
Search / filter feature for cards and table  

---

## Technologies Used
- **HTML5** → Semantic structure  
- **CSS3** → Styling and layout  
- **JavaScript (ES6)** → DOM manipulation, validation, edit/remove logic, LocalStorage  


---

##  How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<astofel_>/WAD621S-Lab4.git
