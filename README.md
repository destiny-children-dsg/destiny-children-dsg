<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Destiny Children DSG</title>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700&family=Poppins:wght@600&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Nunito', sans-serif; }
        body { line-height: 1.6; color: #333; background-color: #f9f9f9; }
        a { text-decoration: none; color: inherit; }

        header { background-color: #28A745; color: white; padding: 15px 0; position: sticky; top: 0; z-index: 100; }
        .container { width: 90%; max-width: 1200px; margin: auto; }
        nav { display: flex; justify-content: space-between; align-items: center; }
        nav ul { display: flex; list-style: none; }
        nav li { margin-left: 20px; }
        nav a { color: white; font-weight: bold; transition: 0.3s; }
        nav a:hover { opacity: 0.8; }

        .hero { background: url('https://source.unsplash.com/1600x600/?children,school') no-repeat center center/cover; color: white; height: 600px; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; }
        .hero h1 { font-family: 'Poppins', sans-serif; font-size: 3rem; margin-bottom: 20px; }
        .hero p { font-size: 1.2rem; margin-bottom: 30px; }
        .btn { background-color: white; color: #28A745; padding: 12px 30px; border-radius: 25px; font-weight: bold; transition: 0.3s; }
        .btn:hover { opacity: 0.8; }

        section { padding: 60px 0; }
        h2 { text-align: center; font-family: 'Poppins', sans-serif; margin-bottom: 40px; color: #28A745; }
        #about p { margin-bottom: 20px; }
        #about ul { list-style-type: disc; margin-left: 40px; }
        #about ul li { margin-bottom: 10px; }
        #about h3 { margin-top: 20px; color: #28A745; }

        .programs { display: flex; flex-wrap: wrap; justify-content: space-around; gap: 20px; }
        .program-card { background-color: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); padding: 20px; width: 300px; text-align: center; }
        .program-card img { width: 100%; border-radius: 10px; margin-bottom: 15px; }

        .events { display: flex; flex-wrap: wrap; justify-content: space-around; gap: 20px; }
        .event-card { background-color: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); padding: 20px; width: 300px; }
        .event-card img { width: 100%; border-radius: 10px; margin-bottom: 15px; }

        .gallery { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; }
        .gallery img { width: 250px; height: 150px; object-fit: cover; border-radius: 10px; transition: 0.3s; cursor: pointer; }
        .gallery img:hover { transform: scale(1.05); }

        .blog { display: flex; flex-wrap: wrap; gap: 20px; justify-content: space-around; }
        .blog-card { background-color: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); width: 300px; padding: 20px; }
        .blog-card img { width: 100%; border-radius: 10px; margin-bottom: 15px; }

        .account { max-width: 400px; margin: auto; background-color: white; padding: 30px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .account h3 { text-align: center; margin-bottom: 20px; color: #28A745; }
        .account input { width: 100%; padding: 10px; margin-bottom: 15px; border-radius: 5px; border: 1px solid #ccc; }
        .account button { width: 100%; padding: 12px; border: none; border-radius: 25px; background-color: #28A745; color: white; font-weight: bold; cursor: pointer; transition: 0.3s; }
        .account button:hover { opacity: 0.9; }

        .contact form { max-width: 600px; margin: auto; display: flex; flex-direction: column; gap: 15px; }
        .contact input, .contact textarea { padding: 12px; border-radius: 5px; border: 1px solid #ccc; }
        .contact button { width: 150px; align-self: center; padding: 12px; border: none; border-radius: 25px; background-color: #28A745; color: white; font-weight: bold; cursor: pointer; transition: 0.3s; }
        .contact button:hover { opacity: 0.9; }

        footer { background-color: #28A745; color: white; text-align: center; padding: 20px 0; }

        @media (max-width: 768px) {
            .programs, .events, .blog { flex-direction: column; align-items: center; }
            nav ul { flex-direction: column; }
            nav li { margin: 10px 0; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <h1>Destiny Children DSG</h1>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#programs">Programs</a></li>
                    <li><a href="#donate">Donate</a></li>
                    <li><a href="#events">Events</a></li>
                    <li><a href="#gallery">Gallery</a></li>
                    <li><a href="#blog">Blog</a></li>
                    <li><a href="#account">Account</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero -->
    <section class="hero" id="home">
        <h1>Empowering Children, Preventing GBV</h1>
        <p>Destiny Children DSG leads community-based GBV prevention and support for children, youth, and caregivers.</p>
        <div style="display:flex; gap:15px; justify-content:center; flex-wrap:wrap;">
            <a href="https://www.example.com/mpesa-donation" class="btn">Donate via Mpesa</a>
            <a href="https://www.paypal.com/donate?hosted_button_id=YOURBUTTONID" target="_blank" class="btn">Donate via PayPal</a>
        </div>
    </section>

    <!-- About Us -->
    <section id="about">
        <h2>About Us</h2>
        <div class="container">
            <p>
                <strong>Destiny Children DSG Charity</strong> is a community-based organization located in Likoni, Mombasa County. 
                The organization leads GBV prevention and response interventions for children, adolescents, youth, and caregivers, 
                guided by a Clinical Officer serving as the GBV Coordinator.
            </p>

            <h3>Mission</h3>
            <p>To defend, protect, and advance the rights, wellbeing, and empowerment of girls through advocacy, education, safeguarding, protection services, and community-driven interventions aimed at ending all forms of violence, discrimination, and exploitation against girls.</p>

            <h3>Vision</h3>
            <p>A society where every girl is safe, empowered, educated, protected, and able to realize her full potential free from violence, abuse, and inequality.</p>

            <h3>Core Activities</h3>
            <ul>
                <li>School and community GBV sessions</li>
                <li>Film-based SRH dialogues</li>
                <li>Safe spaces for psychosocial support</li>
                <li>Clinical referral pathways for survivors</li>
                <li>Parental engagement sessions</li>
                <li>Partnerships with Health and Planet CBO</li>
            </ul>
        </div>
    </section>

    <!-- Programs/Activities -->
    <section id="programs">
        <h2>Our Programs & Activities</h2>
        <div class="programs container">
            <div class="program-card">
                <img src="https://source.unsplash.com/300x200/?school,children" alt="Program 1">
                <h3>School & Community GBV Sessions</h3>
                <p>Educating children and caregivers about GBV prevention and response strategies.</p>
            </div>
            <div class="program-card">
                <img src="https://source.unsplash.com/300x200/?film,dialogue" alt="Program 2">
                <h3>Film-based SRH Dialogues</h3>
                <p>Using films to spark discussions on sexual and reproductive health among youth.</p>
            </div>
            <div class="program-card">
                <img src="https://source.unsplash.com/300x200/?psychosocial,support" alt="Program 3">
                <h3>Safe Spaces & Psychosocial Support</h3>
                <p>Providing secure environments for children and youth to heal and express themselves.</p>
            </div>
        </div>
    </section>

    <!-- Donate Section -->
    <section id="donate">
        <h2>Support Our Work</h2>
        <div class="container" style="text-align:center;">
            <p>Your contribution helps us empower children and prevent GBV in the community.</p>
            <div style="display:flex; gap:15px; justify-content:center; flex-wrap:wrap;">
                <a href="https://www.example.com/mpesa-donation" class="btn">Donate via Mpesa</a>
                <a href="https://www.paypal.com/donate?hosted_button_id=YOURBUTTONID" target="_blank" class="btn">Donate via PayPal</a>
            </div>
        </div>
    </section>

    <!-- Events -->
    <section id="events">
        <h2>Upcoming Events</h2>
        <div class="events container">
            <div class="event-card">
                <img src="https://source.unsplash.com/300x200/?community,event" alt="Event 1">
                <h3>Annual Fundraiser</h3>
                <p>Join us in supporting children through GBV awareness and health programs.</p>
            </div>
            <div class="event-card">
                <img src="https://source.unsplash.com/300x200/?workshop,children" alt="Event 2">
                <h3>Health Workshop</h3>
                <p>Workshops for parents and children on nutrition, hygiene, and wellness.</p>
            </div>
        </div>
    </section>

    <!-- Gallery -->
    <section id="gallery">
        <h2>Gallery</h2>
        <div class="gallery container">
            <img src="https://source.unsplash.com/250x150/?children,learning" alt="Gallery 1">
            <img src="https://source.unsplash.com/250x150/?children,playing" alt="Gallery 2">
            <img src="https://source.unsplash.com/250x150/?children,reading" alt="Gallery 3">
            <img src="https://source.unsplash.com/250x150/?children,smiling" alt="Gallery 4">
        </div>
    </section>

    <!-- Blog -->
    <section id="blog">
        <h2>Latest News</h2>
        <div class="blog container">
            <div class="blog-card">
                <img src="https://source.unsplash.com/300x200/?education,news" alt="Blog 1">
                <h3>Back to School Program</h3>
                <p>We successfully provided school supplies to over 200 children this year.</p>
            </div>
            <div class="blog-card">
                <img src="https://source.unsplash.com/300x200/?community,news" alt="Blog 2">
                <h3>Community Health Drive</h3>
                <p>Our health drive reached over 500 children and parents in the community.</p>
            </div>
        </div>
    </section>

    <!-- Account -->
    <section id="account">
        <h2>Member Account</h2>
        <div class="account">
            <h3>Login</h3>
            <input type="email" placeholder="Email">
            <input type="password" placeholder="Password">
            <button>Login</button>
            <p style="text-align:center; margin-top:10px;">Don't have an account? <a href="#">Register</a></p>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2>Contact Us</h2>
        <div class="contact container">
            <form>
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <textarea placeholder="Your Message" rows="5" required></textarea>
                <button type="submit">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 Destiny Children DSG. All rights reserved.</p>
    </footer>

</body>
</html>
