📻 Simple Morse Code Translator

A modern, responsive, and fully interactive web application that translates text to Morse code and vice versa in real-time. Built with a sleek dark-mode user interface, it features audio playback, a custom on-screen Morse keyboard, and clipboard integration.

✨ Features

Bi-directional Translation: Seamlessly switch between translating "Text to Morse" and "Morse to Text" with a single click.

Real-time Conversion: See your translation instantly as you type. No submit buttons required.

Audio Playback: Listen to the generated Morse code! Uses the native Web Audio API to produce accurate, sine-wave beeps with standard Morse timing (dots, dashes, intra-character, and inter-word gaps).

Custom Morse Keyboard: When translating from Morse to Text, a specialized on-screen keyboard appears, allowing you to accurately type dots (.), dashes (-), letter spaces, and word spaces (/) without standard keyboard ambiguity.

Clipboard Integration: Copy your translated Morse code (or text) to your clipboard with one click, featuring a custom, non-intrusive toast notification.

Responsive Design: Beautifully styled with Tailwind CSS, ensuring a perfect layout across desktops, tablets, and mobile devices.

🚀 How to Use (No Setup Required)

This application is built as a completely self-contained, single-file web app. There are no build steps, dependencies to install, or servers to configure.

Download or clone this repository.

Open the index.html file directly in any modern web browser (Chrome, Firefox, Safari, Edge).

To translate to Morse: Type standard text into the left box. Click the Play button on the right to hear it.

To translate to Text: Click the center swap button (arrows). Use the on-screen Morse keyboard that appears on the left to input your Morse code accurately.

🛠️ Technologies Used

HTML5: Semantic structure and layout.

Tailwind CSS: (via CDN) For rapid, modern, and responsive styling.

Vanilla JavaScript (ES6+): For translation logic, state management, and DOM manipulation.

Web Audio API: For synthesizing accurate, click-free Morse code audio beeps.

Lucide Icons: (via CDN) For crisp, scalable vector icons.

Google Fonts: Utilizing Inter for the main UI and JetBrains Mono for distinct Morse code readability.

📝 Morse Code Standard Applied

This translator uses the standard International Morse Code dictionary, supporting:

Standard English alphabet (A-Z)

Numbers (0-9)

Common punctuation (., ?, /, -, etc.)

Word separation using the / character.

