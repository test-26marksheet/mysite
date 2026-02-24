
<html>
<head> 
<title>Result Query</title>
    <meta name="viewport" content="width=device-width, initial-scale=0.8, user-scalable=no">
<style>
body {
    font-family: Arial;
    background-color: #f4f4f4;
    text-align: left;
}

.container {
    width: 120%;
    max-width: 700px;
    margin: auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
}

h2 {
    text-align: center;
    color: green;
}
    
h3 {
    text-align: center;
    color: green;
}
    
select, input {
    width: 100%;
    padding: 10px;
    margin: px 0;
    border-radius: 5px;
    border: 1px solid #ccc;
}

button {
    width: 100%;
    padding: 12px;
    background: green;
    color: white;
    border: none;
    border-radius: 0px;
    font-size: 16px;
}

table {
    width: 130%;
    font-weight: 200;
    margin-top: 20px;
    border-collapse: collapse;
}

td {
    border: 1px solid #ddd;
    padding: 8px;
    height: 20px;
    font-size: 15px;
}
</style>
</head>

<body>

<div>
    <h2>Gurudayal Government College,Kishoreganj</h2>
    <h2>Result Query</h2>

    <label>Group:</label>
    <select>
        <option>Science</option>
        <option>Commerce</option>
        <option>Arts</option>
    </select>

    <label>Class Roll:</label>
    <select>
        <option>1202425010255</option>
    </select>

    
    <button>Search</button>

    <h3 style="color:green;">Summary</h3>

    <table>
        <tr><td>Roll Number</td><td>1202425010255</td></tr>
        <tr><td>Student Name</td><td>SIFATH TABASSUM</td></tr>
        <tr><td>Total Marks</td><td>984</td></tr>
        <tr><td>GPA</td><td>4.43</td></tr>
        <tr><td>Garde</td><td>A</td></tr>
        <tr><td>Rank</td><td>36</td></tr>
        <tr><td>Comment</td><td>Passed</td></tr>
    </table>

</div>
<head>
<meta charset="UTF-8">
<title>Subject Wise Mark Sheet</title>

<style>
body {
    font-family: Arial, sans-serif;
}

h2 {
    text-align: center;
    color: green;
}

table {
    width: 130%;
    font-weight: 100;
    border-collapse: collapse;
    margin-top: 20px;
}

.marks-table th {
    background-color: #0b6b0b;
    color: white;
    padding: 10px;
    font-size: 16px;
}

.marks-table td {
    font-size: 15px;
    text-align: center;
    border: 1px solid #ccc;
    padding: 0;
    height: 40px;       /* taller boxes */
    min-width: 90px;    /* wider boxes */
}

.subject {
    text-align: center;
    padding-left: 10px;
    font-size: 18px;
}

input {
    text-align: center;
    width: 100%;
    height: 100%;
    border: none;              /* 🔥 remove thick border */
    outline: none;             /* remove blue focus outline */
    background: transparent;   /* match table background */
    padding-left: 8px;         /* small left spacing */
    box-sizing: border-box;
    font-size: 17px;
}
}
</style>

</head>
<body>

<h2>Subject Wise Mark Sheet</h2>

<table class="marks-table">
    <tr>
        <th>Subject</th>
        <th>1st Paper MCQ</th>
        <th>1st Paper CQ</th>
        <th>1st Paper Practical</th>
        <th>2nd Paper MCQ</th>
        <th>2nd Paper CQ</th>
        <th>2nd Paper Practical</th>
        <th>Total</th>
        <th>GP</th>
        <th>Grade</th>
    </tr>

    <!-- Bangla -->
    <tr>
        <td class="subject">Bangla</td>
        <td>24</td>
        <td>49</td>
        <td>-</td>
        <td>-</td>
        <td>73</td>
        <td>-</td>
        <td>146</td>
        <td>4.0</td>
        <td>A</td>
    </tr>

    <!-- English -->
    <tr>
        <td class="subject">English</td>
        <td>-</td>
        <td>71</td>
        <td>-</td>
        <td>-</td>
        <td>67</td>
        <td>-</td>
        <td>138</td>
        <td>3.5</td>
        <td>A-</td>
    </tr>
    <tr>
        <td class="subject">ICT</td>
        <td>19</td>
        <td>42</td>
        <td>20</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
        <td>81</td>
        <td>5.0</td>
        <td>A+</td>
    </tr>
    <!-- Physics -->
    <tr>
        <td class="subject">Physics</td>
        <td>21</td>
        <td>39</td>
        <td>18</td>
        <td>22</td>
        <td>31</td>
        <td>17</td>
        <td>148</td>
        <td>4.0</td>
        <td>A</td>
    </tr>

    <!-- Chemistry -->
    <tr>
        <td class="subject">Chemistry</td>
        <td>20</td>
        <td>44</td>
        <td>18</td>
        <td>22</td>
        <td>40</td>
        <td>19</td>
        <td>163</td>
        <td>5.0</td>
        <td>A+</td>
    </tr>

    <!-- Biology -->
    <tr>
        <td class="subject">Biology</td>
        <td>22</td>
        <td>42</td>
        <td>20</td>
        <td>23</td>
        <td>39</td>
        <td>20</td>
        <td>166</td>
        <td>5.0</td>
        <td>A+</td>
    </tr>

    <!-- Higher Math -->
    <tr>
        <td class="subject">Higher Math</td>
        <td>19</td>
        <td>35</td>
        <td>18</td>
        <td>20</td>
        <td>32</td>
        <td>18</td>
        <td>142</td>
        <td>4.0</td>
        <td>A</td>
    </tr>

</table>

</body>
</html>
