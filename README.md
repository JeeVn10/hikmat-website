<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Hikmat Lamsal | Structural Engineer Portfolio</title>
    <meta name="description"
        content="Portfolio of Hikmat—Structural Engineer skilled in structural analysis, AutoCAD, ETABS, and construction management." />
    <style>
        :root {
            --primary: #1e3d59;
            --secondary: #f5f9fc;
            --accent: #ff914d;
            --text: #2b2b2b;
            --muted: #6b7280;
            --card: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
            background: var(--secondary);
            color: var(--text);
            line-height: 1.6;
        }

        .container {
            max-width: 1080px;
            margin: 0 auto;
            padding: 18px 20px;
        }

        .topbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 44px;
            height: 44px;
            border-radius: 999px;
            overflow: hidden;
            background: #0f2a3d;
            display: grid;
            place-items: center;
            font-weight: 700;
            letter-spacing: .5px;
        }

        .avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .brand h1 {
            font-size: 1.25rem;
            font-weight: 700;
        }

        .brand p {
            font-size: .9rem;
            color: #e6edf3;
        }

        nav {
            display: flex;
            align-items: center;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 600;
            margin-left: 16px;
            padding: 8px 10px;
            border-radius: 10px;
            transition: transform .2s ease, background .2s ease;
        }

        nav a:hover {
            background: rgba(255, 255, 255, .12);
            transform: translateY(-1px);
        }

       
        .hamburger {
            display: none;
            flex-direction: column;
            justify-content: space-between;
            width: 24px;
            height: 18px;
            cursor: pointer;
        }

        .hamburger span {
            height: 3px;
            background: white;
            border-radius: 2px;
            transition: 0.3s;
        }

      
        .mobile-nav {
            display: none;
            flex-direction: column;
            background: var(--primary);
            position: absolute;
            top: 64px;
            right: 0;
            width: 200px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            border-radius: 0 0 8px 8px;
            overflow: hidden;
        }

        .mobile-nav a {
            padding: 12px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            margin: 0;
            color: white;
        }

        .hero {
            display: grid;
            gap: 14px;
            padding: 26px 20px 10px;
        }

        .hero h2 {
            font-size: clamp(1.4rem, 2.2vw + 1rem, 2rem);
            font-weight: 800;
        }

        .sub {
            color: #e6edf3;
            font-size: .95rem;
        }

        section {
            max-width: 1080px;
            margin: 18px auto;
            padding: 28px 20px;
            opacity: 0;
            transform: translateY(18px);
            transition: all .6s ease;
            scroll-margin-top: 100px;
        }

        section.show {
            opacity: 1;
            transform: translateY(0);
        }

        section h3 {
            display: inline-block;
            border-bottom: 3px solid var(--accent);
            padding-bottom: 6px;
            color: var(--primary);
            margin-bottom: 14px;
            font-size: clamp(1.1rem, 2vw + .6rem, 1.4rem);
        }

        .card {
            background: var(--card);
            border-radius: 16px;
            padding: 18px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, .06);
            transition: transform .25s ease, box-shadow .25s ease;
        }

        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 16px 40px rgba(0, 0, 0, .10);
        }

        .grid {
            display: grid;
            gap: 14px;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
        }

        .muted {
            color: var(--muted);
        }

        
        .pill {
            display: inline-block;
            margin: 6px 6px 0 0;
            padding: 8px 12px;
            background: #eef5fb;
            border-radius: 999px;
            font-size: .92rem;
            font-weight: 600;
            transition: transform .2s ease, box-shadow .2s ease;
            box-shadow: 0 2px 6px rgba(0, 0, 0, .06);
        }

        .pill:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(0, 0, 0, .12);
        }

        .timeline {
            border-left: 3px solid #e5e7eb;
            padding-left: 16px;
        }

        .tl-item {
            margin-bottom: 18px;
        }

        .tl-item h4 {
            margin-bottom: 4px;
        }

        .tl-item .when {
            font-size: .92rem;
            color: var(--muted);
        }

        
        footer {
            text-align: center;
            padding: 24px 20px;
            color: #fff;
            background: var(--primary);
            margin-top: 16px;
        }

        .links a {
            display: inline-block;
            margin-right: 8px;
            font-weight: 700;
            color: #fff;
            text-decoration: none;
            background: rgba(255, 255, 255, .12);
            padding: 10px 12px;
            border-radius: 12px;
            transition: background .2s ease, transform .2s ease;
            background-color: black;
            cursor: pointer;
        }

        .links a:hover {
            transform: scale(1.1);
        }

        .contact a {
            color: var(--primary);
            font-weight: 700;
            text-decoration: none;
        }

        .contact a:hover {
            text-decoration: underline;
        }

        @media (max-width: 768px) {
            nav {
                display: none;
            }

            .hamburger {
                display: flex;
            }
        }

        .topcontainernav {
            background: var(--primary);
            color: #fff;
            box-shadow: 0 6px 20px rgba(0, 0, 0, .15);
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
        }

        .hello {
            padding-bottom: 120px;
        }

        .justinfo {
            background-color: white;
            border-radius: 12px;
        }
    </style>
