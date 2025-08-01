<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documentation: Multimodal Image Analyzer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Style for code blocks */
        pre {
            background-color: #f9fafb; /* gray-50 */
            border: 1px solid #e5e7eb; /* gray-200 */
            border-radius: 0.5rem; /* rounded-lg */
            padding: 1rem;
            overflow-x: auto;
            font-size: 0.875rem; /* text-sm */
            line-height: 1.5;
        }
        code {
            font-family: 'Fira Code', 'Courier New', Courier, monospace;
            background-color: #f3f4f6;
            padding: 0.125rem 0.25rem;
            border-radius: 0.25rem;
            font-size: 0.9em;
        }
        pre code {
            background-color: transparent;
            padding: 0;
            border-radius: 0;
            font-size: 1em;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="flex">
        <!-- Sidebar Navigation -->
        <aside class="sticky top-0 h-screen w-64 bg-white shadow-md p-5 hidden lg:block">
            <h2 class="text-lg font-bold text-gray-900 mb-4">Navigation</h2>
            <nav>
                <ul class="space-y-2">
                    <li><a href="#introduction" class="text-gray-600 hover:text-indigo-600 font-medium">Introduction</a></li>
                    <li><a href="#workflow" class="text-gray-600 hover:text-indigo-600 font-medium">Application Workflow</a></li>
                    <li><a href="#index-html" class="text-gray-600 hover:text-indigo-600 font-medium">index.html</a></li>
                    <li><a href="#app-js" class="text-gray-600 hover:text-indigo-600 font-medium">app.js</a></li>
                </ul>
            </nav>
        </aside>

        <!-- Main Content -->
        <main class="w-full p-6 sm:p-8 lg:p-10">
            <div class="max-w-4xl mx-auto">
                <header class="mb-10 border-b pb-4">
                    <h1 class="text-4xl font-bold text-gray-900">Documentation: Multimodal Image Analyzer</h1>
                    <p class="mt-2 text-lg text-gray-600">A detailed breakdown of the files, architecture, and logic used in the application.</p>
                </header>

                <section id="introduction" class="mb-12">
                     <p class="text-base leading-relaxed">
                        This document provides a detailed breakdown of the HTML and JavaScript files used to create the "Multimodal Image Analyzer" web application. The project consists of a user interface defined in <code>index.html</code> and the application logic controlled by <code>app.js</code>. The goal is to create a simple, intuitive tool that demonstrates the power of multimodal AI by allowing users to ask questions about an image they upload.
                    </p>
                </section>
                
                <!-- Application Workflow Infographic -->
                <section id="workflow" class="mb-12">
                    <h2 class="text-3xl font-semibold text-gray-900 mb-6">Application Workflow</h2>
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                        <div class="flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0 md:space-x-4 text-center">
                            <!-- Step 1: User Input -->
                            <div class="flex flex-col items-center">
                                <div class="bg-indigo-100 text-indigo-600 rounded-full h-16 w-16 flex items-center justify-center">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.121 17.804A13.937 13.937 0 0112 16c2.5 0 4.847.655 6.879 1.804M15 10a3 3 0 11-6 0 3 3 0 016 0zm6 2a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                </div>
                                <p class="mt-2 font-semibold">1. User Upload</p>
                                <p class="text-sm text-gray-500">Uploads an image and asks a question.</p>
                            </div>
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-400 transform md:rotate-0 rotate-90" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" /></svg>
                            <!-- Step 2: JS Processing -->
                            <div class="flex flex-col items-center">
                                <div class="bg-yellow-100 text-yellow-600 rounded-full h-16 w-16 flex items-center justify-center">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" /></svg>
                                </div>
                                <p class="mt-2 font-semibold">2. JS Processing</p>
                                <p class="text-sm text-gray-500">Image is converted to Base64 and an API request is built.</p>
                            </div>
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-400 transform md:rotate-0 rotate-90" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" /></svg>
                            <!-- Step 3: API Call -->
                            <div class="flex flex-col items-center">
                                <div class="bg-sky-100 text-sky-600 rounded-full h-16 w-16 flex items-center justify-center">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z" /></svg>
                                </div>
                                <p class="mt-2 font-semibold">3. Gemini API</p>
                                <p class="text-sm text-gray-500">The model analyzes the image and text together.</p>
                            </div>
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-400 transform md:rotate-0 rotate-90" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" /></svg>
                            <!-- Step 4: Display Result -->
                            <div class="flex flex-col items-center">
                                <div class="bg-green-100 text-green-600 rounded-full h-16 w-16 flex items-center justify-center">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" /></svg>
                                </div>
                                <p class="mt-2 font-semibold">4. Display Result</p>
                                <p class="text-sm text-gray-500">The AI's response is shown to the user.</p>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- index.html Section -->
                <section id="index-html" class="mb-12">
                    <h2 class="text-3xl font-semibold text-gray-900 mb-4">`index.html`: The Application Structure</h2>
                    <p class="mb-6 text-base leading-relaxed">The <code>index.html</code> file defines the user interface and structure of the web page. It uses <strong>Tailwind CSS</strong> for styling, which allows for rapid development by using utility classes directly in the HTML.</p>
                    <h3 class="text-2xl font-semibold text-gray-800 mt-6 mb-3">Key Sections</h3>
                    <div class="space-y-4">
                        <div>
                            <h4 class="text-xl font-medium text-gray-700">&lt;head&gt; Section</h4>
                            <p class="text-gray-600">This section contains metadata and resource links. It loads Tailwind CSS from a CDN for styling and imports the "Inter" font from Google Fonts for a clean, modern typography.</p>
                        </div>
                        <div>
                            <h4 class="text-xl font-medium text-gray-700">&lt;body&gt; Section</h4>
                            <p class="text-gray-600">The body contains all visible content, structured within a responsive card layout. The key interactive elements are given unique IDs (e.g., <code>image-upload</code>, <code>submit-btn</code>) so they can be easily targeted by the JavaScript file.</p>
                        </div>
                    </div>
                </section>

                <!-- app.js Section -->
                <section id="app-js" class="mb-12">
                    <h2 class="text-3xl font-semibold text-gray-900 mb-4">`app.js`: The Application Logic</h2>
                    <p class="mb-6 text-base leading-relaxed">The <code>app.js</code> file controls all the interactive functionality. It listens for user actions, processes the image, communicates with the Gemini API, and updates the page with the results.</p>
                    
                    <h3 class="text-2xl font-semibold text-gray-800 mt-6 mb-3">Core Logic Explained</h3>
                     <div class="space-y-8">
                        <div>
                            <h4 class="text-xl font-medium text-gray-700">1. Image Handling & Base64 Conversion</h4>
                            <p class="text-gray-600 mb-4">When a user uploads an image, the browser's <code>FileReader</code> API is used to read the file. To send the image over the internet via JSON, it must be converted from binary data into a text string. **Base64** is the encoding standard for this. The script creates a Base64 string and strips the metadata prefix (e.g., <code>data:image/png;base64,</code>) to get the raw data the API requires.</p>
                            <div class="bg-white p-4 rounded-lg shadow-sm border border-gray-200 mt-4">
                               <div class="flex items-center justify-around text-center flex-wrap">
                                   <div><p class="font-mono text-sm">Image File</p><p class="text-xs text-gray-500">(.png, .jpg)</p></div>
                                   <div class="text-gray-400 font-sans">&rarr;</div>
                                   <div><p class="font-mono text-sm">FileReader</p><p class="text-xs text-gray-500">(readAsDataURL)</p></div>
                                   <div class="text-gray-400 font-sans">&rarr;</div>
                                   <div><p class="font-mono text-sm">Base64 String</p><p class="text-xs text-gray-500">(for API)</p></div>
                               </div>
                            </div>
                        </div>
                        
                        <div>
                            <h4 class="text-xl font-medium text-gray-700">2. API Communication & Payload</h4>
                            <p class="text-gray-600 mb-4">The <code>callMultimodalModel</code> function constructs a JSON object (the "payload") to send to the Gemini API. This payload must follow a specific structure. The <code>contents</code> array contains a single object with a <code>role</code> of "user" and an array of <code>parts</code>. This `parts` array is what makes it multimodal: it holds both the text question and the Base64 image data.</p>
                            <pre><code class="language-json">{
  "contents": [
    {
      "role": "user",
      "parts": [
        { "text": "What is in this image?" },
        { "inlineData": {
            "mimeType": "image/png",
            "data": "iVBORw0KGgoAAAANSUhEUg..."
          }
        }
      ]
    }
  ]
}</code></pre>
                        </div>

                        <div>
                            <h4 class="text-xl font-medium text-gray-700">3. Asynchronous Operations & Error Handling</h4>
                            <p class="text-gray-600 mb-4">The API call is an **asynchronous** operation; the code doesn't wait for it to finish before moving on. The <code>async/await</code> syntax is used to handle this cleanly. The entire operation is wrapped in a <code>try...catch...finally</code> block:</p>
                             <ul class="list-disc list-inside mt-2 space-y-2 text-gray-600">
                                <li><strong><code>try</code></strong>: The code that might fail (the <code>fetch</code> call) is placed here. If an error occurs, the execution jumps to the <code>catch</code> block.</li>
                                <li><strong><code>catch</code></strong>: Catches any errors (e.g., network failure, API key issue) and displays a user-friendly message. This prevents the application from crashing.</li>
                                <li><strong><code>finally</code></strong>: This code runs regardless of whether the `try` block succeeded or failed. It's used here to re-enable the submit button and hide the spinner, ensuring the UI is always returned to a usable state.</li>
                             </ul>
                        </div>
                    </div>
                </section>
            </div>
        </main>
    </div>

</body>
</html>

