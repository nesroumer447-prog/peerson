<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Personal Website | Nesro Umer Mama</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">
<style>
    /* --- General Reset & Utility Classes --- */
:root {
    --primary-color: #007BFF; /* A professional blue */
    --secondary-color: #6C757D; /* Gray/neutral */
    --accent-color: #28A745; /* Green for success/call-to-action */
    --text-color: #333;
    --light-bg: #F8F9FA;
    --dark-bg: #343A40;
    --max-width: 1100px;
    
    
    /* Custom Colors for headers/titles (from original inline styles) */
    --header-name-color: red;
    --header-email-label-color: orangered;
    --about-h2-color: brown;
    --about-skills-h3-color: red;
    --portfolio-h2-color: cyan;
    --skills-h2-color: lime;
    --info-science-h4-color: red;
    --soft-skills-h3-color: springgreen;
    --volunteer-h3-color: greenyellow;
    --education-h3-color: red;
    --contact-h2-color: red;
    --contact-link-color: beige;
    --footer-icon-color: red;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: var(--text-color);
    background-color: white;
}

.container {
    max-width: var(--max-width);
    margin: auto;
    padding: 0 20px;
}

section {
    padding: 80px 0;
}

h1, h2, h3, h4 {
    color: var(--dark-bg);
    margin-bottom: 20px;
}

h2 {
    text-align: center;
    font-size: 2.5em;
    margin-bottom: 40px;
    position: relative;
}

h2::after {
    content: '';
    display: block;
    width: 50px;
    height: 3px;
    background-color: var(--primary-color);
    margin: 10px auto 0;
    border-radius: 5px;
}

a {
    color: var(--primary-color);
    text-decoration: none;
    transition: color 0.3s;
}

a:hover {
    color: var(--accent-color);
}

/* --- Buttons --- */
.btn {
    display: inline-block;
    padding: 10px 25px;
    margin-top: 15px;
    border-radius: 5px;
    font-weight: bold;
    text-align: center;
    transition: background-color 0.3s, transform 0.2s;
    border: none;
    cursor: pointer;
}

.btn.primary {
    background-color: var(--primary-color);
    color: white;
}

.btn.primary:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
}

.btn.secondary {
    background-color: transparent;
    color: var(--primary-color);
    border: 2px solid var(--primary-color);
    padding: 8px 23px;
}

.btn.secondary:hover {
    background-color: var(--primary-color);
    color: white;
    transform: translateY(-2px);
}

.btn.small {
    padding: 5px 15px;
    font-size: 0.9em;
    margin-right: 10px;
}

.section-intro {
    text-align: center;
    max-width: 700px;
    margin: 0 auto 50px;
    font-size: 1.1em;
    color: var(--secondary-color);
}

/* --- Header/Navigation --- */
header {
    background: white;
    color: var(--dark-bg);
    padding: 15px 0;
    border-bottom: 1px solid #EAEAEA;
    position: sticky;
    top: 0;
    z-index: 1000;
}

header nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    
}

.logo a {
    font-size: 1.5em;
    font-weight: 700;
    color: var(--header-name-color); /* Custom color applied */
}

.logo img {
    width: 40px; 
    height: 40px; 
    border-radius: 50%; 
    vertical-align: middle; 
    margin-right: 10px;
}

.logo label {
    color: var(--header-email-label-color); /* Custom color applied */
}

.logo input[type="Email"] {
    border: none; 
    background: none; 
    font-size: 1em; 
    vertical-align: middle; 
    color: var(--text-color);
}

.nav-links {
    list-style: none;
    display: flex;
}

.nav-links li {
    margin-left: 25px;
}

.nav-links a {
    color: var(--text-color);
    font-weight: 500;
    padding: 5px 0;
    position: relative;
}

.nav-links a:hover {
    color: var(--primary-color);
}

.nav-links a::after {
    content: '';
    position: absolute;
    left: 0;
    bottom: 0;
    width: 0;
    height: 2px;
    background-color: var(--primary-color);
    transition: width 0.3s;
}

.nav-links a:hover::after {
    width: 100%;
}

/* --- Hero Section --- */
#hero {
    background-color: var(--light-bg);
    padding: 100px 0;
    text-align: left;
}

.hero-content {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
}

.hero-text {
    max-width: 60%;
}

#hero h1 {
    font-size: 3.5em;
    margin-bottom: 15px;
    color: var(--accent-color); /* Custom color applied */
}

#hero p {
    font-size: 1.3em;
    margin-bottom: 30px;
    color: var(--secondary-color);
}

