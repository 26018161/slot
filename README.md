# Ex03 Time Table
## Date:25/11/2026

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
    <title>Saveetha Engineering College Timetable</title>
</head>

<body>
     <p align="center"><b>SLOT TIME TABLE - YUVARAJ K (26018161)</b></p>
    
    <table border="1" align="center" bgcolor="sky blue">
        <tr>
            <th bgcolor="yellow">Time and Days</th>
            <th bgcolor="yellow">8:00-9:30</th>
            <th bgcolor="yellow">9:45-11:15</th>
            <th bgcolor="yellow">11:30-12:15</th>
            <th bgcolor="yellow">12:15-1:00</th>
            <th bgcolor="yellow">1:15-2:45</th>
            <th bgcolor="yellow">3:00-4:30</th>
        </tr>

        <tr>
            <th bgcolor="yellow">Monday</th>
            <td align="center">CDS</td>
            <td align="center">FWAD</td>
            <td align="center">-</td>
            <td align="center">Mentor Meet</td>
            <td align="center">-</td>
            <td align="center">CA</td>
        </tr>

        <tr>
            <th bgcolor="yellow">Tuesday</th>
            <td align="center">-</td>
            <td align="center">Python</td>
            <td align="center">-</td>
            <td align="center">Mentor Meet</td>
            <td align="center">FWAD</td>
            <td align="center">-</td>
        </tr>

        <tr>
            <th bgcolor="yellow">Wednesday</th>
            <td align="center">FWAD</td>
            <td align="center">-</td>
            <td align="center">-</td>
            <td align="center">Mentor Meet</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>

        <tr>
            <th bgcolor="yellow">Thursday</th>
            <td align="center">Calculus</td>
            <td align="center">Python</td>
            <td align="center">-</td>
            <td align="center">Mentor Meet</td>
            <td align="center">-</td>
            <td align="center">CA</td>
        </tr>

        <tr>
            <th bgcolor="yellow">Friday</th>
            <td align="center">Software</td>
            <td align="center">-</td>
            <td align="center">-</td>
            <td align="center">Mentor Meet</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>

        <tr>
            <th bgcolor="yellow">Saturday</th>
            <td align="center">Software</td>
            <td align="center">Python</td>
            <td align="center">-</td>
            <td align="center">-</td>
            <td align="center">Calculus</td>
            <td align="center">-</td>
        </tr>
    </table>

    <br>

    <table border="1" align="center">
        <tr>
            <th bgcolor="yellow">S.NO</th>
            <th bgcolor="yellow">Subject Code</th>
            <th bgcolor="yellow">Subject Name</th>
        </tr>

        <tr>
            <th bgcolor="yellow">1</th>
            <td>19EY708</td>
            <td>Career Development Skills (CDS)</td>
        </tr>

        <tr>
            <th bgcolor="yellow">2</th>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <th bgcolor="yellow">3</th>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <th bgcolor="yellow">4</th>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>

        <tr>
            <th bgcolor="yellow">5</th>
            <td>19CS408</td>
            <td>Software Engineering</td>
        </tr>

        <tr>
            <th bgcolor="yellow">6</th>
            <td>19CS305</td>
            <td>Computer Architecture (CA)</td>
        </tr>
    </table>

</body>
</html>
```



## OUTPUT
<img width="938" height="537" alt="image" src="https://github.com/user-attachments/assets/887daf79-a2ef-4a5a-9c19-cf00e61953f6" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
