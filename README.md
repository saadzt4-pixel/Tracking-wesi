# Tracking-wesi
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#007bff">
    <title>Mobile Visitor Tracker</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="manifest" href="manifest.json">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>📱</text></svg>">
</head>
<body>
    <div class="container">
        <h1>Mobile Tracker</h1>
        <p>Track visits on your phone!</p>
        <div id="counter">Visits: <span id="count">0</span></div>
        <button id="resetBtn">Reset</button>
    </div>
    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(to bottom, #007bff, #0056b3);
    color: white;
    margin: 0;
    padding: 20px;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.container {
    background: rgba(255, 255, 255, 0.1);
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    max-width: 90vw; /* Fits small screens */
    width: 100%;
}

h1 {
    font-size: 2em; /* Larger for mobile readability */
    margin-bottom: 10px;
}

p {
    font-size: 1.2em;
    margin-bottom: 20px;
}

#counter {
    font-size: 1.8em;
    margin: 20px 0;
    font-weight: bold;
}

button {
    padding: 15px 30px; /* Bigger for touch */
    background-color: #28a745;
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1.2em;
    cursor: pointer;
    margin-top: 20px;
    width: 100%; /* Full width on mobile */
    max-width: 200px;
}

button:hover, button:active {
    background-color: #218838;
}
const countElement = document.getElementById('count');
const resetBtn = document.getElementById('resetBtn');

function getCount() {
    return parseInt(localStorage.getItem('visitorCount')) || 0;
}

function setCount(count) {
    localStorage.setItem('visitorCount', count);
}

let currentCount = getCount() + 1;
setCount(currentCount);
countElement.textContent = currentCount;

resetBtn.addEventListener('click', () => {
    setCount(0);
    countElement.textContent = 0;
});
{
    "name": "Mobile Visitor Tracker",
    "short_name": "Tracker",
    "description": "Track visits on your phone",
    "start_url": "/index.html",
    "display": "standalone",
    "background_color": "#007bff",
    "theme_color": "#007bff",
    "icons": [
        {
            "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>📱</text></svg>",
            "sizes": "192x192",
            "type": "image/svg+xml"
        }
    ]
}