.cta-buttons a {
    margin-right: 15px;
}

.hero-image {
    max-width: 300px;
    height: 300px;
    border-radius: 50%;
    overflow: hidden;
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
    display: flex;
    justify-content: center;
    align-items: center;
}

.hero-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* --- About Section --- */
#about {
    background-color: white;
}

#about h2 {
    color: var(--about-h2-color); /* Custom color applied */
}

.about-content {
    display: flex;
    gap: 50px;
    align-items: flex-start;
}

.about-text {
    flex: 2;
}

.about-text p {
    margin-bottom: 15px;
}

.about-skills {
    flex: 1;
    background: var(--light-bg);
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.about-skills h3 {
    border-bottom: 2px solid var(--primary-color);
    padding-bottom: 10px;
    margin-bottom: 20px;
    color: var(--about-skills-h3-color); /* Custom color applied */
}

.about-skills ul {
    list-style: none;
}

.about-skills li {
    margin-bottom: 10px;
    font-size: 1.05em;
}

.about-skills li i {
    color: var(--accent-color);
    margin-right: 10px;
}

/* --- Portfolio Section --- */
#portfolio {
    background-color: var(--light-bg);
}

#portfolio h2 {
    color: var(--portfolio-h2-color); /* Custom color applied */
}

.project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.project-card {
    background: white;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
    overflow: hidden;
    transition: transform 0.3s, box-shadow 0.3s;
}

.project-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
}

.project-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.project-info {
    padding: 25px;
}

.project-info h3 {
    margin-top: 0;
    font-size: 1.4em;
    border-bottom: 1px solid #eee;
    padding-bottom: 10px;
}

/* Custom colors for project titles */
.project-card.project-1 .project-info h3 {
    color: deeppink;
}
.project-card.project-2 .project-info h3 {
    color: darkmagenta;
}
.project-card.project-3 .project-info h3 {
    color: var(--primary-color);
}


.project-info p {
    font-size: 0.95em;
    color: var(--secondary-color);
    margin: 15px 0;
}

.tags {
    margin-bottom: 20px;
}

.tags span {
    display: inline-block;
    background-color: #E6F0FF;
    color: var(--primary-color);
    padding: 5px 10px;
    border-radius: 5px;
    font-size: 0.8em;
    margin: 0 5px 5px 0;
    font-weight: 500;
}

.project-links a {
    text-transform: uppercase;
}

/* --- Skills & Experience Section --- */
#skills-experience {
    background-color: white;
}

#skills-experience h2 {
    color: var(--skills-h2-color); /* Custom color applied */
}

.skills-experience-grid {
    display: grid;
    grid-template-columns: 1.5fr 1fr;
    gap: 60px;
}

.skills-section {
    padding: 20px;
    border-right: 1px solid #ccc;
}

.skills-section h3 {
    color: var(--primary-color);
    margin-bottom: 25px;
    padding-bottom: 10px;
    border-bottom: 3px solid var(--primary-color);
    display: inline-block;
}
/* Custom colors for sub-headers in Skills */
.soft-skills-header { 
    color: var(--soft-skills-h3-color);
    border-bottom-color: var(--soft-skills-h3-color);
}

.skill-category h4 {
    font-size: 1.3em;
    color: var(--dark-bg);
    margin-top: 20px;
    margin-bottom: 10px;
}

.skill-category .info-science-header { 
    color: var(--info-science-h4-color);
}

.skills-section ul {
    list-style: none;
    display: flex;
    flex-wrap: wrap;
    padding-left: 0;
}

.skills-section li {
    width: 48%; /* Two columns */
    margin-bottom: 15px;
    font-size: 1em;
}

.skills-section li i {
    color: var(--accent-color);
    margin-right: 8px;
}

.experience-section {
    padding: 20px;
}

.experience-section h3 {
    color: var(--primary-color);
    margin-bottom: 25px;
    padding-bottom: 10px;
    border-bottom: 3px solid var(--primary-color);
    display: inline-block;
}

/* Custom colors for Experience/Education headers */
.volunteer-header { 
    color: var(--volunteer-h3-color);
    border-bottom-color: var(--volunteer-h3-color);
}
.education-header { 
    color: var(--education-h3-color);
    border-bottom-color: var(--education-h3-color);
}


.experience-item {
    border-left: 3px solid var(--secondary-color);
    padding-left: 20px;
    margin-bottom: 30px;
}

.experience-item h4 {
    font-size: 1.25em;
    margin-bottom: 5px;
}

