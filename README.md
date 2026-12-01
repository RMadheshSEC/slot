# Ex03 Time Table
## Date:01/12/2026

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
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Weekly Timetable</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background: #f4f6f8; margin: 0; padding: 20px; }
        .header { display: flex; flex-direction: column; align-items: center; margin-bottom: 25px; }
        .header img { width: 420px; max-width: 90%; height: auto; margin-bottom: 15px; }
        .header h1 { margin: 0; font-size: 30px; color: #1a2a44; }
        .header p { margin: 6px 0 0; color: #555; font-size: 17px; }
        table { border-collapse: collapse; width: 98%; margin: 0 auto; table-layout: fixed; background: white; }
        th, td { border: 1px solid #999; padding: 14px 6px; font-size: 14px; }
        th { background: #1a2a44; color: white; }
        td.day { background: #e8eef5; font-weight: bold; width: 90px; }
        td.sub { background: #62abcb; color: white; font-weight: bold; }
        td.lunch { background: #f9e79f; font-weight: bold; letter-spacing: 3px; }
    </style>
</head>
<body>

    <div class="header">
        <img src="logo.png" alt="College Logo" width="540" height="100">
        <h1>WEEKLY TIMETABLE</h1>
        <p>2026-2027 | ODD SEMESTER</p>
    </div>

    <table>
        <tr>
            <th>Day / Time</th>
            <th>8 - 9</th>
            <th>9 - 10</th>
            <th>10 - 11</th>
            <th>11 - 12</th>
            <th>12 - 1</th>
            <th>1 - 2</th>
            <th>2 - 3</th>
            <th>3 - 4</th>
            <th>4 - 5</th>
        </tr>

        <tr>
            <td class="day">Monday</td>
            <td class="sub" colspan="2">Python Programming</td>
            <td class="sub" colspan="2">Fundamentals of Web Application Development</td>
            <td class="lunch" rowspan="6">LUNCH</td>
            <td></td><td></td>
            <td class="sub" colspan="2">Engineering Design and Modelling</td>
        </tr>

        <tr>
            <td class="day">Tuesday</td>
            <td class="sub" colspan="2">Python Programming</td>
            <td class="sub" colspan="2">Computer Architecture</td>
            <td class="sub" colspan="2">Digital Electronics</td>
            <td class="sub" colspan="2">Engineering Design and Modelling</td>
        </tr>

        <tr>
            <td class="day">Wednesday</td>
            <td class="sub" colspan="2">Python Programming</td>
            <td></td><td></td>
            <td class="sub" colspan="2">Mentor Meeting</td>
            <td></td><td></td>
        </tr>

        <tr>
            <td class="day">Thursday</td>
            <td class="sub" colspan="2">Computer Architecture</td>
            <td class="sub" colspan="2">Statistics and Numerical Methods</td>
            <td></td><td></td>
            <td class="sub" colspan="2">Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td class="day">Friday</td>
            <td class="sub" colspan="2">Statistics and Numerical Methods</td>
            <td></td><td></td>
            <td></td><td></td><td></td><td></td>
        </tr>

        <tr>
            <td class="day">Saturday</td>
            <td></td><td></td><td></td><td></td>
            <td class="sub" colspan="2">Digital Electronics</td>
            <td class="sub" colspan="2">Fundamentals of Web Application Development</td>
        </tr>
    </table>

</body>
</html>
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-01 203252.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