</head>

<body>
    <header>
        <div class="topcontainernav">
            <div class="container topbar">
                <div class="brand">

                    <div>
                        <h1>Hikmat Lamsal</h1>
                        <p>Structural Engineer</p>
                    </div>
                </div>
                <nav aria-label="Primary">
                    <a href="#about">About</a>
                    <a href="#skills">Skills</a>
                    <a href="#projects">Projects</a>
                    <a href="#experience">Experience</a>
                    <a href="#education">Education</a>
                    <a href="#contact">Contact</a>
                </nav>
                <div class="hamburger" id="hamburger">
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
            </div>
            <div class="mobile-nav" id="mobileNav">
                <a href="#about">About</a>
                <a href="#skills">Skills</a>
                <a href="#projects">Projects</a>
                <a href="#experience">Experience</a>
                <a href="#education">Education</a>
                <a href="#contact">Contact</a>
            </div>
        </div>
        <div class="hello"></div>

        <div style="text-align: center;" class="container hero justinfo">
            <h2 style="color: black;">Result-driven, creative, and inspired professional with proven expertise in project control engineering. Easily cooperate in a multinational and cross-cultural environment, cooperating with engineering, procurement, construction, and commissioning professionals. Consistently received positive feedback form the team members for excellent performance and superb coaching skills.</h2>
            <p class="sub" style="color: black;">I specialize in modern design methodologies, field investigation,
                documentation, and turning
                technical insights into practical solutions.</p>
            <div class="links" style="margin-top:8px;">
                
                <a href="https://www.linkedin.com/in/hikmat-lamsal-121721201/" target="_blank" rel="noopener">LinkedIn</a>
		<a href="https://github.com/jeevnverse" target="_blank" rel="noopener">GitHub</a>
                <a href="#contact">Hire Me</a>
            </div>
        </div>
    </header>

    <main>
     
        <section id="about" style="text-align: center;">
            <h3>About Me</h3>
            <div style="text-align: center;" class="card">
                
                <p>I hold a Bachelor’s degree in Civil Engineering and a Master’s degree in Structural Engineering. I am passionate about designing safe, efficient, and innovative structural systems, with a strong foundation in engineering principles and practical problem-solving.</p>
		<p><a href="C:\Users\HP\Downloads\hikmat lamsal.pdf" download class="pill"
                        style="text-align: center; background: var(--accent); color: white; text-decoration:none;">📄 Download CV</a></p>
            </div>
        </section>

    
        <section id="skills" style="text-align: center;">
            <h3>Skills</h3>
            <div class="card">
                <div class="grid">
                    <div>
                        <h4>Software</h4>
                        <p>
                            <span class="pill">AutoCAD</span>
                            <span class="pill">ETABS</span>
                            <span class="pill">CSi SAFE</span>
                            <span class="pill">Google Earth Engine</span>
                            <span class="pill">MS Office</span>
                            <span class="pill">Ram Connection</span>
                        </p>
                    </div>
                    <div>
                        <h4>Equipment</h4>
                        <p>
                            <span class="pill">Total Station</span>
                            <span class="pill">Theodolite</span>
                            <span class="pill">Auto-level Machine</span>
                            <span class="pill">Compass</span>
                        </p>
                    </div>
                    <div>
                        <h4>Core</h4>
                        <p>
                            <span class="pill">2D/3D Drawings</span>
                            <span class="pill">Construction Management</span>
                            <span class="pill">Procurement &amp; E-bidding</span>
                         </p>
                    </div>
                </div>
            </div>
        </section>

     
        <section id="TRAININGS & CERTIFICATIONS" style="text-align: center;">
            <h3>TRAININGS & CERTIFICATIONS</h3>
            <div class="card">
                <div class="grid"> 
                    <div>
                        <h4>AutoCAD & MS Office Package </h4>
                        <p class="muted">Krishna Computer Institute (6months)</p>
                        <h4>ETABS, SAFE & RAM Connections </h4>
                        <p class="muted">Nepal Institute of Engineering (2 months)</p>
                        <h4>Training of Trainers (TOT) on Earthquake Resilient Building Construction </h4>
                        <p class="muted">Habitat for Humanity Nepal (7 days)</p>
                    </div>
               </div>
            </div>
        </section>

        <section id=" Professional experience" style="text-align: center;">
            <h3>Professional Experience</h3>
            <div class="card timeline">
                <div class="tl-item">
                    <h4>Deputy Project Manager, Raman Construction Pvt. Ltd. (Bheri Babai Diversion Multipurpose Project, Surkhet)</h4>
                    <div class="when">August 30, 2021- Present</div>
                    <ul>
                        <li style="list-style-position: inside;">Tracking project schedule according to the plan.</li>
                        <li style="list-style-position: inside;">Preparation of construction schedules, detailed project reports, and weekly/monthly progress plans.</li>
                        <li style="list-style-position: inside;">Preparation of construction drawings, bar bending schedules, and detailed structural drawings.</li>
                        <li style="list-style-position: inside;">Conducting dam safety inspections, field reconnaissance, and condition assessments.</li>
                        <li style="list-style-position: inside;">Coordination with higher authorities regarding construction site progress.</li>
                        <li style="list-style-position: inside;">Management of construction materials and daily concreting works.</li>
                        <li style="list-style-position: inside;">Field tests, measurements, and data collection.</li>
                        <li style="list-style-position: inside;">Daily site visits, monitoring, and inspection of project activities.</li>
                        </ul>

