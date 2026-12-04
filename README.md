# Ex.06 Book Front Cover Page Design
## Date: 04-12-2009
## Reference no: 26014761

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:

<!DOCTYPE html>
<html>
<head>
    <title>Book Cover Design</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #e8e0d5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: Georgia, serif;
        }

        .book {
            width: 350px;
            height: 500px;
            background: linear-gradient(145deg, #102c3b, #1d5260);
            color: white;
            text-align: center;
            padding: 35px 25px;
            position: relative;
            box-shadow: 12px 12px 25px #777;
            border-left: 12px solid #b68b50;
        }

        .tagline {
            color: #e5c18b;
            font-size: 13px;
            letter-spacing: 3px;
            margin-top: 15px;
        }

        h1 {
            font-size: 42px;
            margin-top: 40px;
            letter-spacing: 3px;
            line-height: 1.2;
        }

        .subtitle {
            color: #e5c18b;
            margin-top: 15px;
            font-size: 16px;
            letter-spacing: 2px;
        }

        .image {
            margin-top: 25px;
        }

        .image img {
            width: 200px;
            height: 150px;
            object-fit: cover;
            border-radius: 5px;
            border: 3px solid #e5c18b;
        }

        .author {
            position: absolute;
            bottom: 30px;
            left: 0;
            width: 100%;
            font-size: 18px;
            letter-spacing: 3px;
            color: #f0d6a8;
        }

        .decoration {
            color: #e5c18b;
            font-size: 25px;
            margin-top: 15px;
        }
    </style>
</head>

<body>

    <div class="book">

        <p class="tagline">A JOURNEY BEYOND LIMITS</p>

        <h1>THE<br>POWER OF<br>DREAMS</h1>

        <p class="subtitle">Believe • Explore • Achieve</p>

        <div class="decoration">✦ ✧ ✦</div>

        <div class="image">
            <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e"
                 alt="Beautiful mountain landscape">
        </div>

        <p class="author">BY HEMA RAGINI</p>

    </div>

</body>
</html>



## OUTPUT:
<img width="705" height="751" alt="image" src="https://github.com/user-attachments/assets/f7d6596d-1f8a-409c-995f-fc8553f61417" />



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
