# Ex03 Time Table
## Date:02-12-2026
## REGNO:26015234

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: "Times New Roman", serif;
            background-color: white;
            text-align: center;
            margin: 20px;
        }

        .logo {
            width: 330px;
            height: 65px;
            object-fit: contain;
            margin-top: 5px;
        }

        h4 {
            font-size: 13px;
            margin-top: 20px;
            margin-bottom: 12px;
        }

        table {
            border-collapse: collapse;
            margin: 20px auto;
        }

        .timetable {
            width: 75%;
            background-color: #00bfd3;
            border: 2px solid gray;
        }

        .timetable th {
            background-color: yellow;
        }

        .timetable th,
        .timetable td {
            border: 1px solid #777;
            padding: 9px;
            font-size: 11px;
            font-weight: bold;
        }

        .timetable td:first-child {
            background-color: yellow;
            width: 16%;
        }

        .lunch {
            letter-spacing: 3px;
        }

        .subjects {
            width: 65%;
            margin-top: 25px;
        }

        .subjects th,
        .subjects td {
            border: 1px solid #999;
            padding: 5px;
            text-align: left;
            font-size: 11px;
        }

        .subjects th {
            background-color: #eeeeee;
            text-align: center;
        }
    </style>
</head>

<body>

    <!-- College Logo -->
    <center>
        <img src="/static/logo.png" height="100" width="540"
    </center>

    <h4>
        SLOT TIME TABLE - AISHWARYA N (26015234)
    </h4>

    <!-- Main Timetable -->
    <table class="timetable">

        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <td>8:00-9:29</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>CALCULUS</td>
            <td>PYTHON</td>
            <td>PYTHON</td>
            <td>CALCULUS</td>
        </tr>

        <tr>
            <td>9:45-11:14</td>
            <td>FWAD</td>
            <td>GERMAN</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>BEEE</td>
        </tr>

        <tr>
            <td>11:30-12:59</td>
            <td colspan="6">MENTOR MEET</td>
        </tr>

        <tr>
            <td>1:15-2:44</td>
            <td>FREE SLOT</td>
            <td>SOFTWARE ENGINEERING</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
            <td>SOFTWARE ENGINEERING</td>
            <td>GERMAN</td>
        </tr>

        <tr>
            <td>3:00-4:29</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
        </tr>

    </table>

    <!-- Subject Details -->
    <table class="subjects">

        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (FWAD)</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19GE626</td>
            <td>German Basic (GERMAN)</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19MA201/td>
            <td>Calculus and Matrix Algebra(CALCULUS)</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19EE305</td>
            <td>BASIC ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING(PYTHON)</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19CS408</td>
            <td>SOFTWARE ENGINEERING</td>
        </tr>

        <tr>
            <td>7.</td>
            <td>19AI302</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>

    </table>

</body>
</html>
```

## OUTPUT

![alt text](<Screenshot 2026-12-02 160810.png>)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.