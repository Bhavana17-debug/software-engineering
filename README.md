<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
    <style>
        /* CSS: This makes it look pretty */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background: #2c3e50;
            color: #fff;
            padding: 1rem;
            text-align: center;
        }
        .container {
            width: 80%;
            margin: auto;
            overflow: hidden;
            padding: 2rem;
            background: #fff;
            border-radius: 8px;
            margin-top: 20px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        button {
            background: #e74c3c;
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 5px;
            font-size: 1rem;
        }
        button:hover {
            background: #c0392b;
        }
    </style>
</head>
<body>

    <header>
        <h1>Welcome to My Website</h1>
    </header>

    <div class="container">
        <h2>About This Page</h2>
        <p>This is a simple website created using <strong>HTML, CSS, and JavaScript</strong>. HTML provides the content, CSS provides the style, and JavaScript adds interactivity.</p>
        
        <p>Click the button below to see some "electricity" in action!</p>
        
        <button onclick="greetUser()">Click Me!</button>
        <p id="message"></p>
    </div>

    <script>
        // JavaScript: This adds functionality
        function greetUser() {
            const msgElement = document.getElementById('message');
            msgElement.innerHTML = "Hello! You just ran your first script. 🎉";
            msgElement.style.color = "#27ae60";
            msgElement.style.fontWeight = "bold";
        }
    </script>

</body>
</html>
