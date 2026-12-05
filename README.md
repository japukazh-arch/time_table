# EX04 - Time Table
# Date: 05/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
    <head>
        <title>SLOT TIMETABLE</title>
        <style>
            table {
                margin-left: auto;
                margin-right: auto;
                margin-bottom: 20px;
            }
        </style>
    </head>

    <body bgcolor="pink">
        <img src="logo (2).png">
        <h1 align="center">SLOT TIME TABLE - PUKAZH GNANA VAENDHAR J (26019545)</h1>

        <table bgcolor="orange" border="3" cellspacing="10" cell padding="5" >
            <tr bgcolor="purple">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr>
                <th bgcolor="purple">8.00-9.30</th>
                <td>FWAD</td>
                <td>FWAD</td>
                <td>FCC</td>
                <td>FREE SLOT</td>
                <td>DE</td>
                <td>PYT</td>
            </tr>
            <tr>
                <th bgcolor="purple">9.45-11.15</th>
                <td>FCC</td>
                <td>PYT</td>
                <td>FREE SLOT</td>
                <td>PYT</td>
                <td>FREE SLOT</td>
                <td>EDM</td>
            </tr>
            <tr>
                <th bgcolor="purple">11.30-1.00</th>
                <td colspan="6" align="center">L U N C H</td>
            </tr>
            <tr>
                <th bgcolor="purple">1.15-2.45</th>
                <td>FREE SLOT</td>
                <td>DE</td>
                <td>FREE SLOT</td>
                <td>CDS</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
            </tr>
            <tr>
                <th bgcolor="purple">3.00-4.30</th>
                <td>CA</td>
                <td>EDM</td>
                <td>CA</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
            </tr>
        </table>

        <br>

        <table bgcolor="red" border="3" cellspacing="10" cell padding="5">
            <tr bgcolor="blue">
                <th>S.No</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <td>1</td>
                <td>19AI301</td>
                <td>Python Programming (PYT)</td>
            </tr>
            <tr>
                <td>2</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling (EDM)</td>
            </tr>
            <tr>
                <td>3</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <td>4</td>
                <td>19CS305</td>
                <td>Computer Architecture (CA)</td>
            </tr>
            <tr>
                <td>5</td>
                <td>19CS547</td>
                <td>Fundamentals of Cryptocurrency (FCC)</td>
            </tr>
            <tr>
                <td>6</td>
                <td>19EE404</td>
                <td>Digital Electronics (DE)</td>
            </tr>
            <tr>
                <td>7</td>
                <td>19EY708</td>
                <td>Career Development Skills (CDS)</td>
            </tr>
        </table>
    </body>
</html>
```
# OUTPUT

<img width="1920" height="1080" alt="Screenshot (61)" src="https://github.com/user-attachments/assets/cbeb8e78-26a7-4055-a5f3-210f9b20e7d6" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