.experience-item h5 {
    font-size: 1em;
    color: var(--secondary-color);
    margin-bottom: 5px;
}

.experience-item .dates {
    font-size: 0.9em;
    color: var(--secondary-color);
    font-style: italic;
    margin-bottom: 10px;
}

.experience-item ul {
    list-style: disc;
    margin-left: 20px;
}

/* --- Contact Section --- */
#contact {
    background-color: var(--dark-bg);
    color: white;
    text-align: center;
}

#contact h2, #contact p {
    color: white;
}

#contact h2 {
    color: var(--contact-h2-color); /* Custom color applied */
}

#contact a {
    color: var(--contact-link-color); /* Custom color applied */
}

#contact a:hover {
    color: var(--accent-color);
}

.contact-info {
    max-width: 600px;
    margin: 0 auto;
    font-size: 1.2em;
}

.contact-info p {
    margin-bottom: 20px;
}

.contact-info i {
    margin-right: 10px;
    color: var(--primary-color);
}

.social-links a {
    font-size: 2em;
    margin: 0 15px;
    transition: color 0.3s;
}

.social-links a:hover {
    color: var(--primary-color);
}

.cta-message {
    margin-top: 30px !important;
    font-style: italic;
    font-weight: 300;
}


/* --- Footer Section --- */
footer {
    background: var(--dark-bg);
    color: white;
    padding: 20px 0;
    text-align: center;
    border-top: 1px solid #495057;
}

footer .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

footer p {
    margin: 0;
}

.footer-social-links a {
    color: var(--footer-icon-color); /* Custom color applied */
    font-size: 1.2em;
    margin-left: 15px;
}

.footer-social-links a:hover {
    color: var(--primary-color);
}


/* --- Responsive Design --- */
@media (max-width: 900px) {
    .skills-experience-grid {
        grid-template-columns: 1fr;
        gap: 40px;
    }
    
    .skills-section {
        border-right: none;
        border-bottom: 1px solid #ccc;
        padding-bottom: 30px;
    }

    .skills-section li {
        width: 100%; /* Single column on smaller screens */
    }

    .about-content {
        flex-direction: column;
    }
    
    .about-skills {
        margin-top: 30px;
    }

    .hero-content {
        flex-direction: column;
        text-align: center;
    }

    .hero-text {
        max-width: 100%;
    }
    
    .cta-buttons {
        margin-bottom: 30px;
    }
    
    .hero-image {
        max-width: 250px;
        height: 250px;
    }
    
    #hero h1 {
        font-size: 2.5em;
    }
}

