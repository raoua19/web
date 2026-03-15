<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Web Dev Lab1</title>

    <style>
        body {
            font-family: "Times New Roman", serif;
            margin: 40px;
        }

        h1 {
            text-align: center;
            font-size: 40px;
        }

        /* Style1 */
        .style1 {
            text-align: center;
            color: red;
            font-size: 24px;
            text-decoration: underline;
            font-weight: bold;
        }

        .container {
            display: flex;
            justify-content: space-between;
            margin-top: 40px;
        }

        .left {
            width: 50%;
        }

        /* Style2 */
        .style2 {
            color: green;
            font-weight: bold;
            font-size: 18px;
        }

        /* Style3 */
        .style3 {
            color: black;
            font-size: 18px;
        }

        /* Style4 */
        .style4 img {
            width: 400px;
            height: auto;
            border: 2px solid black;
        }
    </style>
</head>

<body>

    <h1>Welcome to my Web Site</h1>

    <p class="style1">Web Development (Lab1)</p>

    <div class="container">

        <div class="left">
            <p><span class="style2">Full name:</span> <span class="style3">Ali ben Ali</span></p>
            <p><span class="style2">Age:</span> <span class="style3">20 years old</span></p>
            <p><span class="style2">Class:</span> <span class="style3">2nd LMD computer Science</span></p>
            <p><span class="style2">University:</span> <span class="style3">University of EL OUED</span></p>
        </div>

        <div class="style4">
            <img src="https://upload.wikimedia.org/wikipedia/commons/7/70/Trulli_Alberobello.jpg">
        </div>

    </div>

</body>
</html>
