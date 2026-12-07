Ex08 CAMU Schedule using Bootstrap
Date:
AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

DESIGN STEPS:
Step 1:
Clone the repository from GitHub.

Step 2:
Create Django Admin project.

Step 3:
Create a New App under the Django Admin project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website in the LocalHost.

PROGRAM :
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap 5.3.3 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse" data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#home">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#timetable">Timetable</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#subjects">Subjects</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container my-4" id="home">

        <!-- Header -->
        <div class="bg-primary text-white text-center rounded p-4 mb-4">
            <h2 class="fw-bold">STUDENT SLOT TIME TABLE</h2>
            <p class="mb-0">Weekly Class Schedule</p>
        </div>

        <!-- Timetable -->
        <section id="timetable" class="mb-5">
            <h3 class="text-primary text-center fw-bold mb-3">
                Weekly Timetable
            </h3>

            <div class="card shadow-sm">
                <div class="card-body">
                    <div class="table-responsive">

                        <table class="table table-bordered table-striped table-hover text-center align-middle">

                            <thead class="table-primary">
                                <tr>
                                    <th>Day</th>
                                    <th>Slot 1</th>
                                    <th>Slot 2</th>
                                    <th>Slot 3</th>
                                    <th>Break</th>
                                    <th>Slot 4</th>
                                    <th>Slot 5</th>
                                </tr>
                            </thead>

                            <tbody>
                                <tr>
                                    <th>MONDAY</th>
                                    <td>Cryptography</td>
                                    <td>Web</td>
                                    <td>Mentor Meet</td>
                                    <td rowspan="6" class="table-warning fw-bold">
                                        L<br>U<br>N<br>C<br>H
                                    </td>
                                    <td>Free Class</td>
                                    <td>Free Class</td>
                                </tr>

                                <tr>
                                    <th>TUESDAY</th>
                                    <td>Cryptography</td>
                                    <td>Web</td>
                                    <td>Mentor Meet</td>
                                    <td>Web</td>
                                    <td>Introduction to Machine Learning</td>
                                </tr>

                                <tr>
                                    <th>WEDNESDAY</th>
                                    <td>Cryptography</td>
                                    <td>Reasoning Ability</td>
                                    <td>Mentor Meet</td>
                                    <td>Free Class</td>
                                    <td>Introduction to Machine Learning</td>
                                </tr>

                                <tr>
                                    <th>THURSDAY</th>
                                    <td>Cryptography</td>
                                    <td>Reasoning Ability</td>
                                    <td>Mentor Meet</td>
                                    <td>Introduction to Machine Learning</td>
                                    <td>Free Class</td>
                                </tr>

                                <tr>
                                    <th>FRIDAY</th>
                                    <td>Cryptography</td>
                                    <td>Free Class</td>
                                    <td>Mentor Meet</td>
                                    <td>Free Class</td>
                                    <td>Introduction to Machine Learning</td>
                                </tr>

                                <tr>
                                    <th>SATURDAY</th>
                                    <td>Web</td>
                                    <td>Reasoning Ability</td>
                                    <td>Mentor Meet</td>
                                    <td>Free Class</td>
                                    <td>Free Class</td>
                                </tr>
                            </tbody>

                        </table>

                    </div>
                </div>
            </div>
        </section>

        <!-- Subjects -->
        <section id="subjects" class="mb-4">
            <h3 class="text-primary text-center fw-bold mb-3">
                Subject Details
            </h3>

            <div class="card shadow-sm">
                <div class="card-body">
                    <ul class="list-group">
                        <li class="list-group-item">Cryptography</li>
                        <li class="list-group-item">Web</li>
                        <li class="list-group-item">Mentor Meet</li>
                        <li class="list-group-item">Reasoning Ability</li>
                        <li class="list-group-item">Introduction to Machine Learning</li>
                        <li class="list-group-item">Free Class</li>
                    </ul>
                </div>
            </div>
        </section>

    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center p-3">
        <p class="mb-0">CAMU Student Schedule</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```
## OUTPUT:

The CAMU weekly schedule is displayed successfully using Bootstrap.

![CAMU Schedule](Exp8.png)