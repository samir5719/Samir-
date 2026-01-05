<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Researcher Portfolio | Department of Sociology</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }

        .hero-gradient {
            background: linear-gradient(135deg, #0f172a 0%, #1e40af 100%);
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }

        .section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }

        .section-title::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            width: 50px;
            height: 3px;
            background: #2563eb;
        }

        /* Image styling to ensure the uploaded photo looks professional */
        .profile-img-container {
            position: relative;
            width: 280px;
            height: 350px;
        }

        .profile-img-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 1.5rem;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }
    </style>
</head>
<body class="bg-gray-50 text-slate-900">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass-card">
        <div class="max-w-6xl mx-auto px-6 h-20 flex items-center justify-between">
            <div class="text-xl font-bold tracking-tight text-blue-700 uppercase">Sociology Researcher</div>
            <div class="hidden md:flex space-x-8 text-sm font-semibold uppercase tracking-wider">
                <a href="#home" class="hover:text-blue-600 transition">Home</a>
                <a href="#about" class="hover:text-blue-600 transition">About</a>
                <a href="#interests" class="hover:text-blue-600 transition">Research</a>
                <a href="#projects" class="hover:text-blue-600 transition">Projects</a>
                <a href="#contact" class="hover:text-blue-600 transition">Contact</a>
            </div>
            <div class="md:hidden">
                <button id="menu-btn" class="text-2xl"><i class="fas fa-bars"></i></button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero-gradient min-h-screen flex items-center pt-20">
        <div class="max-w-6xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
            <div class="text-white order-2 md:order-1">
                <span class="bg-blue-600/30 text-blue-200 px-4 py-1 rounded-full text-xs font-bold uppercase tracking-widest">Undergraduate Student</span>
                <h1 class="text-5xl md:text-6xl font-extrabold mt-6 leading-tight">Exploring the Dynamics of Society</h1>
                <p class="text-lg text-slate-300 mt-6 mb-10 max-w-lg leading-relaxed">
                    Dedicated Sociology Freshman focused on qualitative research, urban social structures, and digital equity in developing nations.
                </p>
                <div class="flex flex-wrap gap-4">
                    <a href="#projects" class="bg-blue-600 text-white px-8 py-4 rounded-lg font-bold hover:bg-blue-700 transition shadow-lg shadow-blue-900/20">View My Work</a>
                    <a href="#contact" class="bg-white/10 backdrop-blur-md text-white border border-white/20 px-8 py-4 rounded-lg font-bold hover:bg-white/20 transition">Get In Touch</a>
                </div>
            </div>
            <div class="order-1 md:order-2 flex justify-center">
                <div class="profile-img-container">
                    <div class="absolute inset-0 bg-blue-500 rounded-3xl rotate-3 opacity-20 -z-10"></div>
                    <!-- Your uploaded photo integrated here -->
                    <img src="3994.png" alt="Profile Photo" onerror="this.src='https://via.placeholder.com/280x350?text=Profile+Photo'">
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 bg-white px-6">
        <div class="max-w-4xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold section-title">About Me</h2>
            </div>
            <div class="grid md:grid-cols-3 gap-10 items-start">
                <div class="md:col-span-2 space-y-6 text-slate-600 leading-relaxed text-lg">
                    <p>
                        I am currently an Honors 1st Year student in the Department of Sociology. My fascination with social patterns, cultural shifts, and human behavior drives my academic journey.
                    </p>
                    <p>
                        My goal is to leverage data-driven insights and ethnographic research to understand systemic challenges and contribute to social policy improvements.
                    </p>
                </div>
                <div class="space-y-4">
                    <div class="p-6 bg-slate-50 border border-slate-100 rounded-xl">
                        <h4 class="font-bold text-slate-900 mb-2">Education</h4>
                        <p class="text-sm text-slate-500">BSS (Honors) in Sociology<br>Expected Graduation: 2028</p>
                    </div>
                    <div class="p-6 bg-slate-50 border border-slate-100 rounded-xl">
                        <h4 class="font-bold text-slate-900 mb-2">Methodologies</h4>
                        <p class="text-sm text-slate-500">Qualitative Analysis, Case Studies, Social Survey Design</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Research Interests -->
    <section id="interests" class="py-24 bg-slate-50 px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold section-title">Research Interests</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition">
                    <div class="w-14 h-14 bg-blue-50 text-blue-600 rounded-2xl flex items-center justify-center mb-8 text-xl">
                        <i class="fas fa-landmark"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Urban Sociology</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Studying the impact of rapid urbanization on low-income communities and migratory patterns.</p>
                </div>
                <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition">
                    <div class="w-14 h-14 bg-emerald-50 text-emerald-600 rounded-2xl flex items-center justify-center mb-8 text-xl">
                        <i class="fas fa-wifi"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Digital Sociology</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Analyzing how technology shapes social interactions and the implications of the digital divide.</p>
                </div>
                <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition">
                    <div class="w-14 h-14 bg-amber-50 text-amber-600 rounded-2xl flex items-center justify-center mb-8 text-xl">
                        <i class="fas fa-venus-mars"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Gender Studies</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Investigating evolving gender roles within traditional and modern family structures.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="py-24 bg-white px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold section-title">Academic Projects</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
                <div class="group bg-white rounded-3xl border border-slate-200 overflow-hidden flex flex-col md:flex-row shadow-sm">
                    <div class="md:w-2/5 bg-slate-100 flex items-center justify-center p-8">
                        <i class="fas fa-file-invoice text-slate-300 text-6xl group-hover:text-blue-200 transition"></i>
                    </div>
                    <div class="p-8 md:w-3/5">
                        <div class="text-xs font-bold text-blue-600 uppercase mb-3">Term Paper</div>
                        <h3 class="text-2xl font-bold mb-4">The Rural-Digital Gap</h3>
                        <p class="text-slate-500 text-sm mb-6 leading-relaxed">A study on the accessibility of online education for rural students.</p>
                        <a href="#" class="inline-flex items-center text-slate-900 font-bold text-sm hover:text-blue-600">View Details <i class="fas fa-chevron-right ml-2 text-[10px]"></i></a>
                    </div>
                </div>
                <div class="group bg-white rounded-3xl border border-slate-200 overflow-hidden flex flex-col md:flex-row shadow-sm">
                    <div class="md:w-2/5 bg-slate-100 flex items-center justify-center p-8">
                        <i class="fas fa-chart-pie text-slate-300 text-6xl group-hover:text-blue-200 transition"></i>
                    </div>
                    <div class="p-8 md:w-3/5">
                        <div class="text-xs font-bold text-emerald-600 uppercase mb-3">Field Survey</div>
                        <h3 class="text-2xl font-bold mb-4">Slum Education Trends</h3>
                        <p class="text-slate-500 text-sm mb-6 leading-relaxed">Surveying drop-out rates among children in urban informal settlements.</p>
                        <a href="#" class="inline-flex items-center text-slate-900 font-bold text-sm hover:text-blue-600">View Details <i class="fas fa-chevron-right ml-2 text-[10px]"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24 bg-slate-900 text-white px-6">
        <div class="max-w-6xl mx-auto">
            <div class="grid md:grid-cols-2 gap-16 items-center">
                <div>
                    <h2 class="text-4xl font-bold mb-6">Let's Collaborate</h2>
                    <p class="text-slate-400 text-lg mb-10 leading-relaxed">
                        I am open to research collaborations or academic discussions in the field of sociology.
                    </p>
                    <div class="space-y-6">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-white/5 rounded-lg flex items-center justify-center text-blue-400">
                                <i class="fas fa-envelope"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-500 font-bold uppercase">Email Me</p>
                                <p class="text-slate-200">researcher@university.edu</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <form id="contact-form" class="bg-white p-10 rounded-3xl text-slate-900 shadow-2xl">
                    <div class="mb-6">
                        <label class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                        <input type="text" placeholder="Your Name" class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none transition">
                    </div>
                    <div class="mb-6">
                        <label class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                        <input type="email" placeholder="email@example.com" class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none transition">
                    </div>
                    <div class="mb-8">
                        <label class="block text-sm font-bold text-slate-700 mb-2">Your Message</label>
                        <textarea rows="4" placeholder="I'd like to talk about..." class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none transition"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-blue-600 text-white font-bold py-4 rounded-xl hover:bg-blue-700 shadow-lg transition-all">Send Inquiry</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-slate-950 text-center">
        <p class="text-slate-500 text-sm tracking-wide">
            &copy; 2024 Sociology Researcher Portfolio.
        </p>
    </footer>

    <script>
        document.getElementById('contact-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const msg = document.createElement('div');
            msg.className = 'fixed bottom-10 right-10 bg-blue-600 text-white px-8 py-5 rounded-2xl shadow-2xl z-50 font-bold animate-bounce';
            msg.innerHTML = '<i class="fas fa-paper-plane mr-2"></i> Message Sent Successfully!';
            document.body.appendChild(msg);
            this.reset();
            setTimeout(() => { msg.remove(); }, 3000);
        });
    </script>
</body>
</html>

