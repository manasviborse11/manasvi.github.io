# manasvi.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lifestyle Tracker</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7fafc;
        }
        .view {
            display: none;
        }
        .view.active {
            display: flex;
        }
        .tracker-section {
            display: none;
        }
        .tracker-section.active {
            display: block;
        }
        .nav-item.active {
            background-color: #f0f4f8;
            color: #4a5568;
            border-left: 4px solid #f687b3;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .tracker-section, .dashboard-card {
            animation: fadeIn 0.5s ease-in-out;
        }
        .message-box {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 1000;
        }
        /* Breathing animation */
        .breathe-circle {
            animation: breathe 10s infinite;
        }
        @keyframes breathe {
            0%, 100% { transform: scale(1); opacity: 0.8; }
            50% { transform: scale(1.5); opacity: 1; }
        }
        .password-strength-meter {
            height: 5px;
            background: #e0e0e0;
            border-radius: 5px;
            margin-top: 5px;
        }
        .strength-weak { background-color: #f44336; width: 33%; }
        .strength-medium { background-color: #ff9800; width: 66%; }
        .strength-strong { background-color: #4caf50; width: 100%; }
    </style>
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center">

    <!-- Message Box for user feedback -->
    <div id="messageBox" class="message-box bg-white p-6 rounded-xl shadow-lg border border-gray-200">
        <p id="messageText" class="text-center font-medium text-gray-800"></p>
        <button onclick="closeMessageBox()" class="mt-4 w-full bg-pink-400 hover:bg-pink-500 text-white font-bold py-2 px-4 rounded-lg transition duration-200">OK</button>
    </div>

    <!-- Login View -->
    <div id="login-view" class="view active flex-col w-full max-w-md mx-auto p-6 bg-white rounded-xl shadow-lg">
        <h2 class="text-3xl font-bold text-center text-pink-500 mb-2">Welcome Back</h2>
        <p class="text-center text-gray-500 mb-6">Log in to your account.</p>

        <form id="login-form" class="space-y-4">
            <div>
                <label for="login-email" class="block text-sm font-medium text-gray-700">Email or Username</label>
                <input type="text" id="login-email" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-pink-400 focus:border-pink-400" required>
            </div>
            <div>
                <label for="login-password" class="block text-sm font-medium text-gray-700">Password</label>
                <div class="relative">
                    <input type="password" id="login-password" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-pink-400 focus:border-pink-400" required>
                    <button type="button" class="absolute inset-y-0 right-0 px-3 flex items-center text-gray-400 hover:text-gray-600" onclick="togglePasswordVisibility('login-password')">
                        <i class="fas fa-eye-slash" id="login-password-toggle"></i>
                    </button>
                </div>
                <a href="#" class="text-sm text-gray-500 hover:text-pink-400 mt-2 block text-right">Forgot Password?</a>
            </div>
            <div class="flex items-center">
                <input id="remember-me" type="checkbox" class="h-4 w-4 text-pink-400 rounded border-gray-300 focus:ring-pink-400">
                <label for="remember-me" class="ml-2 block text-sm text-gray-700">Remember me</label>
            </div>
            <button type="submit" class="w-full bg-pink-400 hover:bg-pink-500 text-white font-bold py-3 px-4 rounded-lg transition duration-200">Login</button>
        </form>

        <div class="text-center mt-6">
            <p class="text-gray-500 text-sm">Or log in with</p>
            <div class="flex justify-center space-x-4 mt-3">
                <button class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 transition duration-200"><i class="fab fa-google text-2xl text-red-500"></i></button>
                <button class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 transition duration-200"><i class="fab fa-facebook text-2xl text-blue-600"></i></button>
                <button class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 transition duration-200"><i class="fab fa-apple text-2xl text-gray-800"></i></button>
            </div>
        </div>

        <div class="mt-6 text-center text-sm">
            <p class="text-gray-600">Don't have an account? <a href="#" id="signup-link" class="text-pink-400 hover:text-pink-500 font-medium">Sign up</a></p>
        </div>
    </div>

    <!-- Sign Up View -->
    <div id="signup-view" class="view flex-col w-full max-w-md mx-auto p-6 bg-white rounded-xl shadow-lg">
        <h2 class="text-3xl font-bold text-center text-purple-500 mb-2">Create an Account</h2>
        <p class="text-center text-gray-500 mb-6">Start your journey to a better you.</p>

        <form id="signup-form" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                    <label for="signup-first-name" class="block text-sm font-medium text-gray-700">First Name</label>
                    <input type="text" id="signup-first-name" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
                </div>
                <div>
                    <label for="signup-last-name" class="block text-sm font-medium text-gray-700">Last Name</label>
                    <input type="text" id="signup-last-name" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
                </div>
            </div>

            <div>
                <label for="signup-email" class="block text-sm font-medium text-gray-700">Email or Phone Number</label>
                <input type="email" id="signup-email" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
            </div>

            <div>
                <label for="signup-password" class="block text-sm font-medium text-gray-700">Password</label>
                <div class="relative">
                    <input type="password" id="signup-password" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
                    <button type="button" class="absolute inset-y-0 right-0 px-3 flex items-center text-gray-400 hover:text-gray-600" onclick="togglePasswordVisibility('signup-password')">
                        <i class="fas fa-eye-slash" id="signup-password-toggle"></i>
                    </button>
                </div>
                <div id="password-strength-bar" class="password-strength-meter"></div>
            </div>

            <div>
                <label for="signup-confirm-password" class="block text-sm font-medium text-gray-700">Confirm Password</label>
                <input type="password" id="signup-confirm-password" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
            </div>

            <div>
                <label for="signup-dob" class="block text-sm font-medium text-gray-700">Date of Birth</label>
                <input type="date" id="signup-dob" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400" required>
            </div>
            
            <div>
                <label for="signup-gender" class="block text-sm font-medium text-gray-700">Gender</label>
                <select id="signup-gender" class="mt-1 block w-full p-3 rounded-lg border border-gray-300 focus:ring-purple-400 focus:border-purple-400">
                    <option value="female" selected>Female</option>
                    <option value="male">Male</option>
                    <option value="other">Other</option>
                    <option value="prefer-not-to-say">Prefer not to say</option>
                </select>
            </div>
            
            <div>
                <label class="block text-sm font-medium text-gray-700">Lifestyle Goals</label>
                <div class="mt-2 grid grid-cols-2 gap-2 text-sm text-gray-600">
                    <label class="inline-flex items-center">
                        <input type="checkbox" name="goals" value="Weight Loss" class="rounded text-purple-400">
                        <span class="ml-2">Weight Loss</span>
                    </label>
                    <label class="inline-flex items-center">
                        <input type="checkbox" name="goals" value="Better Sleep" class="rounded text-purple-400">
                        <span class="ml-2">Better Sleep</span>
                    </label>
                    <label class="inline-flex items-center">
                        <input type="checkbox" name="goals" value="Skincare" class="rounded text-purple-400">
                        <span class="ml-2">Skincare</span>
                    </label>
                    <label class="inline-flex items-center">
                        <input type="checkbox" name="goals" value="Mental Health" class="rounded text-purple-400">
                        <span class="ml-2">Mental Health</span>
                    </label>
                </div>
            </div>
            
            <div class="flex items-start">
                <input id="terms-checkbox" type="checkbox" class="h-4 w-4 text-purple-400 rounded border-gray-300 focus:ring-purple-400" required>
                <label for="terms-checkbox" class="ml-2 block text-sm text-gray-700">I agree to the <a href="#" class="text-purple-400 hover:text-purple-500">Terms & Conditions</a> and <a href="#" class="text-purple-400 hover:text-purple-500">Privacy Policy</a>.</label>
            </div>

            <button type="submit" class="w-full bg-purple-400 hover:bg-purple-500 text-white font-bold py-3 px-4 rounded-lg transition duration-200">Sign Up</button>
        </form>

        <div class="text-center mt-6 text-sm">
            <p class="text-gray-600">Already have an account? <a href="#" id="login-link" class="text-purple-400 hover:text-purple-500 font-medium">Login</a></p>
        </div>
    </div>

    <!-- Dashboard View -->
    <div id="dashboard-view" class="view flex-col w-full max-w-4xl mx-auto p-6 bg-white rounded-xl shadow-lg">
        <div class="flex justify-between items-center mb-6">
            <h2 class="text-3xl font-bold text-gray-800">Hello, <span id="user-name"></span>!</h2>
            <button id="dashboard-logout" class="text-gray-500 hover:text-gray-700 text-sm font-medium flex items-center">
                <i class="fas fa-sign-out-alt mr-2"></i>Logout
            </button>
        </div>
        <p class="text-gray-500 mb-8">Choose a section to start your tracking journey.</p>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="dashboard-card bg-pink-100 hover:bg-pink-200 p-6 rounded-xl shadow-md cursor-pointer transition duration-200 text-center" data-section="health-fitness">
                <i class="fas fa-heartbeat text-5xl text-pink-500 mb-3"></i>
                <h4 class="text-lg font-semibold text-gray-800">Health & Fitness</h4>
                <p class="text-sm text-gray-600 mt-1">Log workouts, meals, and sleep.</p>
            </div>
            <div class="dashboard-card bg-green-100 hover:bg-green-200 p-6 rounded-xl shadow-md cursor-pointer transition duration-200 text-center" data-section="wellness-mindfulness">
                <i class="fas fa-leaf text-5xl text-green-500 mb-3"></i>
                <h4 class="text-lg font-semibold text-gray-800">Wellness & Mindfulness</h4>
                <p class="text-sm text-gray-600 mt-1">Practice breathing and journaling.</p>
            </div>
            <div class="dashboard-card bg-indigo-100 hover:bg-indigo-200 p-6 rounded-xl shadow-md cursor-pointer transition duration-200 text-center" data-section="beauty-personal-care">
                <i class="fas fa-spa text-5xl text-indigo-500 mb-3"></i>
                <h4 class="text-lg font-semibold text-gray-800">Beauty & Personal Care</h4>
                <p class="text-sm text-gray-600 mt-1">Find routines and product tips.</p>
            </div>
            <div class="dashboard-card bg-purple-100 hover:bg-purple-200 p-6 rounded-xl shadow-md cursor-pointer transition duration-200 text-center" data-section="clothing">
                <i class="fas fa-tshirt text-5xl text-purple-500 mb-3"></i>
                <h4 class="text-lg font-semibold text-gray-800">Clothing</h4>
                <p class="text-sm text-gray-600 mt-1">Access shopping sites for new styles.</p>
            </div>
            <div class="dashboard-card bg-gray-100 hover:bg-gray-200 p-6 rounded-xl shadow-md cursor-pointer transition duration-200 text-center" id="profile-card">
                <i class="fas fa-user-circle text-5xl text-gray-500 mb-3"></i>
                <h4 class="text-lg font-semibold text-gray-800">My Profile</h4>
                <p class="text-sm text-gray-600 mt-1">View and manage your information.</p>
            </div>
        </div>
    </div>


    <!-- Main Tracker View -->
    <div id="main-view" class="view flex-col lg:flex-row min-h-screen w-full">
        <!-- Sidebar Navigation -->
        <aside class="bg-white lg:w-64 w-full p-4 lg:p-6 shadow-md rounded-b-xl lg:rounded-r-xl lg:rounded-b-none">
            <div class="flex items-center justify-between mb-6">
                 <h1 class="text-2xl font-bold text-gray-800">
                    <i class="fas fa-heart text-pink-400"></i> Lifestyle Hub
                </h1>
                <button id="logout-button-mobile" class="lg:hidden text-gray-500 hover:text-gray-700">
                    <i class="fas fa-sign-out-alt"></i>
                </button>
            </div>
            <nav>
                <ul class="flex lg:flex-col justify-around lg:justify-start">
                    <li class="nav-item active rounded-lg p-3 cursor-pointer mb-2 transition duration-200 hover:bg-gray-100" data-section="health-fitness">
                        <a class="flex items-center text-gray-700">
                            <i class="fas fa-heartbeat text-pink-400 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Health & Fitness</span>
                        </a>
                    </li>
                     <li class="nav-item rounded-lg p-3 cursor-pointer mb-2 transition duration-200 hover:bg-gray-100" data-section="wellness-mindfulness">
                        <a class="flex items-center text-gray-700">
                            <i class="fas fa-leaf text-green-500 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Wellness & Mindfulness</span>
                        </a>
                    </li>
                     <li class="nav-item rounded-lg p-3 cursor-pointer mb-2 transition duration-200 hover:bg-gray-100" data-section="beauty-personal-care">
                        <a class="flex items-center text-gray-700">
                            <i class="fas fa-spa text-indigo-400 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Beauty & Personal Care</span>
                        </a>
                    </li>
                    <li class="nav-item rounded-lg p-3 cursor-pointer mb-2 transition duration-200 hover:bg-gray-100" data-section="clothing">
                        <a class="flex items-center text-gray-700">
                            <i class="fas fa-tshirt text-green-400 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Clothing</span>
                        </a>
                    </li>
                    <li class="nav-item rounded-lg p-3 cursor-pointer mb-2 transition duration-200 hover:bg-gray-100" id="back-to-dashboard-nav">
                         <a class="flex items-center text-gray-700">
                            <i class="fas fa-home text-blue-400 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Dashboard</span>
                        </a>
                    </li>
                     <li class="nav-item rounded-lg p-3 cursor-pointer mt-auto transition duration-200 hover:bg-gray-100" id="logout-button-desktop">
                        <a class="flex items-center text-gray-700">
                            <i class="fas fa-sign-out-alt text-gray-400 text-xl mr-3"></i>
                            <span class="font-semibold text-lg hidden lg:block">Logout</span>
                        </a>
                    </li>
                </ul>
            </nav>
        </aside>

        <!-- Main Content Area -->
        <main class="flex-1 p-4 lg:p-8 overflow-y-auto">
            <header class="mb-8">
                <h2 class="text-3xl font-bold text-gray-800">Welcome to your Lifestyle Tracker</h2>
                <p class="text-gray-500 mt-1">Track your progress and celebrate your journey.</p>
                <p id="current-date" class="text-sm text-gray-400 mt-2"></p>
            </header>

            <!-- Health & Fitness Section -->
            <section id="health-fitness" class="tracker-section active bg-white p-6 rounded-xl shadow-lg border border-gray-200 mb-8">
                <h3 class="text-2xl font-semibold text-gray-800 mb-4">
                    <i class="fas fa-heartbeat mr-2 text-pink-400"></i>Health & Fitness Tracking
                </h3>
    
                <!-- YouTube Playlists -->
                <div class="mb-6 border-b pb-4 border-gray-200">
                    <h4 class="text-lg font-semibold text-gray-800 mb-3">Workout with YouTube Playlists</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4">
                        <a href="https://www.youtube.com/playlist?list=PLW0v0k7UCVrlBpHwRcaUHrXZZpazTQF8b" target="_blank" class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 text-center transition duration-200 flex flex-col items-center">
                            <i class="fas fa-om text-2xl text-pink-400 mb-1"></i>
                            <span class="text-sm font-medium text-gray-700">Yoga</span>
                        </a>
                        <a href="https://www.youtube.com/playlist?list=PLe5P3ayTEj7as1XDiI6jh0I0W3NEFOL23" target="_blank" class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 text-center transition duration-200 flex flex-col items-center">
                            <i class="fas fa-running text-2xl text-blue-400 mb-1"></i>
                            <span class="text-sm font-medium text-gray-700">Cardio</span>
                        </a>
                        <a href="https://www.youtube.com/playlist?list=PLyORnIW1xT6yNxJHqXAuLxZpo9mMMmmsA" target="_blank" class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 text-center transition duration-200 flex flex-col items-center">
                            <i class="fas fa-music text-2xl text-purple-400 mb-1"></i>
                            <span class="text-sm font-medium text-gray-700">Zumba</span>
                        </a>
                        <a href="https://www.youtube.com/playlist?list=PLhu1QCKrfgPX_3_Fir25lT1zjLvmjifl7" target="_blank" class="bg-gray-100 hover:bg-gray-200 rounded-lg p-3 text-center transition duration-200 flex flex-col items-center">
                            <i class="fas fa-fire-alt text-2xl text-red-400 mb-1"></i>
                            <span class="text-sm font-medium text-gray-700">Core</span>
                        </a>
                    </div>
                </div>

                <!-- Health & Fitness Forms -->
                <form id="health-fitness-form" class="space-y-6">
                    
                    <!-- Daily Activity Tracker -->
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Daily Activity</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label for="steps" class="block text-gray-700 text-sm">Steps:</label>
                                <input type="number" id="steps" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" min="0">
                            </div>
                            <div>
                                <label for="calories-burned" class="block text-gray-700 text-sm">Calories Burned:</label>
                                <input type="number" id="calories-burned" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" min="0">
                            </div>
                            <div>
                                <label for="workout-type" class="block text-gray-700 text-sm">Workout Type:</label>
                                <input type="text" id="workout-type" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" placeholder="e.g., Running, Yoga">
                            </div>
                        </div>
                    </div>

                    <!-- Nutrition/Diet Log -->
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Nutrition/Diet Log</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="meals" class="block text-gray-700 text-sm">Meals:</label>
                                <input type="text" id="meals" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" placeholder="e.g., Breakfast: Oatmeal, Lunch: Salad">
                            </div>
                            <div>
                                <label for="water-intake" class="block text-gray-700 text-sm">Water Intake (glasses):</label>
                                <input type="number" id="water-intake" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" min="0">
                            </div>
                        </div>
                        <div>
                            <label for="supplements" class="block text-gray-700 text-sm">Supplements:</label>
                            <input type="text" id="supplements" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" placeholder="e.g., Vitamin D, B12">
                        </div>
                    </div>

                    <!-- Sleep Monitoring -->
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Sleep Monitoring</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="sleep-duration" class="block text-gray-700 text-sm">Duration (hours):</label>
                                <input type="number" id="sleep-duration" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" min="0" step="0.5">
                            </div>
                            <div>
                                <label for="sleep-quality" class="block text-gray-700 text-sm">Quality:</label>
                                <select id="sleep-quality" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400">
                                    <option value="excellent">Excellent</option>
                                    <option value="good">Good</option>
                                    <option value="fair">Fair</option>
                                    <option value="poor">Poor</option>
                                </select>
                            </div>
                        </div>
                        <div>
                            <label for="bedtime-routine" class="block text-gray-700 text-sm">Bedtime Routine:</label>
                            <input type="text" id="bedtime-routine" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" placeholder="e.g., Read a book, Meditate">
                        </div>
                    </div>

                    <!-- Weight & Body Measurements -->
                    <div>
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Weight & Body Measurements</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="weight" class="block text-gray-700 text-sm">Weight (kg):</label>
                                <input type="number" id="weight" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" min="0" step="0.1">
                            </div>
                            <div>
                                <label for="body-measurements" class="block text-gray-700 text-sm">Measurements (in cm):</label>
                                <input type="text" id="body-measurements" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-pink-400 focus:border-pink-400" placeholder="e.g., Waist: 70, Hips: 95">
                            </div>
                        </div>
                    </div>

                    <button type="submit" class="w-full bg-pink-400 hover:bg-pink-500 text-white font-bold py-2 px-4 rounded-lg transition duration-200">Log Data</button>
                </form>

                <!-- Health & Fitness History -->
                <div id="health-fitness-log" class="mt-6 border-t pt-4 border-gray-200">
                    <h4 class="text-lg font-semibold text-gray-800 mb-2">Past Entries</h4>
                    <!-- Logs will be rendered here -->
                </div>
            </section>
            
            <!-- Wellness & Mindfulness Section -->
            <section id="wellness-mindfulness" class="tracker-section bg-white p-6 rounded-xl shadow-lg border border-gray-200 mb-8">
                <h3 class="text-2xl font-semibold text-gray-800 mb-4">
                    <i class="fas fa-leaf mr-2 text-green-500"></i>Wellness & Mindfulness
                </h3>
                
                <!-- Guided Meditation & Breathing -->
                <div class="mb-6 border-b pb-4 border-gray-200">
                    <h4 class="text-lg font-semibold text-gray-800 mb-3">Meditation & Breathing</h4>
                    <div class="flex flex-col sm:flex-row space-y-3 sm:space-y-0 sm:space-x-3 items-center">
                         <a href="https://youtu.be/8ln4XfRi6uw?si=7Sia1SiTCOGlOsxY" target="_blank" class="w-full bg-gray-100 hover:bg-gray-200 rounded-lg p-3 text-center transition duration-200 flex flex-col items-center">
                            <i class="fas fa-head-side-virus text-2xl text-orange-400 mb-1"></i>
                            <span class="text-sm font-medium text-gray-700">Guided Meditations</span>
                        </a>
                        <div class="bg-gray-100 rounded-lg p-6 text-center">
                            <h5 class="text-sm font-medium text-gray-700 mb-2">Breathing Exercise</h5>
                            <div class="relative w-24 h-24 mx-auto">
                                <div class="absolute inset-0 bg-blue-400 rounded-full breathe-circle"></div>
                                <div class="relative flex items-center justify-center w-full h-full">
                                    <span class="text-sm font-bold text-white z-10">Breathe</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Stress & Journaling Form -->
                <form id="wellness-form" class="space-y-4">
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Stress Management</h4>
                        <div>
                            <label for="stress-level" class="block text-gray-700 text-sm">Stress Level (1-10):</label>
                            <input type="number" id="stress-level" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-green-500 focus:border-green-500" min="1" max="10">
                        </div>
                        <div class="mt-4">
                            <label for="stress-cause" class="block text-gray-700 text-sm">What's causing stress?</label>
                            <input type="text" id="stress-cause" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-green-500 focus:border-green-500" placeholder="e.g., Work deadline, Family matters">
                        </div>
                    </div>
                    
                    <div>
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Journaling Space</h4>
                        <div>
                            <label for="journal-entry" class="block text-gray-700 text-sm">Write down your thoughts:</label>
                            <textarea id="journal-entry" rows="4" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-green-500 focus:border-green-500" placeholder="How was your day? What are you grateful for?"></textarea>
                        </div>
                    </div>

                    <button type="submit" class="w-full bg-green-500 hover:bg-green-600 text-white font-bold py-2 px-4 rounded-lg transition duration-200">Log Wellness</button>
                </form>

                <div id="wellness-log" class="mt-6 border-t pt-4 border-gray-200">
                    <h4 class="text-lg font-semibold text-gray-800 mb-2">Past Entries</h4>
                </div>
            </section>

            <!-- Beauty & Personal Care Section -->
            <section id="beauty-personal-care" class="tracker-section bg-white p-6 rounded-xl shadow-lg border border-gray-200 mb-8">
                <h3 class="text-2xl font-semibold text-gray-800 mb-4">
                    <i class="fas fa-spa mr-2 text-indigo-400"></i>Beauty & Personal Care
                </h3>
                
                <div class="space-y-8">
                    <!-- Skincare Section -->
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-3">Skincare Routine</h4>
                        <form id="skincare-form" class="flex flex-col sm:flex-row items-end space-y-3 sm:space-y-0 sm:space-x-3">
                            <div class="flex-1 w-full">
                                <label for="skincare-skin-type" class="block text-gray-700 text-sm">Select your skin type:</label>
                                <select id="skincare-skin-type" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-indigo-400 focus:border-indigo-400">
                                    <option value="Normal">Normal Skin</option>
                                    <option value="Dry">Dry Skin</option>
                                    <option value="Oily">Oily Skin</option>
                                    <option value="Combination">Combination Skin</option>
                                    <option value="Sensitive">Sensitive Skin</option>
                                </select>
                            </div>
                            <button type="submit" class="w-full sm:w-auto bg-indigo-400 hover:bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg transition duration-200">Get Products</button>
                        </form>
                        <div id="skincare-routine-output" class="mt-4 p-4 bg-gray-50 rounded-lg border border-gray-200">
                            <p class="text-gray-500 text-sm">Select your skin type to see a recommended routine.</p>
                        </div>
                    </div>

                    <!-- Haircare Routine -->
                    <div class="border-b pb-4 border-gray-200">
                        <h4 class="text-lg font-semibold text-gray-800 mb-2">Haircare Routine</h4>
                        <form id="haircare-form" class="flex flex-col sm:flex-row items-end space-y-3 sm:space-y-0 sm:space-x-3">
                            <div class="flex-1 w-full">
                                <label for="haircare-hair-type" class="block text-gray-700 text-sm">Select your hair type:</label>
                                <select id="haircare-hair-type" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-indigo-400 focus:border-indigo-400">
                                    <option value="Straight">Straight Hair</option>
                                    <option value="Wavy">Wavy Hair</option>
                                    <option value="Curly">Curly Hair</option>
                                    <option value="Coily">Coily Hair</option>
                                </select>
                            </div>
                            <button type="submit" class="w-full sm:w-auto bg-indigo-400 hover:bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg transition duration-200">Get Recommendations</button>
                        </form>
                        <div id="haircare-recommendations-output" class="mt-4 p-4 bg-gray-50 rounded-lg border border-gray-200">
                            <p class="text-gray-500 text-sm">Select your hair type to see recommended products.</p>
                        </div>
                    </div>

                    <!-- Makeup & Styling Tips / Product Reviews -->
                    <div>
                        <h4 class="text-lg font-semibold text-gray-800 mb-3">Makeup Products</h4>
                        <form id="makeup-form" class="flex flex-col sm:flex-row items-end space-y-3 sm:space-y-0 sm:space-x-3">
                            <div class="flex-1 w-full">
                                <label for="makeup-skin-type" class="block text-gray-700 text-sm">Select your skin type:</label>
                                <select id="makeup-skin-type" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50 focus:ring-indigo-400 focus:border-indigo-400">
                                    <option value="Normal">Normal Skin</option>
                                    <option value="Dry">Dry Skin</option>
                                    <option value="Oily">Oily Skin</option>
                                    <option value="Combination">Combination Skin</option>
                                    <option value="Sensitive">Sensitive Skin</option>
                                </select>
                            </div>
                            <button type="submit" class="w-full sm:w-auto bg-indigo-400 hover:bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg transition duration-200">Get Recommendations</button>
                        </form>
                        <div id="makeup-recommendations-output" class="mt-4 p-4 bg-gray-50 rounded-lg border border-gray-200">
                            <p class="text-gray-500 text-sm">Select your skin type to see product recommendations.</p>
                        </div>
                    </div>

                </div>
            </section>

            <!-- Clothing Section -->
            <section id="clothing" class="tracker-section bg-white p-6 rounded-xl shadow-lg border border-gray-200 mb-8">
                <h3 class="text-2xl font-semibold text-gray-800 mb-4"><i class="fas fa-tshirt mr-2 text-green-400"></i>Clothing Tracker</h3>
                
                <div class="mb-6">
                    <h4 class="text-lg font-semibold text-gray-800 mb-3">Shop for Outfits</h4>
                    <div class="flex flex-col sm:flex-row space-y-3 sm:space-y-0 sm:space-x-3">
                        <a href="https://www.amazon.in" target="_blank" class="w-full bg-yellow-500 hover:bg-yellow-600 text-white font-bold py-3 px-4 rounded-lg text-center transition duration-200 flex items-center justify-center">
                            <i class="fab fa-amazon mr-2"></i> Amazon
                        </a>
                        <a href="https://www.flipkart.com" target="_blank" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg text-center transition duration-200 flex items-center justify-center">
                            <img src="https://static-assets-web.flixcart.com/batman-returns/batman-returns/p/images/logo_hit.svg" onerror="this.src='https://placehold.co/20x20/cccccc/000000?text=F'" alt="Flipkart Logo" class="h-5 mr-2"> Flipkart
                        </a>
                        <a href="https://www.myntra.com" target="_blank" class="w-full bg-pink-500 hover:bg-pink-600 text-white font-bold py-3 px-4 rounded-lg text-center transition duration-200 flex items-center justify-center">
                            <img src="https://www.myntra.com/myntra_logo.svg" onerror="this.src='https://placehold.co/20x20/cccccc/000000?text=M'" alt="Myntra Logo" class="h-5 mr-2"> Myntra
                        </a>
                    </div>
                </div>
            </section>

             <!-- Profile Section -->
             <section id="profile" class="tracker-section bg-white p-6 rounded-xl shadow-lg border border-gray-200 mb-8">
                <h3 class="text-2xl font-semibold text-gray-800 mb-4">
                    <i class="fas fa-user-circle mr-2 text-gray-500"></i>My Profile
                </h3>
                <div class="space-y-4 text-gray-700">
                    <div class="p-3 bg-gray-50 rounded-lg border border-gray-200">
                        <p class="font-medium text-gray-800">Name: <span id="profile-name" class="font-normal text-gray-600"></span></p>
                    </div>
                    <div class="p-3 bg-gray-50 rounded-lg border border-gray-200">
                        <p class="font-medium text-gray-800">Email: <span id="profile-email" class="font-normal text-gray-600"></span></p>
                    </div>
                    <div class="p-3 bg-gray-50 rounded-lg border border-gray-200">
                        <p class="font-medium text-gray-800">Date of Birth: <span id="profile-dob" class="font-normal text-gray-600"></span></p>
                    </div>
                     <div class="p-3 bg-gray-50 rounded-lg border border-gray-200">
                        <p class="font-medium text-gray-800">Gender: <span id="profile-gender" class="font-normal text-gray-600"></span></p>
                    </div>
                     <div class="p-3 bg-gray-50 rounded-lg border border-gray-200">
                        <p class="font-medium text-gray-800">Goals: <span id="profile-goals" class="font-normal text-gray-600"></span></p>
                    </div>
                </div>
            </section>

        </main>
    </div>

    <script>
        // DOM Elements
        const loginView = document.getElementById('login-view');
        const signupView = document.getElementById('signup-view');
        const dashboardView = document.getElementById('dashboard-view');
        const mainView = document.getElementById('main-view');
        const loginForm = document.getElementById('login-form');
        const signupForm = document.getElementById('signup-form');
        const loginLink = document.getElementById('login-link');
        const signupLink = document.getElementById('signup-link');
        const dashboardLogoutButton = document.getElementById('dashboard-logout');
        const logoutButtonMobile = document.getElementById('logout-button-mobile');
        const logoutButtonDesktop = document.getElementById('logout-button-desktop');
        const passwordInput = document.getElementById('signup-password');
        const passwordStrengthBar = document.getElementById('password-strength-bar');
        const userNameElement = document.getElementById('user-name');
        const profileCard = document.getElementById('profile-card');
        const backToDashboardNav = document.getElementById('back-to-dashboard-nav');
        const profileName = document.getElementById('profile-name');
        const profileEmail = document.getElementById('profile-email');
        const profileDob = document.getElementById('profile-dob');
        const profileGender = document.getElementById('profile-gender');
        const profileGoals = document.getElementById('profile-goals');

        const navItems = document.querySelectorAll('.nav-item');
        const sections = document.querySelectorAll('.tracker-section');
        const dashboardCards = document.querySelectorAll('.dashboard-card');
        const healthFitnessForm = document.getElementById('health-fitness-form');
        const wellnessForm = document.getElementById('wellness-form');
        const skincareForm = document.getElementById('skincare-form');
        const makeupForm = document.getElementById('makeup-form');
        const haircareForm = document.getElementById('haircare-form');
        const healthFitnessLog = document.getElementById('health-fitness-log');
        const wellnessLog = document.getElementById('wellness-log');
        const skincareOutput = document.getElementById('skincare-routine-output');
        const haircareOutput = document.getElementById('haircare-recommendations-output');
        const makeupOutput = document.getElementById('makeup-recommendations-output');
        const messageBox = document.getElementById('messageBox');
        const messageText = document.getElementById('messageText');
        const currentDateElement = document.getElementById('current-date');

        // Initial setup on page load
        document.addEventListener('DOMContentLoaded', () => {
            const loggedInUserEmail = localStorage.getItem('loggedInUser');
            if (loggedInUserEmail) {
                const user = JSON.parse(localStorage.getItem(loggedInUserEmail));
                if (user) {
                    userNameElement.textContent = user.firstName;
                    showView('dashboard');
                } else {
                    showView('login');
                }
            } else {
                showView('login');
            }
            updateCurrentDate();
        });

        function showView(view) {
            loginView.classList.remove('active');
            signupView.classList.remove('active');
            dashboardView.classList.remove('active');
            mainView.classList.remove('active');
            if (view === 'login') {
                loginView.classList.add('active');
            } else if (view === 'signup') {
                signupView.classList.add('active');
            } else if (view === 'dashboard') {
                dashboardView.classList.add('active');
            } else if (view === 'main') {
                mainView.classList.add('active');
            }
        }
        
        // Function to update the current date
        function updateCurrentDate() {
            const now = new Date();
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            currentDateElement.textContent = `Today is ${now.toLocaleDateString('en-US', options)}.`;
        }

        // Message Box functions
        function showMessageBox(message) {
            messageText.textContent = message;
            messageBox.style.display = 'block';
        }

        function closeMessageBox() {
            messageBox.style.display = 'none';
        }

        function togglePasswordVisibility(id) {
            const input = document.getElementById(id);
            const toggleIcon = document.getElementById(`${id}-toggle`);
            if (input.type === 'password') {
                input.type = 'text';
                toggleIcon.classList.remove('fa-eye-slash');
                toggleIcon.classList.add('fa-eye');
            } else {
                input.type = 'password';
                toggleIcon.classList.remove('fa-eye');
                toggleIcon.classList.add('fa-eye-slash');
            }
        }
        
        function checkPasswordStrength(password) {
            let strength = 0;
            if (password.length >= 8) strength++;
            if (password.match(/[a-z]/) && password.match(/[A-Z]/)) strength++;
            if (password.match(/\d/)) strength++;
            if (password.match(/[^a-zA-Z\d]/)) strength++;

            passwordStrengthBar.className = 'password-strength-meter';
            if (strength <= 1) {
                passwordStrengthBar.classList.add('strength-weak');
            } else if (strength <= 3) {
                passwordStrengthBar.classList.add('strength-medium');
            } else {
                passwordStrengthBar.classList.add('strength-strong');
            }
        }

        // View switching
        loginLink.addEventListener('click', (e) => {
            e.preventDefault();
            showView('login');
        });
        signupLink.addEventListener('click', (e) => {
            e.preventDefault();
            showView('signup');
        });

        // Login/Logout functionality
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;
            
            const user = JSON.parse(localStorage.getItem(email));

            if (user && user.password === password) {
                localStorage.setItem('loggedInUser', email);
                userNameElement.textContent = user.firstName;
                showView('dashboard');
                loadData();
                showMessageBox('Login successful!');
            } else {
                showMessageBox('Invalid email or password.');
            }
        });

        dashboardLogoutButton.addEventListener('click', () => {
            localStorage.removeItem('loggedInUser');
            showView('login');
            showMessageBox('You have been logged out.');
        });

        logoutButtonMobile.addEventListener('click', () => {
            localStorage.removeItem('loggedInUser');
            showView('login');
            showMessageBox('You have been logged out.');
        });
        
        logoutButtonDesktop.addEventListener('click', () => {
            localStorage.removeItem('loggedInUser');
            showView('login');
            showMessageBox('You have been logged out.');
        });
        

        // Sign Up functionality
        signupForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const firstName = document.getElementById('signup-first-name').value;
            const lastName = document.getElementById('signup-last-name').value;
            const email = document.getElementById('signup-email').value;
            const password = document.getElementById('signup-password').value;
            const confirmPassword = document.getElementById('signup-confirm-password').value;
            const dob = document.getElementById('signup-dob').value;
            const gender = document.getElementById('signup-gender').value;
            const goals = Array.from(document.querySelectorAll('input[name="goals"]:checked')).map(cb => cb.value);

            if (password !== confirmPassword) {
                showMessageBox('Passwords do not match.');
                return;
            }

            if (localStorage.getItem(email)) {
                showMessageBox('An account with this email already exists.');
                return;
            }

            const newUser = {
                firstName,
                lastName,
                email,
                password,
                dob,
                gender,
                goals
            };

            localStorage.setItem(email, JSON.stringify(newUser));
            localStorage.setItem('loggedInUser', email);
            showMessageBox('Sign up successful! You are now logged in.');
            userNameElement.textContent = newUser.firstName;
            showView('dashboard');
            loadData();
        });

        // Password strength check
        passwordInput.addEventListener('input', (e) => {
            checkPasswordStrength(e.target.value);
        });
        
        // Dashboard card click handler
        dashboardCards.forEach(card => {
            card.addEventListener('click', (e) => {
                const targetSection = e.currentTarget.dataset.section;
                if (targetSection) {
                    showView('main');
                    // Deactivate all nav items and sections first
                    navItems.forEach(nav => nav.classList.remove('active'));
                    sections.forEach(section => section.classList.remove('active'));
                    // Activate the correct section and nav item
                    const correspondingNavItem = document.querySelector(`.nav-item[data-section="${targetSection}"]`);
                    if (correspondingNavItem) {
                        correspondingNavItem.classList.add('active');
                    }
                    const correspondingSection = document.getElementById(targetSection);
                    if (correspondingSection) {
                        correspondingSection.classList.add('active');
                    }
                } else if (e.currentTarget.id === 'profile-card') {
                    showView('main');
                    navItems.forEach(nav => nav.classList.remove('active'));
                    sections.forEach(section => section.classList.remove('active'));
                    document.getElementById('profile').classList.add('active');
                    updateProfileDisplay();
                }
            });
        });

        // Update profile display
        function updateProfileDisplay() {
            const loggedInUserEmail = localStorage.getItem('loggedInUser');
            if (loggedInUserEmail) {
                const user = JSON.parse(localStorage.getItem(loggedInUserEmail));
                if (user) {
                    profileName.textContent = `${user.firstName} ${user.lastName}`;
                    profileEmail.textContent = user.email;
                    profileDob.textContent = user.dob;
                    profileGender.textContent = user.gender;
                    profileGoals.textContent = user.goals.join(', ') || 'None selected';
                }
            }
        }
        
        // Back to Dashboard from main view
        backToDashboardNav.addEventListener('click', (e) => {
            e.preventDefault();
            showView('dashboard');
        });

        // Navigation functionality in main view
        navItems.forEach(item => {
            item.addEventListener('click', (e) => {
                // Remove active class from all nav items
                navItems.forEach(nav => nav.classList.remove('active'));
                // Add active class to the clicked item
                e.currentTarget.classList.add('active');
                
                if(e.currentTarget.id === 'back-to-dashboard-nav') {
                    showView('dashboard');
                    return;
                } else if (e.currentTarget.id === 'profile-card') {
                    updateProfileDisplay();
                }

                const targetSection = e.currentTarget.dataset.section;
                
                // Hide all sections
                sections.forEach(section => section.classList.remove('active'));

                // Show the target section
                document.getElementById(targetSection).classList.add('active');
            });
        });

        // Data Management (using localStorage)
        function saveData(key, data) {
            localStorage.setItem(key, JSON.stringify(data));
        }

        function loadData() {
            renderLogs('health-fitness', healthFitnessLog);
            renderLogs('wellness', wellnessLog);
        }

        function renderLogs(key, logElement) {
            const data = JSON.parse(localStorage.getItem(key)) || [];
            logElement.innerHTML = `<h4 class="text-lg font-semibold text-gray-800 mb-2">Past Entries</h4>`;
            if (data.length === 0) {
                logElement.innerHTML += `<p class="text-gray-500">No entries yet.</p>`;
                return;
            }

            data.forEach(entry => {
                const entryDiv = document.createElement('div');
                entryDiv.className = 'bg-gray-50 p-3 rounded-lg border border-gray-200 mb-2';

                if (key === 'health-fitness') {
                    const activity = entry.activity;
                    const nutrition = entry.nutrition;
                    const sleep = entry.sleep;
                    const measurements = entry.measurements;

                    entryDiv.innerHTML = `
                        <p class="font-medium text-gray-700">Date: ${entry.date}</p>
                        <ul class="list-disc list-inside mt-2 text-gray-600">
                            ${activity && (activity.steps || activity.caloriesBurned || activity.workoutType) ? `<li class="font-semibold">Activity:</li>
                                <ul>
                                    ${activity.steps ? `<li>Steps: ${activity.steps}</li>` : ''}
                                    ${activity.caloriesBurned ? `<li>Calories: ${activity.caloriesBurned} kcal</li>` : ''}
                                    ${activity.workoutType ? `<li>Workout: ${activity.workoutType}</li>` : ''}
                                </ul>` : ''}
                            ${nutrition && (nutrition.meals || nutrition.waterIntake || nutrition.supplements) ? `<li class="font-semibold">Nutrition:</li>
                                <ul>
                                    ${nutrition.meals ? `<li>Meals: ${nutrition.meals}</li>` : ''}
                                    ${nutrition.waterIntake ? `<li>Water: ${nutrition.water-intake} glasses</li>` : ''}
                                    ${nutrition.supplements ? `<li>Supplements: ${nutrition.supplements}</li>` : ''}
                                </ul>` : ''}
                            ${sleep && (sleep.duration || sleep.quality || sleep.bedtimeRoutine) ? `<li class="font-semibold">Sleep:</li>
                                <ul>
                                    ${sleep.duration ? `<li>Duration: ${sleep.duration} hrs</li>` : ''}
                                    ${sleep.quality ? `<li>Quality: ${sleep.quality}</li>` : ''}
                                    ${sleep.bedtimeRoutine ? `<li>Routine: ${sleep.bedtimeRoutine}</li>` : ''}
                                </ul>` : ''}
                            ${measurements && (measurements.weight || measurements.bodyMeasurements) ? `<li class="font-semibold">Measurements:</li>
                                <ul>
                                    ${measurements.weight ? `<li>Weight: ${measurements.weight} kg</li>` : ''}
                                    ${measurements.bodyMeasurements ? `<li>Body: ${measurements.bodyMeasurements}</li>` : ''}
                                </ul>` : ''}
                        </ul>
                    `;
                } else if (key === 'wellness') {
                    const stress = entry.stress;
                    const journal = entry.journal;

                    entryDiv.innerHTML = `
                        <p class="font-medium text-gray-700">Date: ${entry.date}</p>
                        <ul class="list-disc list-inside mt-2 text-gray-600">
                            ${stress && (stress.level || stress.cause) ? `<li class="font-semibold">Stress:</li>
                                <ul>
                                    ${stress.level ? `<li>Level: ${stress.level}</li>` : ''}
                                    ${stress.cause ? `<li>Cause: ${stress.cause}</li>` : ''}
                                </ul>` : ''}
                            ${journal && journal.entry ? `<li class="font-semibold">Journal Entry:</li>
                                <ul>
                                    <li>${journal.entry}</li>
                                </ul>` : ''}
                        </ul>
                    `;
                }
                logElement.appendChild(entryDiv);
            });
        }

        // Form Submission Handlers
        healthFitnessForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const entry = {
                date: new Date().toLocaleDateString(),
                activity: {
                    steps: document.getElementById('steps').value,
                    caloriesBurned: document.getElementById('calories-burned').value,
                    workoutType: document.getElementById('workout-type').value
                },
                nutrition: {
                    meals: document.getElementById('meals').value,
                    waterIntake: document.getElementById('water-intake').value,
                    supplements: document.getElementById('supplements').value
                },
                sleep: {
                    duration: document.getElementById('sleep-duration').value,
                    quality: document.getElementById('sleep-quality').value,
                    bedtimeRoutine: document.getElementById('bedtime-routine').value
                },
                measurements: {
                    weight: document.getElementById('weight').value,
                    bodyMeasurements: document.getElementById('body-measurements').value
                }
            };

            const currentData = JSON.parse(localStorage.getItem('health-fitness')) || [];
            currentData.unshift(entry);
            saveData('health-fitness', currentData);
            healthFitnessForm.reset();
            renderLogs('health-fitness', healthFitnessLog);
            showMessageBox('Health & Fitness data logged successfully!');
        });

        wellnessForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const stressLevel = document.getElementById('stress-level').value;
            const stressCause = document.getElementById('stress-cause').value;
            const journalEntry = document.getElementById('journal-entry').value;
            
            const entry = {
                date: new Date().toLocaleDateString(),
                stress: {
                    level: stressLevel,
                    cause: stressCause
                },
                journal: {
                    entry: journalEntry
                }
            };

            const currentData = JSON.parse(localStorage.getItem('wellness')) || [];
            currentData.unshift(entry);
            saveData('wellness', currentData);
            wellnessForm.reset();
            renderLogs('wellness', wellnessLog);
            showMessageBox('Wellness data logged successfully!');
        });

        skincareForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const skinType = document.getElementById('skincare-skin-type').value;
            let routineHTML = '';

            const links = {
                nykaa: "https://www.nykaa.com",
                amazon: "https://www.amazon.in",
                flipkart: "https://www.flipkart.com"
            };

            switch (skinType) {
                case 'Normal':
                    routineHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleanser:** Gentle, hydrating cleanser.</li>
                            <li>**Moisturizer:** A light, balancing moisturizer.</li>
                            <li>**Sunscreen:** Broad-spectrum SPF 30+ sunscreen.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=gentle%20hydrating%20cleanser" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=lightweight+moisturizer" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=broad%20spectrum%20sunscreen" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Dry':
                    routineHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleanser:** Non-foaming, creamy cleanser.</li>
                            <li>**Serum:** A hydrating serum with hyaluronic acid.</li>
                            <li>**Moisturizer:** A thick, emollient cream.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=creamy%20cleanser" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=hyaluronic+acid+serum" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=emollient%20moisturizer" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Oily':
                    routineHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleanser:** Foaming or gel cleanser with salicylic acid.</li>
                            <li>**Serum:** A lightweight, oil-free niacinamide serum.</li>
                            <li>**Moisturizer:** A non-comedogenic, gel-based moisturizer.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=salicylic%20acid%20cleanser" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=niacinamide+serum" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=oil-free%20gel%20moisturizer" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Combination':
                    routineHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleanser:** A balanced, gel-based cleanser.</li>
                            <li>**Serum:** A balancing serum to hydrate and control oil.</li>
                            <li>**Moisturizer:** A light-to-medium weight moisturizer.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=balanced%20cleanser" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=combination+skin+serum" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=lightweight%20moisturizer" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Sensitive':
                    routineHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleanser:** A gentle, fragrance-free cleanser.</li>
                            <li>**Serum:** A soothing serum with calming ingredients like centella asiatica.</li>
                            <li>**Moisturizer:** A simple, calming, barrier-repair cream.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=gentle%20fragrance-free%20cleanser" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=soothing+centella+asiatica+serum" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=barrier%20repair%20cream" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                default:
                    routineHTML = `<p class="text-gray-500">Select your skin type to see a recommended routine.</p>`;
            }

            skincareOutput.innerHTML = routineHTML;
        });

        haircareForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const hairType = document.getElementById('haircare-hair-type').value;
            let recommendationsHTML = '';

            const links = {
                nykaa: "https://www.nykaa.com",
                amazon: "https://www.amazon.in",
                flipkart: "https://www.flipkart.com"
            };

            switch (hairType) {
                case 'Straight':
                    recommendationsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Shampoo & Conditioner:** Use lightweight, clarifying formulas.</li>
                            <li>**Serum:** A smoothing serum to add shine and reduce frizz.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=lightweight%20shampoo" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=clarifying+shampoo" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=hair%20smoothing%20serum" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Wavy':
                    recommendationsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Shampoo & Conditioner:** Look for products that enhance waves without weighing them down.</li>
                            <li>**Styling Cream:** A lightweight cream to define waves and control frizz.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=wavy%20hair%20shampoo" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=wave+enhancing+conditioner" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=wavy%20hair%20styling%20cream" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Curly':
                    recommendationsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Shampoo & Conditioner:** Sulfate-free, moisturizing formulas are best.</li>
                            <li>**Leave-in Conditioner:** A rich leave-in to provide hydration and detangling.</li>
                            <li>**Curl Cream/Gel:** To define curls and prevent frizz.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=sulfate-free%20shampoo" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=curly+hair+leave-in+conditioner" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=curl%20defining%20cream" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Coily':
                    recommendationsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Cleansing Conditioner (Co-wash):** A hydrating co-wash to cleanse without stripping natural oils.</li>
                            <li>**Hair Butter/Oil:** Heavy butters or oils for deep moisturization and sealing.</li>
                            <li>**Styling Gel:** A strong-hold gel to define coils and set styles.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=co-wash%20cleansing%20conditioner" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=coily+hair+butter" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=strong%20hold%20styling%20gel" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                default:
                    recommendationsHTML = `<p class="text-gray-500">Select your hair type to see recommended products.</p>`;
            }

            haircareOutput.innerHTML = recommendationsHTML;
        });

        makeupForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const skinType = document.getElementById('makeup-skin-type').value;
            let productsHTML = '';

            const links = {
                nykaa: "https://www.nykaa.com",
                amazon: "https://www.amazon.in",
                flipkart: "https://www.flipkart.com"
            };

            switch (skinType) {
                case 'Normal':
                    productsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Foundation:** Use a dewy or satin-finish foundation.</li>
                            <li>**Primer:** A simple hydrating primer.</li>
                            <li>**Setting Spray:** A long-lasting setting spray.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=dewy%20foundation" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=satin+finish+foundation" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=hydrating%20primer" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Dry':
                    productsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Foundation:** Opt for a hydrating, luminous foundation.</li>
                            <li>**Primer:** A moisturizing primer with hyaluronic acid.</li>
                            <li>**Concealer:** A creamy, full-coverage concealer.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=hydrating%20foundation" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=moisturizing+primer" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=creamy%20concealer" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Oily':
                    productsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Foundation:** A matte or oil-free foundation.</li>
                            <li>**Primer:** A pore-minimizing or mattifying primer.</li>
                            <li>**Setting Powder:** A translucent setting powder to control shine.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=matte%20foundation" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=mattifying+primer" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=translucent%20setting%20powder" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Combination':
                    productsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Foundation:** A natural-finish or semi-matte foundation.</li>
                            <li>**Primer:** Use a mattifying primer on the T-zone and a hydrating primer elsewhere.</li>
                            <li>**Blush:** A cream blush for a natural glow.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=natural%20finish%20foundation" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=semi-matte+foundation" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=cream%20blush" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                case 'Sensitive':
                    productsHTML = `
                        <p class="font-semibold text-gray-800">Recommended Products:</p>
                        <ul class="list-disc list-inside mb-4">
                            <li>**Foundation:** Mineral or hypoallergenic foundation.</li>
                            <li>**Primer:** A fragrance-free, non-irritating primer.</li>
                            <li>**Mascara:** A simple, non-waterproof mascara to avoid harsh removal.</li>
                        </ul>
                        <h5 class="font-semibold text-gray-800">Where to Buy:</h5>
                        <div class="flex flex-wrap gap-2">
                            <a href="${links.nykaa}/search?q=hypoallergenic%20foundation" target="_blank" class="bg-pink-500 text-white text-xs px-2 py-1 rounded-full hover:bg-pink-600 transition">Nykaa</a>
                            <a href="${links.amazon}/s?k=fragrance-free+primer" target="_blank" class="bg-yellow-500 text-white text-xs px-2 py-1 rounded-full hover:bg-yellow-600 transition">Amazon</a>
                            <a href="${links.flipkart}/search?q=sensitive%20skin%20mascara" target="_blank" class="bg-blue-600 text-white text-xs px-2 py-1 rounded-full hover:bg-blue-700 transition">Flipkart</a>
                        </div>
                    `;
                    break;
                default:
                    productsHTML = `<p class="text-gray-500">Select your skin type to see product recommendations.</p>`;
            }

            makeupOutput.innerHTML = productsHTML;
        });

    </script>

</body>
</html>

