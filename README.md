# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!doctype html>

<title>CAMU Schedule | Class Timetable</title>

<main class="container py-4 py-md-5">
  <header class="mb-4">
    <p class="text-primary fw-semibold text-uppercase mb-2">Daily overview</p>
    <h1 class="h2 mb-2">Class Timetable</h1>
    <p class="text-secondary mb-0">Monday, 8 December 2026</p>
  </header>

  <section class="card border-0 shadow-sm" aria-labelledby="schedule-heading">
    <div class="card-body p-3 p-md-4">
      <div class="d-flex flex-column flex-sm-row justify-content-between align-items-sm-center gap-2 mb-3">
        <h2 id="schedule-heading" class="h5 mb-0">Today’s classes</h2>
        <span class="badge text-bg-primary rounded-pill">4 classes</span>
      </div>

      <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover align-middle mb-0">
          <thead class="table-primary">
            <tr>
              <th scope="col">Time</th>
              <th scope="col">Course</th>
              <th scope="col">Instructor</th>
              <th scope="col">Room</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td class="text-nowrap">8:00–9:30 AM</td>
              <td>Mathematics</td>
              <td>Dr. Priya</td>
              <td>Room 204</td>
            </tr>
            <tr>
              <td class="text-nowrap">9:45–11:15 AM</td>
              <td>Computer Science</td>
              <td>Prof. Kumar</td>
              <td>Lab 3</td>
            </tr>
            <tr>
              <td class="text-nowrap">12:15–1:00 PM</td>
              <td>Engineering Workshop</td>
              <td>Ms. Meena</td>
              <td>Workshop 1</td>
            </tr>
            <tr>
              <td class="text-nowrap">1:15–2:45 PM</td>
              <td>Web Development</td>
              <td>Mr. Arun</td>
              <td>Room 312</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</main>

<footer class="container py-3 text-center text-secondary small">
  Prepared by Codex
</footer>
```

## OUTPUT:
<img width="1917" height="737" alt="733629981-7b6ab8bb-6508-4568-9a79-532310cc99d8" src="https://github.com/user-attachments/assets/75ea666c-ba81-4671-9936-cc75158c4fcb" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