<h4>Civil Engineer, ADB Detailed Design & Construction Supervision Consultant (ERMC Pvt. Ltd.)</h4>
<div class="when">April 2019 – August 30, 2019</div>
<ul>
    <li style="list-style-position: inside;">Monitoring and evaluation of reconstruction programs.</li>
    <li style="list-style-position: inside;">Preparation of ADB progress reports.</li>
    <li style="list-style-position: inside;">Assisting in planning, monitoring, and evaluation activities.</li>
    <li style="list-style-position: inside;">Supporting field technicians in design and construction works.</li>
</ul>

<h4>Resident Engineer, JICA Detailed Design and Construction Supervision Consultant</h4>
<div class="when">February 20, 2017 – December 31, 2019</div>
<ul>
    <li style="list-style-position: inside;">Infrastructure monitoring and evaluation of reconstruction programs.</li>
    <li style="list-style-position: inside;">Reporting and documentation for JICA.</li>
    <li style="list-style-position: inside;">Planning, monitoring, and evaluation of reconstruction projects.</li>
    <li style="list-style-position: inside;">Assisting field technicians and reviewing design drawings.</li>
    <li style="list-style-position: inside;">Monitoring longitudinal profiles and schematic drawings using AutoCAD.</li>
</ul>

<h4>Civil Engineer, ASF Nepal</h4>
<div class="when">August 1, 2016 – January 3, 2017</div>
<ul>
    <li style="list-style-position: inside;">Monitoring and evaluation of reconstruction program.</li>
    <li style="list-style-position: inside;">Reporting for NEAP, Kavre.</li>
    <li style="list-style-position: inside;">Conducting skilled and unskilled mason training.</li>
    <li style="list-style-position: inside;">Providing technical assistance to community members.</li>
    <li style="list-style-position: inside;">Preparation of longitudinal profiles and schematic drawings using AutoCAD</li>
    <li style="list-style-position: inside;">Construction of demo earthquake-resilient buildings during training.</li>
</ul>

