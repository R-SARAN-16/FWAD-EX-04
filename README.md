# EX-04 Slot Time Table using CSS and HTML

## AIM:

To write a html webpage page to display your slot timetable.

## ALGORITHM:

### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

### STEP 4
Add rows using table row tag.

### STEP 5
Add your course schedule using table tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weekly Class Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f3f5fa;
            margin: 0;
            padding: 25px;
            color: #263247;
        }

        .container {
            max-width: 1200px;
            margin: auto;
        }

        header {
            background: #243b64;
            color: white;
            text-align: center;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 25px;
        }

        header h1 {
            margin: 0 0 8px;
        }

        header p {
            margin: 0;
            color: #dce5f5;
        }

        h2 {
            color: #243b64;
            margin-top: 30px;
        }

        .table-container {
            overflow-x: auto;
            background: white;
            padding: 12px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #00000010;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 750px;
        }

        th, td {
            border: 1px solid #dce2ec;
            padding: 15px 10px;
            text-align: center;
        }

        th {
            background: #304d7c;
            color: white;
        }

        td:first-child {
            background: #e9eef8;
            font-weight: bold;
            white-space: nowrap;
        }

        .subject {
            display: block;
            font-weight: bold;
            color: #243b64;
            margin-bottom: 5px;
        }

        .details {
            font-size: 12px;
            color: #68758b;
        }

        .empty {
            color: #b4bdca;
        }

        .course-table th {
            background: #304d7c;
        }

        .course-table td {
            text-align: left;
        }

        footer {
            text-align: center;
            margin-top: 30px;
            color: #778399;
            font-size: 13px;
        }

        @media (max-width: 600px) {
            body {
                padding: 10px;
            }

            header {
                padding: 20px 10px;
            }

            header h1 {
                font-size: 22px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <header>
        <h1>WEEKLY CLASS TIMETABLE</h1>
        <p>Academic Schedule | Monday – Saturday</p>
    </header>

    <h2>Weekly Schedule</h2>

    <div class="table-container">
        <table>
            <tr>
                <th>TIME</th>
                <th>MONDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>

            <tr>
                <td>8:00 – 9:30</td>

                <td>
                    <span class="subject">Web App Programming</span>
                    <span class="details">19AI414 | 5VI-1 | Xavier Retin</span>
                </td>

                <td class="empty">—</td>
                <td class="empty">—</td>

                <td>
                    <span class="subject">Web App Programming</span>
                    <span class="details">19AI414 | 5VI-1 | Xavier Retin</span>
                </td>

                <td>
                    <span class="subject">Mathematics</span>
                    <span class="details">19MA220 | 5WI-1 | Ramesh Kumar M</span>
                </td>

                <td>
                    <span class="subject">Mathematics</span>
                    <span class="details">19MA220 | 5WI-1 | Ramesh Kumar M</span>
                </td>
            </tr>

            <tr>
                <td>9:45 – 11:15</td>

                <td>
                    <span class="subject">Mathematics</span>
                    <span class="details">19MA220 | 5WI-1 | Ramesh Kumar M</span>
                </td>

                <td>
                    <span class="subject">Python Programming</span>
                    <span class="details">19AI301 | 5PI-2 | Kavityarasu K</span>
                </td>

                <td class="empty">—</td>

                <td>
                    <span class="subject">Python Programming</span>
                    <span class="details">19AI301 | 5PI-2 | Kavityarasu K</span>
                </td>

                <td>
                    <span class="subject">Python Programming</span>
                    <span class="details">19AI301 | 5PI-2 | Kavityarasu K</span>
                </td>

                <td>
                    <span class="subject">Communicative English</span>
                    <span class="details">19EN101 | 2DI-1 | Glint John MS</span>
                </td>
            </tr>

            <tr>
                <td>1:15 – 2:45</td>

                <td class="empty">—</td>

                <td>
                    <span class="subject">Basic Electrical & Electronics</span>
                    <span class="details">19EE305 | 4X2-13 | Hari U</span>
                </td>

                <td class="empty">—</td>

                <td>
                    <span class="subject">Communicative English</span>
                    <span class="details">19EN101 | 2DI-1 | Glint John MS</span>
                </td>

                <td class="empty">—</td>
                <td class="empty">—</td>
            </tr>

            <tr>
                <td>3:00 – 4:30</td>

                <td>
                    <span class="subject">Digital Electronics</span>
                    <span class="details">19EE404 | 6AI-1 | Ferminus Raj</span>
                </td>

                <td>
                    <span class="subject">Web App Programming</span>
                    <span class="details">19AI414 | 5VI-1 | Xavier Retin</span>
                </td>

                <td>
                    <span class="subject">Career Development Skills</span>
                    <span class="details">19EY708 | 4U5-1 | Nimisha John</span>
                </td>

                <td class="empty">—</td>

                <td>
                    <span class="subject">Digital Electronics</span>
                    <span class="details">19EE404 | 6AI-1 | Ferminus Raj</span>
                </td>

                <td class="empty">—</td>
            </tr>
        </table>
    </div>

    <h2>Course Information</h2>

    <div class="table-container">
        <table class="course-table">
            <tr>
                <th>Course Code</th>
                <th>Course Name</th>
                <th>Faculty</th>
                <th>Section</th>
            </tr>

            <tr>
                <td>19AI414</td>
                <td>Fundamentals of Web App Programming</td>
                <td>Xavier Retin</td>
                <td>5VI-1</td>
            </tr>

            <tr>
                <td>19AI301</td>
                <td>Python Programming</td>
                <td>Kavityarasu K</td>
                <td>5PI-2</td>
            </tr>

            <tr>
                <td>19MA220</td>
                <td>Mathematics for AI</td>
                <td>Ramesh Kumar M</td>
                <td>5WI-1</td>
            </tr>

            <tr>
                <td>19EN101</td>
                <td>Communicative English</td>
                <td>Glint John MS</td>
                <td>2DI-1</td>
            </tr>

            <tr>
                <td>19EY708</td>
                <td>Career Development Skills</td>
                <td>Nimisha John</td>
                <td>4U5-1</td>
            </tr>

            <tr>
                <td>19EE404</td>
                <td>Digital Electronics</td>
                <td>Ferminus Raj</td>
                <td>6AI-1</td>
            </tr>

            <tr>
                <td>19EE305</td>
                <td>Basic Electrical, Electronics & Measurement Engineering</td>
                <td>Hari U</td>
                <td>4X2-13</td>
            </tr>
        </table>
    </div>

    <footer>
        <p>Weekly Academic Timetable</p>
    </footer>

</div>

</body>
</html>
```
## OUTPUT:
<img width="1370" height="815" alt="image" src="https://github.com/user-attachments/assets/8d7026b7-c1d8-4436-9f89-4bd471632984" />
<img width="1392" height="610" alt="image" src="https://github.com/user-attachments/assets/4d84a538-1acc-48aa-810a-ef17d3d77c2f" />

## RESULT:

The program for creating slot timetable using basic HTML tags is executed successfully.


