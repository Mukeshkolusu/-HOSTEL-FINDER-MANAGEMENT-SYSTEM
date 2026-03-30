# -HOSTEL-FINDER-MANAGEMENT-SYSTEM
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Narsimha Boy's Hostel</title>
    <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Poppins:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }
        body {
            background-color: #b8e9f6;
            color: #333;
            text-align: center;
            animation: fadeIn 1s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 50px;
            background-color: transparent;
        }
        .navbar a {
            text-decoration: none;
            color: #333;
            font-size: 18px;
            margin: 0 15px;
            font-weight: 500;
            transition: color 0.3s;
        }
        .navbar a:hover {
            color: #ff6600;
        }

        .slideshow-container {
            max-width: 900px;
            position: relative;
            margin: 30px auto;
        }
        .slide {
            display: none;
            animation: fade 1s;
        }
        @keyframes fade {
            from { opacity: 0.4; } 
            to { opacity: 1; }
        }
        .slide img {
            width: 100%;
            max-height: 300px; /* Changed to make image smaller */
            object-fit: cover;
            border-radius: 10px;
        }

        .hostel-container {
            max-width: 900px;
            background: white;
            padding: 30px;
            margin: 20px auto;
            border-radius: 10px;
            box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.1);
            text-align: left;
            animation: fadeIn 1s ease-in-out;
        }

        .details h2 {
            font-size: 30px;
            font-family: 'Bebas Neue', sans-serif;
            color: #005a87;
            text-align: center;
        }
        .details p {
            font-size: 16px;
            margin: 10px 0;
        }

        .highlight {
            font-weight: bold;
            color: #005a87;
        }

        .back-btn {
            display: inline-block;
            margin: 20px;
            padding: 12px 20px;
            background: #ff6600;
            color: white;
            font-size: 18px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            text-decoration: none;
            text-transform: uppercase;
            transition: all 0.3s;
        }
        .back-btn:hover {
            background: #e65c00;
            transform: scale(1.05);
        }
    </style>
</head>
<body>
    <div class="navbar">
        <div><strong>Hostel Finder</strong></div>
        <div>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="explore.html">Explore More</a>
            <a href="contact.html">Contact</a>
        </div>
    </div>

    <div class="slideshow-container">
        <div class="slide"><img src="lak1.jpg" alt="Hostel Room 1"></div>
        <div class="slide"><img src="lak2.jpg" alt="Hostel Room 2"></div>
        <div class="slide"><img src="lak3.jpg" alt="Hostel Room 3"></div>
        <div class="slide"><img src="lak4.jpg" alt="Hostel Room 4"></div>
    </div>
    
    <div class="hostel-container">
        <div class="details">
            <h2>Narasimha Boy's Hostel</h2>
            <p><span class="highlight">Location:</span> Opposite to vignan university</p>
            <p><span class="highlight">Rooms Available:</span> Single, Double, and Triple Sharing</p>
            <p><span class="highlight">Rent:</span> 6000rs per month (Includes Wi-Fi, Utilities)</p>
            <p><span class="highlight">Amenities:</span> Free Wi-Fi, 24/7 Security, Study Lounge, Laundry</p>
            <p><span class="highlight">Nearby Places:</span> University (10 mins walk), Supermarket, Cafes</p>
            <p><span class="highlight">Contact:</span> +91 </p>
        </div>
    </div>
    
    <a href="bboyshostels.html" class="back-btn">← Back to Hostels</a>

    <script>
        let slideIndex = 0;
        function showSlides() {
            let slides = document.querySelectorAll(".slide");
            slides.forEach(slide => slide.style.display = "none");
            slideIndex++;
            if (slideIndex > slides.length) { slideIndex = 1; }
            slides[slideIndex - 1].style.display = "block";
            setTimeout(showSlides, 3000);
        }
        showSlides();
    </script>
</body>
</html>
