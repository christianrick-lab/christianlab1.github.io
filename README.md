# christianlab1.github.io
bionote
htmlCopy code[data-radix-scroll-area-viewport]{scrollbar-width:none;-ms-overflow-style:none;-webkit-overflow-scrolling:touch;}[data-radix-scroll-area-viewport]::-webkit-scrollbar{display:none}<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Christian Ricck P. Pahitti</title>
    <style>
        /* General Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            color: white;
            margin: 0;
            padding: 0;
        }

        /* Background Style */
        .background {
            background-image: url('nebula002.jpg');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* Card Container */
        .card {
            background: rgba(0, 0, 0, 0.7);
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            width: 90%;
            max-width: 600px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.6);
        }

        /* Profile Picture */
        .profile-picture {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 3px solid #fff;
            margin-bottom: 15px;
            object-fit: cover;
        }

        /* Title */
        .title {
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 10px;
        }

        /* Subtitle */
        .subtitle {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: #d3d3d3;
        }

        /* Content */
        .content {
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        /* Back Button */
        .back-button {
            text-decoration: none;
            color: white;
            background: #0078FF;
            padding: 10px 20px;
            border-radius: 6px;
            font-size: 1rem;
            font-weight: bold;
            box-shadow: 0 4px 10px rgba(0, 120, 255, 0.3);
            transition: all 0.3s ease;
        }

        .back-button:hover {
            background: #005FCC;
            box-shadow: 0 6px 15px rgba(0, 120, 255, 0.5);
        }
    </style>
</head>
<body>
    <div class="background">
        <div class="card">
            <img src="christian.jpg" alt="Christian Ricck P. Pahitti" class="profile-picture">
            <h1 class="title">Christian Ricck P. Pahitti</h1>
            <p class="subtitle">Criminology Student & Sports Enthusiast</p>
            <p class="content">
                Hello! I'm Christian Ricck P. Pahitti, a criminology student with a passion for solving mysteries 
                and understanding the science behind crimes. Outside of my studies, I enjoy playing volleyball, swimming, 
                and indulging in online games. I recently completed the first year of my Master's degree in Criminology 
                at the University of the Cordilleras. This August, I will begin my second year, specializing in trajectory reconstruction.
            </p>
            <a href="index.html" class="back-button">Back to Homepage</a>
        </div>
    </div>
</body>
</html>Explanation of Features:

Background Image:

The nebula image (nebula002.jpg) stretches across the entire screen, giving a visually appealing cosmic feel.



Profile Picture:

Your image (christian.jpg) is included at the top of the card, styled as a circular profile picture.



Modern Card Design:

Content is placed inside a semi-transparent, rounded card with a shadow for a sleek and modern look.
The card is centered and responsive, making it look great on desktops and mobile devices.



Back Button:

A modern button links back to index.html (your homepage).
It includes hover effects to enhance interactivity.



Responsive Design:

Works well on various screen sizes, ensuring the layout adjusts for mobile, tablet, and desktop views.
