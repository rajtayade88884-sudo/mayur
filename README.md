<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mayur S Dhere - Senior Technician</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .card-shadow {
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .hover-lift {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .hover-lift:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 80px rgba(0, 0, 0, 0.4);
        }

        .gradient-text {
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
    </style>
</head>

<body>
    <div class="flex items-center justify-center min-h-screen p-4">
        <div class="w-full max-w-md">
            <!-- Main Card -->
            <div class="bg-white rounded-2xl card-shadow hover-lift overflow-hidden">
                <!-- Header Section -->
                <div class="bg-gradient-to-r from-blue-600 to-purple-600 p-8 text-white text-center">
                    <div class="w-24 h-24 mx-auto mb-4 bg-white rounded-full flex items-center justify-center">
                        <i class="fas fa-user-tie text-3xl text-blue-600"></i>
                    </div>
                    <h1 class="text-3xl font-bold">Mayur S Dhere</h1>
                    <p class="text-blue-100 text-sm mt-1">Senior Technician</p>
                </div>

                <!-- Company Section -->
                <div class="bg-gray-50 px-8 py-4 border-b border-gray-200">
                    <p class="text-center">
                        <span class="text-gray-600 font-semibold">
                            <i class="fas fa-building text-blue-600 mr-2"></i>
                            Mahavitaran
                        </span>
                    </p>
                </div>

                <!-- Contact Section -->
                <div class="p-8">
                    <!-- Phone -->
                    <div class="mb-4">
                        <p class="text-gray-600 text-sm mb-2">
                            <i class="fas fa-phone text-blue-600 mr-2"></i>
                            Phone
                        </p>
                        <a href="tel:+917507068385" class="inline-block w-full">
                            <button
                                class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-4 rounded-lg transition duration-300 flex items-center justify-center gap-2">
                                <i class="fas fa-phone"></i>
                                +91 7507068385
                            </button>
                        </a>
                    </div>

                    <!-- WhatsApp -->
                    <div class="mb-6">
                        <p class="text-gray-600 text-sm mb-2">
                            <i class="fas fa-brands fa-whatsapp text-green-600 mr-2"></i>
                            WhatsApp
                        </p>
                        <a href="https://wa.me/917507068385?text=Hello%20Mayur" target="_blank"
                            rel="noopener noreferrer" class="inline-block w-full">
                            <button
                                class="w-full bg-green-500 hover:bg-green-600 text-white font-semibold py-3 px-4 rounded-lg transition duration-300 flex items-center justify-center gap-2">
                                <i class="fas fa-brands fa-whatsapp"></i>
                                WhatsApp Chat
                            </button>
                        </a>
                    </div>

                    <!-- Divider -->
                    <hr class="my-6 border-gray-300">

                    <!-- Quick Contact Info -->
                    <div class="bg-gray-50 p-4 rounded-lg">
                        <p class="text-xs text-gray-600 font-semibold mb-3">Quick Contact:</p>
                        <div class="flex gap-4 justify-center">
                            <a href="tel:+917507068385" class="text-blue-600 hover:text-blue-700 transition"
                                title="Call">
                                <i class="fas fa-phone-square text-2xl"></i>
                            </a>
                            <a href="https://wa.me/917507068385" target="_blank" rel="noopener noreferrer"
                                class="text-green-600 hover:text-green-700 transition" title="WhatsApp">
                                <i class="fab fa-whatsapp-square text-2xl"></i>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Footer -->
                <div class="bg-gray-100 px-8 py-4 text-center border-t border-gray-200">
                    <p class="text-xs text-gray-500">
                        <i class="fas fa-briefcase text-purple-600 mr-1"></i>
                        Professional Technician Services
                    </p>
                </div>
            </div>

            <!-- Print Button -->
            <div class="text-center mt-6">
                <button onclick="window.print()"
                    class="bg-white hover:bg-gray-100 text-gray-800 font-semibold py-2 px-6 rounded-lg transition duration-300 inline-flex items-center gap-2 card-shadow">
                    <i class="fas fa-print"></i>
                    Print Card
                </button>
            </div>
        </div>
    </div>

    <script>
        // Print styling
        if (window.matchMedia) {
            const mediaQueryList = window.matchMedia('print');
            mediaQueryList.addListener(function (mql) {
                if (mql.matches) {
                    document.body.style.backgroundColor = 'white';
                }
            });
        }
    </script>
</body>

</html>
