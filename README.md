# Aipalmreader
You can learn about your future by your hands
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI Palm Reader</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    // Configure Tailwind for dark mode
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
        },
      },
    }
  </script>
  <!-- Set base styles -->
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
    /* Simple prose styles for the output */
    .prose {
      line-height: 1.6;
    }
    .prose p {
      margin-bottom: 1rem;
    }
    /* Animation for the loader */
    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .animate-spin {
      animation: spin 1s linear infinite;
    }
  </style>
</head>
<body class="bg-gray-900 text-white min-h-screen p-4 flex justify-center">

  <div class="w-full max-w-2xl mx-auto">
    <!-- --- Header --- -->
    <header class="text-center p-6">
      <h1 class="text-4xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-500">
        AI Palm Reader
      </h1>
      <p class="text-gray-300 text-lg mt-2">
        Upload a photo of your hand to reveal your destiny!
      </p>
    </header>

    <!-- --- Main Content Area --- -->
    <main class="bg-gray-800 rounded-lg shadow-2xl p-6 md:p-8">
      
      <!-- --- Image Upload Section --- -->
      <div class="flex flex-col items-center">
        <label
          id="upload-label"
          for="image-upload"
          class="cursor-pointer flex flex-col items-center justify-center w-full h-64 border-2 border-dashed border-gray-600 rounded-lg bg-gray-700 hover:bg-gray-600 transition-colors"
        >
          <!-- This part will be updated by JS -->
          <div id="upload-prompt" class="flex flex-col items-center justify-center text-gray-400">
            <!-- Upload Icon SVG -->
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-12 h-12 mb-3">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
              <polyline points="17 8 12 3 7 8" />
              <line x1="12" x2="12" y1="3" y2="15" />
            </svg>
            <span class="font-semibold">Click to upload</span>
            <span class="text-sm">or drag and drop your palm image</span>
          </div>
          <img id="image-preview" src="" alt="Palm preview" class="object-contain h-full w-full rounded-lg hidden" />
        </label>
        <input
          id="image-upload"
          type="file"
          accept="image/*"
          class="hidden"
        />
      </div>

      <!-- --- Analyze Button --- -->
      <div class="mt-6 text-center">
        <button
          id="analyze-button"
          disabled
          class="w-full md:w-auto px-8 py-3 bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold rounded-lg shadow-lg hover:from-purple-600 hover:to-pink-600 transition-all duration-300 ease-in-out disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center mx-auto"
        >
          <!-- Button content will be updated by JS -->
          <span id="button-content">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 mr-2 inline-block"><path d="m21.64 3.64-1.28-1.28a1.21 1.21 0 0 0-1.72 0L11.8 8.88l5.29 5.29 6.83-6.83a1.21 1.21 0 0 0 0-1.7Z" /><path d="m14 10-3.12 3.12a3 3 0 0 0 0 4.24l1.77 1.77a3 3 0 0 0 4.24 0L20 16" /><path d="m9 11 1 1" /><path d="m3 21 2-2" /><path d="m18 6 1 1" /></svg>
            Read My Palm
          </span>
          <span id="loading-content" class="hidden">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 mr-2 inline-block animate-spin"><path d="M21 12a9 9 0 1 1-6.219-8.56" /></svg>
            Analyzing...
          </span>
        </button>
      </div>

      <!-- --- Error Display --- -->
      <div id="error-display" class="hidden mt-6 p-4 bg-red-900 border border-red-700 text-red-100 rounded-lg items-center">
        <!-- Error Icon SVG -->
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 mr-3 inline-block flex-shrink-0"><path d="m21.73 18-8-14a2 2 0 0 0-3.46 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z" /><line x1="12" x2="12" y1="9" y2="13" /><line x1="12" x2="12.01" y1="17" y2="17" /></svg>
        <span id="error-text"></span>
      </div>

      <!-- --- Analysis Result Section --- -->
      <div id="analysis-section" class="hidden mt-8 pt-6 border-t border-gray-700">
        <h2 class="text-2xl font-semibold text-center mb-4 text-transparent bg-clip-text bg-gradient-to-r from-purple-300 to-pink-400">
          Your Reading
        </h2>
        <div id="analysis-text" class="prose max-w-none text-gray-200 whitespace-pre-wrap">
        </div>
      </div>
    </main>
  </div>

  <!-- --- JAVASCRIPT LOGIC --- -->
  <script type="module">
    // --- State Variables ---
    let imageFile = null;
    let imageBase64 = null;
    let isLoading = false;
    
    const API_KEY = ""; // Keep this empty as per instructions
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${API_KEY}`;

    // --- DOM Element References ---
    const imageUpload = document.getElementById('image-upload');
    const uploadPrompt = document.getElementById('upload-prompt');
    const imagePreview = document.getElementById('image-preview');
    const analyzeButton = document.getElementById('analyze-button');
    const buttonContent = document.getElementById('button-content');
    const loadingContent = document.getElementById('loading-content');
    const errorDisplay = document.getElementById('error-display');
    const errorText = document.getElementById('error-text');
    const analysisSection = document.getElementById('analysis-section');
    const analysisText = document.getElementById('analysis-text');

    // --- Event Listeners ---
    imageUpload.addEventListener('change', handleImageChange);
    analyzeButton.addEventListener('click', handleAnalyze);

    // --- State Management & Rendering ---
    
    /** Updates the button and loading state */
    function setLoading(loading) {
      isLoading = loading;
      if (isLoading) {
        analyzeButton.disabled = true;
        buttonContent.classList.add('hidden');
        loadingContent.classList.remove('hidden');
      } else {
        analyzeButton.disabled = !imageFile;
        buttonContent.classList.remove('hidden');
        loadingContent.classList.add('hidden');
      }
    }

    /** Displays an error message */
    function setError(message) {
      if (message) {
        errorText.textContent = message;
        errorDisplay.classList.remove('hidden');
        errorDisplay.classList.add('flex'); // 'flex' to align icon
      } else {
        errorDisplay.classList.add('hidden');
        errorDisplay.classList.remove('flex');
      }
    }

    /** Displays the analysis text */
    function setAnalysis(text) {
      if (text) {
        // Convert newlines to <br> tags for proper rendering in HTML
        analysisText.innerHTML = text.replace(/\n/g, '<br>');
        analysisSection.classList.remove('hidden');
      } else {
        analysisSection.classList.add('hidden');
      }
    }
    
    /** Handles file input */
    function handleImageChange(e) {
      const file = e.target.files[0];
      if (file) {
        imageFile = file;
        setAnalysis("");
        setError(null);

        // Display image preview
        const previewUrl = URL.createObjectURL(file);
        imagePreview.src = previewUrl;
        imagePreview.classList.remove('hidden');
        uploadPrompt.classList.add('hidden');

        // Convert to base64 for API
        const reader = new FileReader();
        reader.onloadend = () => {
          const base64String = reader.result.replace("data:", "").replace(/^.+,/, "");
          imageBase64 = base64String;
          analyzeButton.disabled = false;
        };
        reader.readAsDataURL(file);
      }
    }

    /** Implements exponential backoff for API retries */
    async function fetchWithBackoff(url, options, retries = 3, delay = 1000) {
      try {
        const response = await fetch(url, options);
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        return response.json();
      } catch (err) {
        if (retries > 0) {
          await new Promise(res => setTimeout(res, delay));
          return fetchWithBackoff(url, options, retries - 1, delay * 2);
        } else {
          throw err;
        }
      }
    }

    /** Handles the "Analyze" button click */
    async function handleAnalyze() {
      if (!imageBase64) {
        setError("Please upload an image first.");
        return;
      }

      setLoading(true);
      setAnalysis("");
      setError(null);

      const prompt = `
        You are a wise and insightful palm reader (astrologer). 
        A user has provided you with an image of their palm.
        Analyze the lines (heart line, head line, life line) and mounts on the palm.
        Provide a positive, entertaining, and insightful palm reading.
        Keep the reading to a few paragraphs.
      `;

      const payload = {
        contents: [
          {
            role: "user",
            parts: [
              { text: prompt },
              {
                inlineData: {
                  mimeType: imageFile.type,
                  data: imageBase64,
                },
              },
            ],
          },
        ],
      };

      try {
        const result = await fetchWithBackoff(API_URL, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        
        const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
        if (text) {
          setAnalysis(text);
        } else {
          setError("Could not get a valid analysis. The response might be empty or blocked.");
        }
      } catch (err) {
        console.error("API call failed:", err);
        setError("An error occurred while analyzing the palm. Please try again.");
      } finally {
        setLoading(false);
      }
    }
  </script>
</body>
</html>