<h4>Civil Engineer, Chandra Engineering Consultancy</h4>
<div class="when">August 1, 2014 – August 1, 2016</div>
<ul>
    <li style="list-style-position: inside;">Infrastructure planning, design, and implementation</li>
    <li style="list-style-position: inside;">Preparation of bank valuation reports.</li>
    <li style="list-style-position: inside;">Design and cost estimation of water supply schemes, irrigation systems, and school buildings.</li>
    <li style="list-style-position: inside;">Support to field technicians and NGOs for rural infrastructure projects.</li>
    </ul>

<h4>Infrastructure Development Officer, Rural Construction Nepal</h4>
<div class="when">November 1, 2015 – June 30, 2016</div>
<ul>
     <li style="list-style-position: inside;">Infrastructure planning, design, and implementation.</li>
     <li style="list-style-position: inside;">Preparation of bank valuation reports.</li>
     <li style="list-style-position: inside;">Design and cost estimation of water supply schemes, irrigation systems, and school buildings.</li>
     <li style="list-style-position: inside;">Support to field technicians and NGOs for rural infrastructure projects.</li>
</ul>

     <h4>Sub-Engineer, Food Security (Oxfam Nepal) </h4>  
     <div class="when">2009 – 2010</div> 
     <ul>
       <li style="list-style-position: inside;">Pre-feasibility and feasibility studies of water supply and sanitation projects.</li> 
       <li style="list-style-position: inside;">Formation of user committees.</li>
       <li style="list-style-position: inside;">Implementation of rural drinking water supply and sanitation projects.</li>
       <li style="list-style-position: inside;">Execution of multiple-use schemes (drinking water, irrigation, energy).</li>
       <li style="list-style-position: inside;">Implementation of plastic ponds, 3R technologies, solar water lifting, and ferrocement ponds.</li>
       <li style="list-style-position: inside;">Supporting community-led and school-led awareness programs, including Blue School Concept.</li>
     </ul>    
     </div>
     </div>       
</section>

      
        <section id="education" style="text-align: center;">
            <h3>Education</h3>
            <div class="card">
                <p><strong>Diploma in Civil Engineering</strong> — CTEVT, Kathmandu, Institute of Engineering</p>
                <p class="muted">2009</p>
                <p><strong>Bachelor in Civil Engineering</strong> — Jawaharlal Nehru Technological University </p>
                <p class="muted">2014</p>
                <p><strong>Master in Structural Engineering</strong> — SRM University, Tamil Nadu</p>
                <p class="muted">2021</p>
            </div>
        </section>

  
        <section id="contact" style="text-align: center;">
            <h3>Contact</h3>
            <div class="card contact">
                <p>Email: <a href="mailto:lamsalhikmat50@gmail.com ">lamsalhikmat50@gmail.com </a></p>
                <p>Phone: <a href="tel:+9779841955014">+977 9841955014</a></p>
                <h4 style="margin-top:20px;">Send a Message</h4>
                <form action="https://formspree.io/f/xwpqzwda" method="POST"
                    style="display:grid; gap:10px; margin-top:10px;">
                    <input type="text" name="name" placeholder="Your Name" required
                        style="padding:10px; border-radius:6px; border:1px solid #ccc;">
                    <input type="email" name="email" placeholder="Your Email" required
                        style="padding:10px; border-radius:6px; border:1px solid #ccc;">
                    <textarea name="message" rows="4" placeholder="Your Message" required
                        style="padding:10px; border-radius:6px; border:1px solid #ccc;"></textarea>
                    <button type="submit"
                        style="padding:10px; background:var(--primary); color:#fff; border:none; border-radius:6px; font-weight:600; cursor:pointer;">Send</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2025 Hikmat Lamsal</p>
        </div>
    </footer>

    <script>
       
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) entry.target.classList.add('show');
            });
        }, { threshold: 0.15 });
        document.querySelectorAll('section').forEach(sec => observer.observe(sec));

     
        const hamburger = document.getElementById('hamburger');
        const mobileNav = document.getElementById('mobileNav');
        hamburger.addEventListener('click', () => {
            mobileNav.style.display = mobileNav.style.display === 'flex' ? 'none' : 'flex';
        });
        mobileNav.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                mobileNav.style.display = 'none';
            });
        });
    </script>
</body>
</html>