@media (max-width: 600px) {
    .nav-links {
        display: none; /* Hide nav links on very small screens for simplicity */
    }
    
    header nav {
        justify-content: center;
    }

    section {
        padding: 60px 0;
    }
h2 {
        font-size: 2em;
    }

    .project-grid {
        grid-template-columns: 1fr;
    }

    footer .container {
        flex-direction: column;
    }
    
    footer p {
        margin-bottom: 10px;
    }
}
</style>
</head>
<body>

    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <img src="./image.png" alt="Nesro Umer Mama Logo">
                    <a href="#hero">Nesro Umer Mama</a><br>
                    <label>Email</label>
                    <input type="Email" value="nesroumer447@gmail.com" readonly><br>
                </div>
                <ul class="nav-links">
                    <li><a href="#about">About</a></li>
                    <li><a href="#portfolio">Portfolio</a></li>
                    <li><a href="#skills-experience">Skills & Experience</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>My name is Nesro Umer Mama.</h1>
                    <p>A 3rd-year Information Science student at Madda Walabu University passionate about leveraging technology and data to solve real-world problems and create impactful solutions.</p>
                    <div class="cta-buttons">
                        <a href="#about" class="btn primary">Learn More About Me</a>
                        <a href="#portfolio" class="btn secondary">Explore My Work</a>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="./nesro.png" alt="Nesro Umer Mama">
                </div>
            </div>
        </div>
    </section>

    <section id="about">
        <div class="container">
            <h2>About Nesro Umer Mama</h2>
            <div class="about-content">
                <div class="about-text">
                    <p>Hello! I'm Nesro Umer Mama, a 3rd-year Information Science student at Madda Walabu University (MWU) in Robe City. My academic journey is driven by a keen interest in data management, system analysis, and user experience design.</p>
                    <p>My studies at MWU have equipped me with a strong foundation in database systems, web technologies, and network fundamentals. I am passionate about designing efficient information systems and analyzing data for actionable insights. I am particularly interested in the intersection of information systems and community development, always eager to apply my knowledge to practical projects. My approach is analytical, user-focused, and problem-solving, always striving for clarity and impact.</p>
                    <a href="/Nesro_Umer_Mama_Resume.pdf" class="btn primary" download>Download My Resume</a>
                </div>
                <div class="about-skills">
                    <h3>Key Skills</h3>
                    <ul>
                        <li><i class="fas fa-check-circle"></i> Database Management (SQL, MySQL, NoSQL)</li>
                        <li><i class="fas fa-check-circle"></i> Web Technologies (HTML, CSS, JavaScript)</li>
                        <li><i class="fas fa-check-circle"></i> System Analysis & Design</li>
                        <li><i class="fas fa-check-circle"></i> Data Organization & Retrieval</li>
                        <li><i class="fas fa-check-circle"></i> Basic Networking</li>
                        <li><i class="fas fa-check-circle"></i> Problem-Solving</li>
                        <li><i class="fas fa-check-circle"></i> Artificial Intelligence (AI) Basics</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="portfolio">
        <div class="container">
            <h2>My Projects</h2>
            <p class="section-intro">A selection of academic and personal projects that demonstrate my skills in Information Science and my commitment to practical application.</p>
            <div class="project-grid">
                
                <div class="project-card project-1">
                    <img src="./image.png" alt="E-commerce Platform development">
                    <div class="project-info">
                        <h3>E-commerce Platform Development</h3>
                        <p>Designed and partially implemented an E-commerce site, focusing on System Analysis to model user requirements and the transaction process. Implemented a foundational Database Management system for product catalog, inventory, and order handling, ensuring data integrity and security.</p>
                        <div class="tags">
                            <span>E-commerce</span>
                            <span>Web Development</span>
                            <span>Database Integration</span>
                            <span>HTML/CSS/JS</span>
                            <span>PHP </span>
                            <span>System Analysis</span>
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/nesroumer/ecommerce-project" class="btn small primary" target="_blank">View Details</a>
                        </div>
                    </div>
                </div>
                
                <div class="project-card project-2">
                    <img src="./joshua-aragon-BMnhuwFYr7w-unsplash.jpg" alt="Personal Portfolio Website">
                    <div class="project-info">
                        <h3>Personal Portfolio Website</h3>
                        <p>Developed this responsive portfolio from scratch. The core focus was on Information Architecture (IA) and User Experience (UX) to present professional data clearly, logically, and aesthetically to potential employers.</p>
                        <div class="tags">
                            <span>Web Development</span>
                            <span>HTML</span>
                            <span>CSS</span>
                            <span>JavaScript</span>
                            <span>Responsive Design</span>
                            <span>Information Architecture</span>
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/nesroumer/my-portfolio-code" class="btn small primary" target="_blank">View Code</a>
                        </div>
                    </div>
                </div>
                
                <div class="project-card project-3">
                    <img src="./Gemini_Generated_Image_37b3r237b3r237b3.png" alt="simple task management web application">
                    <div class="project-info">
                        <h3>Simple Task Management Web Application</h3>
                        <p>Created a web tool focused on Human-Computer Interaction (HCI) for efficient task organization. The application demonstrates mastery of fundamental CRUD (Create, Read, Update, Delete) operations and client-side Data Persistence concepts.</p>
                        <div class="tags">
                            <span>Web Application</span>
                            <span>Task Management</span>
                            <span>HTML/CSS/JS</span>
                            <span>Data Persistence</span>     
                        </div>
                        <div class="project-links">
                            <a href="https://github.com/nesroumer/simple-task-manager" class="btn small primary" target="_blank">View Demo</a>
                        </div>
                    </div>
                </div>
                
            </div>
        </div>
    </section>

    <section id="skills-experience">
        <div class="container">
            <h2>My Skills & Background</h2>
            <div class="skills-experience-grid">
                
                <div class="skills-section">
                    <h3 class="tech-skills-header">Technical Skills</h3>
                    <div class="skill-category">
                        <h4>Software/Tools</h4>
                        <ul>
                            <li><i class="fas fa-code"></i> Microsoft Office Suite (Word, Excel, PowerPoint)</li>
                            <li><i class="fas fa-database"></i> SQL Databases (e.g., MySQL, PostgreSQL - basics)</li>
                            <li><i class="fas fa-globe"></i> Web Technologies (HTML, CSS, basic JavaScript)</li>
                            <li><i class="fas fa-project-diagram"></i> System Modeling Tools (e.g., UML - basics)</li>
                        </ul>
                    </div>
                    <div class="skill-category">
                        <h4 class="info-science-header">Information Science Concepts</h4>
                        <ul>
                            <li><i class="fas fa-chart-bar"></i> Data Analysis Fundamentals</li>
                            <li><i class="fas fa-search"></i> Information Retrieval</li>
                            <li><i class="fas fa-network-wired"></i> Network Basics</li>
                            <li><i class="fas fa-laptop-code"></i> Web Development Coding</li>
                            <li><i class="fas fa-shield-alt"></i> Information Security Principles</li>
                            <li><i class="fas fa-pencil-alt"></i> Technical Documentation & Report Writing</li>
                        </ul>
                    </div>
                    <h3 class="soft-skills-header">Soft Skills</h3>
                    <ul>
                        <li><i class="fas fa-lightbulb"></i> Problem-Solving</li>
                        <li><i class="fas fa-comments"></i> Effective Communication</li>
                        <li><i class="fas fa-users"></i> Teamwork & Collaboration</li>
                        <li><i class="fas fa-sync-alt"></i> Adaptability & Learning Agility</li>
                        <li><i class="fas fa-brain"></i> Critical Thinking</li>
                        <li><i class="fas fa-tasks"></i> Project Coordination</li>
                    </ul>
                </div>

                <div class="experience-section">
                    <h3 class="volunteer-header">Volunteer Experience</h3>
                    <div class="experience-item">
                        <h4>Information technology Support & Digital Literacy Volunteer</h4>
                        <h5>Community Resource Center, Robe City</h5>
                        <p class="dates">Sept 2023 – Present</p>
                        <ul>
                            <li>Assisted with basic computer troubleshooting and network setup for community members.</li>
                            <li>Helped organize and digitize local information resources for public access.</li>
                            <li>Provided basic guidance on digital literacy, leveraging knowledge in system and web fundamentals.</li>
                        </ul>
                    </div> 

                    <h3 class="education-header">Education</h3>
                    <div class="experience-item">
                        <h4>B.S in Information Science</h4>
                        <h5>Madda Walabu University (MWU), Robe City</h5>
                        <p class="dates">2021 – Present (Expected Graduation: 2025)</p>
                        <p>Relevant Coursework: Database Systems, Data Structures, Web Programming, System Analysis & Design, Networking Fundamentals, Information Security, Research Methods in IS.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact">
        <div class="container">
            <h2>Connect with Nesro Umer Mama</h2>
            <p class="section-intro">Based in Robe City, Ethiopia. Whether you have a project idea, a collaboration opportunity, or just want to connect, I'd love to hear from you.</p>
            <div class="contact-info">
                <p>
                    <i class="fas fa-envelope"></i> Email: <a href="mailto:nesroumer447@gmail.com">nesroumer447@gmail.com</a><br>
                    <i class="fas fa-phone"></i> tel: <a href="tel:0919373327">0919373327</a> 
                </p>
                
                <div class="social-links">
                    <a href="https://linkedin.com/in/nesroumer" target="_blank" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
                    <a href="https://github.com/nesroumer" target="_blank" aria-label="GitHub"><i class="fab fa-github"></i></a>
                    <a href="https://twitter.com/nesroumer" target="_blank" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
                    <a href="https://facebook.com/nesroumer" target="_blank" aria-label="Facebook"><i class="fab fa-facebook"></i></a>
                    <a href="https://instagram.com/nesroumer" target="_blank" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
                    <a href="https://t.me/nesroumer" target="_blank" aria-label="Telegram"><i class="fab fa-telegram"></i></a>
                </div>
                <p class="cta-message">Let's discuss how I can contribute to your next success!</p>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; <span id="current-year"></span> @Nesro Umer Mama. Built with HTML, CSS, and JavaScript.</p>
            <div class="footer-social-links">
                <a href="https://linkedin.com/in/nesroumer" target="_blank" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
                <a href="https://github.com/nesroumer" target="_blank" aria-label="GitHub"><i class="fab fa-github"></i></a>
                <a href="https://twitter.com/nesroumer" target="_blank" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
                <a href="https://facebook.com/nesroumer" target="_blank" aria-label="Facebook"><i class="fab fa-facebook"></i></a>
                <a href="https://instagram.com/nesroumer" target="_blank" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
                <a href="https://t.me/nesroumer" target="_blank" aria-label="Telegram"><i class="fab fa-telegram"></i></a>
            </div>
        </div>
    </footer> 
    
    <script>
        // Update the current year in the footer automatically
        document.getElementById('current-year').textContent = new Date().getFullYear();
    </script>
</body>
</html>
