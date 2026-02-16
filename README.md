 <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Interactive Navigation Menu</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        height: 2000px; /* Just to enable scrolling */
    }

    /* Navigation Bar */
    nav {
        position: fixed;
        top: 0;
        width: 100%;
        padding: 15px 30px;
        background-color: transparent;
        transition: 0.3s;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    nav.scrolled {
        background-color: #222;
        box-shadow: 0 2px 10px rgba(0,0,0,0.3);
    }

    /* Menu Items */
    ul {
        list-style: none;
        display: flex;
        gap: 20px;
        margin: 0;
        padding: 0;
    }

    li {
        color: white;
        cursor: pointer;
        transition: 0.3s;
    }

    li:hover {
        color: #00c3ff;
        transform: scale(1.1);
    }

    /* Dummy Content */
    header {
        height: 100vh;
        background: linear-gradient(135deg, #0066ff, #00c3ff);
        display: flex;
        align-items: center;
        justify-content: center;
        color: white;
        font-size: 40px;
    }
</style>
</head>

<body>

<nav id="navbar">
    <div style="color:white;font-weight:bold;">My Website</div>
    <ul>
        <li>Home</li>
        <li>About</li>
        <li>Services</li>
        <li>Contact</li>
    </ul>
</nav>

<header>
    Scroll Down
</header>

<script>
    window.addEventListener("scroll", function() {
        const nav = document.getElementById("navbar");
        if (window.scrollY > 50) {
            nav.classList.add("scrolled");
        } else {
            nav.classList.remove("scrolled");
        }
    });
</script>

</body>
</html>
