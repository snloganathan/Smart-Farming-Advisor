<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Farming Advisor | Sustainable Agriculture</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Merriweather:wght@300;400;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        leaf: {
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            500: '#22c55e',
                            600: '#16a34a',
                            700: '#15803d',
                            800: '#166534',
                            900: '#14532d',
                        },
                        earth: {
                            100: '#f5f5f4',
                            800: '#44403c',
                            900: '#292524',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Merriweather', 'serif'],
                    }
                }
            }
        }
    </script>

    <style>
        html { scroll-behavior: smooth; }
        .fade-in { opacity: 0; transform: translateY(20px); animation: fadeIn 0.8s ease-out forwards; }
        @keyframes fadeIn { to { opacity: 1; transform: translateY(0); }}
        .delay-100 { animation-delay: 0.1s; }
        .delay-200 { animation-delay: 0.2s; }
        .delay-300 { animation-delay: 0.3s; }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-earth-100 text-earth-800 font-sans antialiased selection:bg-leaf-200">

    <!-- Navigation -->
    <!-- (unchanged for brevity) -->

    <!-- Advisor Section Fixing JS error -->

    <script>
        // --- Corrected Crop Rendering Logic ---

        document.getElementById('crop-form').addEventListener('submit', function(e) {
            e.preventDefault();

            const soil = document.getElementById('soil').value;
            const season = document.getElementById('season').value;
            const water = document.getElementById('water').value;

            if (!soil || !season || !water) {
                alert("Please select all fields to get a recommendation.");
                return;
            }

            const recommendations = cropsDB.filter(crop => {
                const soilMatch = crop.soil.includes(soil);
                const seasonMatch = crop.season.includes(season);

                let waterMatch = false;
                if (water === 'high') waterMatch = true;
                if (water === 'medium' && (crop.water.includes('medium') || crop.water.includes('low'))) waterMatch = true;
                if (water === 'low' && crop.water.includes('low')) waterMatch = true;

                return soilMatch && seasonMatch && waterMatch;
            });

            const resultContainer = document.getElementById('results-content');
            const placeholder = document.getElementById('results-placeholder');
            const list = document.getElementById('recommendation-list');

            placeholder.classList.add('hidden');
            resultContainer.classList.remove('hidden');
            list.innerHTML = "";

            if (recommendations.length === 0) {
                list.innerHTML = `
                    <div class="text-center p-4 bg-orange-50 rounded-lg border border-orange-100">
                        <p class="text-orange-800 font-medium">No exact matches found.</p>
                        <p class="text-sm text-orange-600 mt-1">Try adjusting the water level or season.</p>
                    </div>`;
                return;
            }

            recommendations.forEach((crop, index) => {
                const card = document.createElement('div');
                card.className = "flex items-start p-4 bg-leaf-50 rounded-xl border border-leaf-100 hover:shadow-md transition transform";
                card.style.animationDelay = `${index * 100}ms`;

                card.innerHTML = `
                    <div class="flex-shrink-0 w-12 h-12 bg-white rounded-full flex items-center justify-center text-leaf-600 shadow-sm mr-4">
                        <i class="fa-solid ${crop.icon} text-xl"></i>
                    </div>
                    <div>
                        <h4 class="text-lg font-bold text-leaf-900">${crop.name}</h4>
                        <p class="text-xs font-semibold text-leaf-600 uppercase tracking-wider mb-1">
                            <i class="fa-solid fa-droplet opacity-70"></i> ${crop.water[0]} Water
                        </p>
                        <p class="text-sm text-gray-600 leading-snug mt-2">
                            <span class="font-bold text-leaf-700"><i class="fa-solid fa-leaf"></i> Eco Tip:</span> ${crop.tip}
                        </p>
                    </div>`;

                list.appendChild(card);
            });
        });
    </script>

</body>
</html>
# Smart-Farming-Advisor
