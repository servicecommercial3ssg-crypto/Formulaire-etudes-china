<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Study Abroad Scholarship Eligibility</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        
        :root {
            --primary-blue: #1E3A8A;
            --premium-gold: #D4AF37;
            --soft-gold: #FDF6E3;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }

        .gradient-bg {
            background: linear-gradient(135deg, var(--primary-blue) 0%, #1e40af 100%);
        }

        .gold-button {
            background-color: var(--premium-gold);
            transition: all 0.3s ease;
        }

        .gold-button:hover {
            background-color: #b8962e;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(212, 175, 55, 0.3);
        }

        .step-transition {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .progress-bar {
            height: 6px;
            background: #e2e8f0;
            border-radius: 3px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--premium-gold);
            transition: width 0.5s ease;
        }

        .input-focus:focus {
            outline: none;
            border-color: var(--premium-gold);
            box-shadow: 0 0 0 2px rgba(212, 175, 55, 0.2);
        }

        .option-card {
            border: 2px solid #e2e8f0;
            transition: all 0.2s ease;
            cursor: pointer;
        }

        .option-card:hover {
            border-color: var(--premium-gold);
            background-color: var(--soft-gold);
        }

        .option-card.selected {
            border-color: var(--premium-gold);
            background-color: var(--soft-gold);
        }

        .trust-badge {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(4px);
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-4">

    <div id="app" class="w-full max-w-xl bg-white rounded-3xl shadow-2xl overflow-hidden relative min-h-[600px] flex flex-col">
        
        <!-- Header / Progress -->
        <div id="form-header" class="hidden p-6 border-b border-gray-100">
            <div class="flex justify-between items-center mb-4">
                <span class="text-sm font-semibold text-blue-900" id="step-label">Étape 1 sur 8</span>
                <span class="text-xs text-gray-400"><i class="fas fa-lock mr-1"></i> Données sécurisées</span>
            </div>
            <div class="progress-bar">
                <div id="progress-fill" class="progress-fill" style="width: 10%"></div>
            </div>
        </div>

        <!-- Content Area -->
        <div class="flex-grow flex flex-col justify-center p-8 md:p-12" id="main-content">
            <!-- Steps will be injected here -->
        </div>

        <!-- Footer Trust Elements -->
        <div id="footer-trust" class="p-4 bg-gray-50 text-center border-t border-gray-100">
            <p class="text-xs text-gray-500 font-medium tracking-wide uppercase">
                <i class="fas fa-check-circle text-green-500 mr-1"></i> Approuvé par +500 étudiants algériens en 2023
            </p>
        </div>
    </div>

    <script>
        const formData = {};
        let currentStep = 0;

        const steps = [
            {
                id: 'welcome',
                type: 'welcome',
                title: "Start Your Study Abroad Journey Today 🎓",
                subtitle: "Check your eligibility for scholarships in 2 minutes.",
                cta: "Start Now",
                isFullWidth: true
            },
            {
                id: 'personal',
                title: "Let's get to know you 👤",
                fields: [
                    { name: 'name', label: 'Full Name', type: 'text', placeholder: 'Ex: Mohamed Alami' },
                    { name: 'age', label: 'Age', type: 'number', placeholder: 'Ex: 21' },
                    { name: 'location', label: 'Country & City', type: 'text', placeholder: 'Ex: Algeria, Algiers' }
                ]
            },
            {
                id: 'contact',
                title: "How can we reach you? 📱",
                fields: [
                    { name: 'whatsapp', label: 'WhatsApp Number', type: 'tel', placeholder: '+213 ...' },
                    { name: 'email', label: 'Email Address', type: 'email', placeholder: 'your@email.com' }
                ]
            },
            {
                id: 'academic',
                title: "Your Academic Background 🎓",
                fields: [
                    { name: 'last_diploma', label: 'Last Diploma', type: 'text', placeholder: 'Ex: Baccalaureate, License...' },
                    { name: 'grade', label: 'Average Grade', type: 'text', placeholder: 'Ex: 14.50/20' },
                    { name: 'field', label: 'Field of Study', type: 'text', placeholder: 'Ex: Engineering, Business...' }
                ]
            },
            {
                id: 'project',
                title: "Your Dream Destination 🌍",
                fields: [
                    { name: 'destination', label: 'Desired Country', type: 'select', options: ['China 🇨🇳', 'Europe 🇪🇺', 'Turkey 🇹🇷', 'Other'] },
                    { name: 'intake', label: 'When do you want to start?', type: 'select', options: ['Sept 2024', 'Feb 2025', 'Later'] }
                ]
            },
            {
                id: 'motivation',
                title: "The 'Why' Factor ❤️",
                fields: [
                    { name: 'why', label: 'Why do you want to study abroad?', type: 'textarea', placeholder: 'Tell us about your ambition...' }
                ]
            },
            {
                id: 'finance',
                title: "Financial Planning 💰",
                fields: [
                    { name: 'budget', label: 'Budget for application support', type: 'options', options: ['Low Budget', 'Medium Budget', 'High Budget'] },
                    { name: 'sponsor', label: 'Who will finance your studies?', type: 'options', options: ['Family', 'Self-funded', 'Sponsor'] }
                ]
            },
            {
                id: 'readiness',
                title: "Document Readiness 📄",
                fields: [
                    { name: 'passport', label: 'Do you have a valid passport?', type: 'options', options: ['Yes', 'No'] },
                    { name: 'language', label: 'Language certificate (IELTS/TCF)?', type: 'options', options: ['Yes', 'No', 'Not yet'] }
                ]
            },
            {
                id: 'qualification',
                title: "Final Verification ⚡",
                fields: [
                    { name: 'help', label: 'Are you willing to pay for professional assistance if accepted?', type: 'options', options: ['Yes, I want expert help', 'I want to try alone'] }
                ]
            },
            {
                id: 'final',
                type: 'success',
                title: "🎉 You are eligible!",
                subtitle: "Based on your profile, we have 3 scholarship opportunities for you.",
                cta: "Submit & Get Contacted on WhatsApp",
                urgency: "Only 5 spots left for the next intake!"
            }
        ];

        function renderStep() {
            const step = steps[currentStep];
            const mainContent = document.getElementById('main-content');
            const header = document.getElementById('form-header');
            
            // Handle Header Visibility
            if (step.type === 'welcome' || step.type === 'success') {
                header.classList.add('hidden');
            } else {
                header.classList.remove('hidden');
                updateProgress();
            }

            let html = '';

            if (step.type === 'welcome') {
                html = `
                    <div class="text-center step-transition">
                        <div class="mb-6 inline-block p-4 rounded-full bg-blue-50 text-blue-900 text-4xl">
                            🎓
                        </div>
                        <h1 class="text-3xl font-bold text-blue-900 mb-4">${step.title}</h1>
                        <p class="text-lg text-gray-600 mb-8">${step.subtitle}</p>
                        <button onclick="nextStep()" class="gold-button w-full py-4 rounded-xl text-white font-bold text-lg">
                            ${step.cta} <i class="fas fa-arrow-right ml-2"></i>
                        </button>
                        <p class="mt-6 text-sm text-gray-400">Takes only 2 minutes • Free eligibility check</p>
                    </div>
                `;
            } else if (step.type === 'success') {
                html = `
                    <div class="text-center step-transition">
                        <div class="mb-6 text-6xl">✨</div>
                        <h1 class="text-3xl font-bold text-blue-900 mb-2">${step.title}</h1>
                        <p class="text-lg text-gray-600 mb-6">${step.subtitle}</p>
                        <div class="bg-yellow-50 border border-yellow-200 p-4 rounded-lg mb-8">
                            <p class="text-yellow-800 font-semibold italic">⚠️ ${step.urgency}</p>
                        </div>
                        <button onclick="handleSubmit()" class="gold-button w-full py-4 rounded-xl text-white font-bold text-lg flex items-center justify-center">
                            <i class="fab fa-whatsapp mr-2 text-2xl"></i> ${step.cta}
                        </button>
                    </div>
                `;
            } else {
                html = `<h2 class="text-2xl font-bold text-blue-900 mb-6">${step.title}</h2>`;
                step.fields.forEach(field => {
                    html += `<div class="mb-5">`;
                    html += `<label class="block text-sm font-semibold text-gray-700 mb-2">${field.label}</label>`;
                    
                    if (field.type === 'options') {
                        html += `<div class="grid grid-cols-1 gap-3">`;
                        field.options.forEach(opt => {
                            const isSelected = formData[field.name] === opt;
                            html += `
                                <div onclick="selectOption('${field.name}', '${opt}')" 
                                     class="option-card p-4 rounded-xl font-medium ${isSelected ? 'selected' : ''}"
                                     id="opt-${field.name}-${opt}">
                                    ${opt}
                                </div>`;
                        });
                        html += `</div>`;
                    } else if (field.type === 'select') {
                        html += `
                            <select onchange="updateData('${field.name}', this.value)" class="w-full p-4 rounded-xl border-2 border-gray-100 input-focus bg-gray-50">
                                <option value="">Select option...</option>
                                ${field.options.map(o => `<option value="${o}" ${formData[field.name] === o ? 'selected' : ''}>${o}</option>`).join('')}
                            </select>`;
                    } else if (field.type === 'textarea') {
                        html += `<textarea oninput="updateData('${field.name}', this.value)" class="w-full p-4 rounded-xl border-2 border-gray-100 input-focus bg-gray-50 h-32" placeholder="${field.placeholder}">${formData[field.name] || ''}</textarea>`;
                    } else {
                        html += `<input type="${field.type}" oninput="updateData('${field.name}', this.value)" value="${formData[field.name] || ''}" class="w-full p-4 rounded-xl border-2 border-gray-100 input-focus bg-gray-50" placeholder="${field.placeholder}">`;
                    }
                    html += `</div>`;
                });
                html += `
                    <div class="mt-8 flex gap-3">
                        ${currentStep > 1 ? `<button onclick="prevStep()" class="w-1/3 py-4 rounded-xl text-gray-500 font-semibold border-2 border-gray-100 hover:bg-gray-50">Back</button>` : ''}
                        <button onclick="nextStep()" class="flex-grow py-4 rounded-xl gold-button text-white font-bold">Continue</button>
                    </div>
                `;
            }

            mainContent.innerHTML = html;
        }

        function updateData(name, value) {
            formData[name] = value;
        }

        function selectOption(name, value) {
            formData[name] = value;
            renderStep(); // Refresh to show selected state
        }

        function nextStep() {
            if (currentStep < steps.length - 1) {
                currentStep++;
                renderStep();
            }
        }

        function prevStep() {
            if (currentStep > 0) {
                currentStep--;
                renderStep();
            }
        }

        function updateProgress() {
            const totalSteps = steps.length - 2; // Exclude welcome and success
            const activeStep = currentStep;
            const percentage = (activeStep / (steps.length - 1)) * 100;
            document.getElementById('progress-fill').style.width = `${percentage}%`;
            document.getElementById('step-label').innerText = `Étape ${currentStep} sur ${steps.length - 1}`;
        }

        function handleSubmit() {
            console.log("Final Form Data:", formData);
            // Simulate WhatsApp redirect
            const message = `Hello, I've checked my eligibility for a scholarship. My name is ${formData.name}. I am interested in ${formData.destination}.`;
            const whatsappUrl = `https://wa.me/213000000000?text=${encodeURIComponent(message)}`;
            
            const btn = event.currentTarget;
            btn.innerHTML = '<i class="fas fa-circle-notch animate-spin mr-2"></i> Sending...';
            
            setTimeout(() => {
                window.location.href = whatsappUrl;
            }, 1500);
        }

        // Initial Render
        renderStep();
    </script>
</body>
</html>
