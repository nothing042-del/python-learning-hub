<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Python Learning Hub</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Python Learning Hub</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#tutorials">Tutorials</a>
            <a href="#playground">Playground</a>
            <a href="#resources">Resources</a>
        </nav>
    </header>
    
    <section id="home">
        <h2>Welcome to Python!</h2>
        <p>Python is a versatile language for beginners. Start your journey here.</p>
        <button onclick="startTutorial()">Get Started</button>
    </section>
    
    <section id="tutorials">
        <h2>Tutorials</h2>
        <div class="lesson">
            <h3>Lesson 1: Hello World</h3>
            <p>Print your first message: <code>print("Hello, World!")</code></p>
        </div>
        <div class="lesson">
            <h3>Lesson 2: Variables</h3>
            <p>Store data: <code>name = "Alice"; print(name)</code></p>
        </div>
        <!-- Add more lessons -->
    </section>
    
    <section id="playground">
        <h2>Code Playground</h2>
        <textarea id="codeInput" placeholder="Type Python code here..."></textarea>
        <button onclick="runCode()">Run Code</button>
        <div id="output"></div>
    </section>
    
    <section id="resources">
        <h2>Resources</h2>
        <ul>
            <li><a href="https://docs.python.org/3/">Official Python Docs</a></li>
            <li><a href="https://www.youtube.com/results?search_query=python+tutorial">YouTube Tutorials</a></li>
            <li><a href="https://www.codecademy.com/learn/learn-python-3">Codecademy Course</a></li>
        </ul>
    </section>
    
    <footer>
        <p>&copy; 2023 Python Learning Hub. Built with HTML/CSS/JS.</p>
    </footer>
    
    <script src="script.js"></script>
</body>
</html>
