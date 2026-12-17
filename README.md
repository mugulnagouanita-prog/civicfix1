from flask import Flask, render_template_string, request, redirect, url_for, session, flash
from werkzeug.security import generate_password_hash, check_password_hash
from werkzeug.utils import secure_filename
import sqlite3
import os
from datetime import datetime

app = Flask(__name__)
app.secret_key = "civicfix-change-this-secret-key"

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DATABASE = os.path.join(BASE_DIR, "database.db")
UPLOAD_FOLDER = os.path.join(BASE_DIR, "static", "uploads")

os.makedirs(UPLOAD_FOLDER, exist_ok=True)

app.config["UPLOAD_FOLDER"] = UPLOAD_FOLDER
app.config["MAX_CONTENT_LENGTH"] = 5 * 1024 * 1024

CATEGORIES = [
    "Road Damage", "Garbage", "Water Leakage",
    "Electricity", "Drainage", "Streetlight", "Other"
]

STATUSES = ["Pending", "In Progress", "Resolved"]

# ---------------- DATABASE ----------------

def get_db():
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    conn = get_db()

    conn.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        password TEXT NOT NULL,
        role TEXT DEFAULT 'citizen'
    )
    """)

    conn.execute("""
    CREATE TABLE IF NOT EXISTS complaints (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        title TEXT NOT NULL,
        category TEXT NOT NULL,
        description TEXT NOT NULL,
        location TEXT NOT NULL,
        latitude TEXT,
        longitude TEXT,
        image TEXT,
        status TEXT DEFAULT 'Pending',
        created_at TEXT NOT NULL
    )
    """)

    admin = conn.execute(
        "SELECT id FROM users WHERE email=?",
        ("admin@civicfix.com",)
    ).fetchone()

    if not admin:
        conn.execute("""
        INSERT INTO users (name,email,password,role)
        VALUES (?,?,?,?)
        """, (
            "Administrator",
            "admin@civicfix.com",
            generate_password_hash("Admin@123"),
            "admin"
        ))

    conn.commit()
    conn.close()


init_db()

# ---------------- COMMON DESIGN ----------------

BASE_HTML = """
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>{{ title }} - CivicFix</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f3f6f9;
    color: #263445;
}

nav {
    background: #123b35;
    color: white;
    padding: 18px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.logo {
    color: #75e0a4;
    font-size: 25px;
    font-weight: bold;
    text-decoration: none;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 7px;
    font-size: 14px;
}

nav a:hover {
    color: #75e0a4;
}

.container {
    width: 92%;
    max-width: 1150px;
    margin: 35px auto;
    min-height: 65vh;
}

.hero {
    background: linear-gradient(120deg,#123b35,#16865e);
    color: white;
    padding: 65px 25px;
    border-radius: 16px;
    text-align: center;
}

.hero h1 {
    font-size: 38px;
}

.btn {
    display: inline-block;
    background: #16a36a;
    color: white;
    padding: 12px 20px;
    border: none;
    border-radius: 7px;
    text-decoration: none;
    cursor: pointer;
    margin: 5px;
}

.btn:hover {
    background: #117b51;
}

.secondary {
    background: #263f58;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    margin: 22px 0;
    box-shadow: 0 3px 15px #0000000c;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(190px,1fr));
    gap: 18px;
}

.stat {
    background: white;
    padding: 23px;
    border-radius: 12px;
    border-left: 5px solid #16a36a;
}

.stat h2 {
    color: #16865e;
    font-size: 30px;
}

form {
    background: white;
    padding: 25px;
    max-width: 700px;
    margin: auto;
    border-radius: 12px;
}

label {
    display: block;
    margin-top: 15px;
    font-weight: bold;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ccd4dc;
    border-radius: 6px;
    margin-top: 6px;
    font-size: 15px;
}

textarea {
    min-height: 110px;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid #ddd;
    text-align: left;
}

th {
    background: #eaf4ef;
}

.table-wrap {
    overflow-x: auto;
}

.status {
    padding: 5px 10px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.Pending {
    background: #fff0c2;
    color: #916000;
}

.In-Progress {
    background: #dcecff;
    color: #165b9b;
}

.Resolved {
    background: #d7f5e1;
    color: #14753b;
}

.alert {
    background: #dff5e7;
    padding: 13px;
    margin-bottom: 15px;
    border-radius: 7px;
}

.error {
    background: #ffe2e2;
    color: #a12c2c;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap: 18px;
    margin-top: 25px;
}

.feature {
    background: white;
    padding: 25px;
    border-radius: 12px;
    text-align: center;
}

.feature span {
    font-size: 35px;
}

.issue-image {
    max-width: 100%;
    max-height: 300px;
    border-radius: 10px;
}

footer {
    background: #123b35;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 45px;
}

@media(max-width:600px) {
    nav {
        justify-content: center;
    }
    nav div {
        text-align: center;
    }
    .hero h1 {
        font-size: 28px;
    }
}
</style>
</head>

<body>

<nav>
<a class="logo" href="/">🏙️ CivicFix</a>

<div>
<a href="/">Home</a>

{% if session.get('user_id') %}
<a href="/report">Report Issue</a>
<a href="/map">Issue Map</a>
<a href="/complaints">My Complaints</a>

{% if session.get('role') == 'admin' %}
<a href="/admin">Admin</a>
{% endif %}

<a href="/logout">Logout</a>

{% else %}
<a href="/login">Login</a>
<a href="/register">Register</a>
{% endif %}
</div>
</nav>

<div class="container">

{% with messages = get_flashed_messages(with_categories=true) %}
{% for category,message in messages %}
<div class="alert {% if category == 'error' %}error{% endif %}">
{{ message }}
</div>
{% endfor %}
{% endwith %}

{{ content|safe }}

</div>

<footer>
<h3>🏙️ CivicFix</h3>
<p>Making our communities cleaner, safer and smarter.</p>
<p>© 2026 CivicFix Mini Project</p>
</footer>

</body>
</html>
"""


def page(title, template, **kwargs):
    content = render_template_string(template, **kwargs)
    return render_template_string(
        BASE_HTML,
        title=title,
        content=content
    )


def login_required():
    if not session.get("user_id"):
        flash("Please login first.", "error")
        return False
    return True


# ---------------- HOME ----------------

HOME_HTML = """
<div class="hero">
<h1>🏙️ Welcome to CivicFix</h1>
<p>Report public problems. Track solutions. Build a better community.</p>

{% if session.get('user_id') %}
<a class="btn" href="/report">Report an Issue</a>
<a class="btn secondary" href="/map">View Issue Map</a>
{% else %}
<a class="btn" href="/register">Get Started</a>
<a class="btn secondary" href="/login">Login</a>
{% endif %}
</div>

<h2 style="text-align:center;margin-top:35px;">Our Services</h2>

<div class="features">
<div class="feature">
<span>🛣️</span>
<h3>Road Problems</h3>
<p>Report potholes and damaged roads.</p>
</div>

<div class="feature">
<span>🗑️</span>
<h3>Garbage Issues</h3>
<p>Report garbage overflow.</p>
</div>

<div class="feature">
<span>💧</span>
<h3>Water Problems</h3>
<p>Report water leakage.</p>
</div>

<div class="feature">
<span>💡</span>
<h3>Streetlights</h3>
<p>Report damaged streetlights.</p>
</div>
</div>
"""


@app.route("/")
def home():
    return page("Home", HOME_HTML)


# ---------------- REGISTER ----------------

REGISTER_HTML = """
<h2 style="text-align:center;">Create Your Account</h2>

<form method="POST">

<label>Full Name</label>
<input name="name" required maxlength="80">

<label>Email Address</label>
<input type="email" name="email" required maxlength="120">

<label>Password</label>
<input type="password" name="password" required minlength="6">

<button class="btn" style="width:100%;margin-top:20px;">Register</button>

<p>Already registered? <a href="/login">Login here</a></p>

</form>
"""


@app.route("/register", methods=["GET","POST"])
def register():

    if request.method == "POST":

        name = request.form.get("name","").strip()
        email = request.form.get("email","").strip().lower()
        password = request.form.get("password","")

        if not name or not email or len(password) < 6:
            flash("Enter valid details. Password must have 6 characters.", "error")
            return redirect(url_for("register"))

        conn = get_db()

        try:
            conn.execute("""
            INSERT INTO users(name,email,password)
            VALUES(?,?,?)
            """, (
                name,
                email,
                generate_password_hash(password)
            ))

            conn.commit()
            flash("Registration successful! Please login.")

        except sqlite3.IntegrityError:
            flash("Email already registered.", "error")

        finally:
            conn.close()

        return redirect(url_for("login"))

    return page("Register", REGISTER_HTML)


# ---------------- LOGIN ----------------

LOGIN_HTML = """
<h2 style="text-align:center;">Login to CivicFix</h2>

<form method="POST">

<label>Email Address</label>
<input type="email" name="email" required>

<label>Password</label>
<input type="password" name="password" required>

<button class="btn" style="width:100%;margin-top:20px;">Login</button>

<p>New user? <a href="/register">Create an account</a></p>

</form>
"""


@app.route("/login", methods=["GET","POST"])
def login():

    if request.method == "POST":

        email = request.form.get("email","").strip().lower()
        password = request.form.get("password","")

        conn = get_db()

        user = conn.execute(
            "SELECT * FROM users WHERE email=?",
            (email,)
        ).fetchone()

        conn.close()

        if user and check_password_hash(user["password"],password):

            session.clear()
            session["user_id"] = user["id"]
            session["name"] = user["name"]
            session["role"] = user["role"]

            flash("Welcome to CivicFix!")

            if user["role"] == "admin":
                return redirect(url_for("admin"))

            return redirect(url_for("home"))

        flash("Invalid email or password.", "error")

    return page("Login", LOGIN_HTML)


# ---------------- LOGOUT ----------------

@app.route("/logout")
def logout():
    session.clear()
    flash("Logged out successfully.")
    return redirect(url_for("home"))


# ---------------- REPORT ISSUE ----------------

REPORT_HTML = """
<h2 style="text-align:center;">📢 Report a Civic Issue</h2>

<form method="POST" enctype="multipart/form-data">

<label>Issue Title</label>
<input name="title" required maxlength="120"
placeholder="Example: Large pothole near bus stand">

<label>Issue Category</label>
<select name="category" required>
<option value="">Select Category</option>
{% for cat in categories %}
<option value="{{ cat }}">{{ cat }}</option>
{% endfor %}
</select>

<label>Description</label>
<textarea name="description" required maxlength="1500"></textarea>

<label>Location / Area</label>
<input name="location" required placeholder="Enter your area">

<label>Latitude</label>
<input name="latitude" id="latitude" placeholder="Latitude">

<label>Longitude</label>
<input name="longitude" id="longitude" placeholder="Longitude">

<button type="button" class="btn secondary"
onclick="getLocation()">📍 Use My Current Location</button>

<label>Upload Problem Photo</label>
<input type="file" name="image" accept=".png,.jpg,.jpeg,.webp">

<button class="btn" style="width:100%;margin-top:20px;">
Submit Complaint
</button>

</form>

<script>
function getLocation() {
    if (!navigator.geolocation) {
        alert("Location is not supported.");
        return;
    }

    navigator.geolocation.getCurrentPosition(
        function(position) {
            document.getElementById("latitude").value =
                position.coords.latitude.toFixed(6);

            document.getElementById("longitude").value =
                position.coords.longitude.toFixed(6);

            alert("Location captured successfully!");
        },
        function() {
            alert("Allow location access in your browser.");
        }
    );
}
</script>
"""


ALLOWED_EXTENSIONS = {"png","jpg","jpeg","webp"}


def allowed_file(filename):
    return (
        "." in filename and
        filename.rsplit(".",1)[1].lower() in ALLOWED_EXTENSIONS
    )


@app.route("/report", methods=["GET","POST"])
def report():

    if not login_required():
        return redirect(url_for("login"))

    if session.get("role") == "admin":
        flash("Admin accounts cannot submit citizen complaints.", "error")
        return redirect(url_for("admin"))

    if request.method == "POST":

        title = request.form.get("title","").strip()
        category = request.form.get("category","")
        description = request.form.get("description","").strip()
        location = request.form.get("location","").strip()
        latitude = request.form.get("latitude","").strip()
        longitude = request.form.get("longitude","").strip()

        if not title or category not in CATEGORIES or not description or not location:
            flash("Please complete all required fields.", "error")
            return redirect(url_for("report"))

        if latitude or longitude:
            try:
                lat = float(latitude)
                lng = float(longitude)

                if not (-90 <= lat <= 90 and -180 <= lng <= 180):
                    raise ValueError

            except ValueError:
                flash("Enter valid latitude and longitude.", "error")
                return redirect(url_for("report"))

        image_name = None
        file = request.files.get("image")

        if file and file.filename:

            if not allowed_file(file.filename):
                flash("Only PNG, JPG, JPEG and WEBP are allowed.", "error")
                return redirect(url_for("report"))

            image_name = datetime.now().strftime("%Y%m%d%H%M%S%f") + "_" + secure_filename(file.filename)
            file.save(os.path.join(UPLOAD_FOLDER,image_name))

        conn = get_db()

        conn.execute("""
        INSERT INTO complaints(
            user_id,title,category,description,
            location,latitude,longitude,image,status,created_at
        )
        VALUES(?,?,?,?,?,?,?,?,?,?)
        """, (
            session["user_id"],
            title,
            category,
            description,
            location,
            latitude,
            longitude,
            image_name,
            "Pending",
            datetime.now().strftime("%d-%m-%Y %H:%M")
        ))

        conn.commit()
        conn.close()

        flash("Complaint submitted successfully!")
        return redirect(url_for("complaints"))

    return page("Report Issue", REPORT_HTML, categories=CATEGORIES)


# ---------------- MY COMPLAINTS ----------------

COMPLAINTS_HTML = """
<h2>📋 {% if is_admin %}All Complaints{% else %}My Complaints{% endif %}</h2>

<div class="card">
<form method="GET" style="padding:0;box-shadow:none;">

<label>Search</label>
<input name="search" value="{{ search }}"
placeholder="Search title or location">

<label>Filter by Status</label>
<select name="status">
<option value="">All Statuses</option>
{% for s in statuses %}
<option value="{{ s }}" {% if selected_status == s %}selected{% endif %}>
{{ s }}
</option>
{% endfor %}
</select>

<button class="btn">Search</button>
<a class="btn secondary" href="/complaints">Clear</a>
</form>
</div>

{% if complaints %}
<div class="table-wrap">
<table>
<tr>
<th>ID</th>
<th>Title</th>
<th>Category</th>
{% if is_admin %}<th>Citizen</th>{% endif %}
<th>Location</th>
<th>Status</th>
<th>Date</th>
<th>Action</th>
</tr>

{% for c in complaints %}
<tr>
<td>#{{ c.id }}</td>
<td>{{ c.title }}</td>
<td>{{ c.category }}</td>
{% if is_admin %}<td>{{ c.citizen }}</td>{% endif %}
<td>{{ c.location }}</td>
<td><span class="status {{ c.status.replace(' ','-') }}">{{ c.status }}</span></td>
<td>{{ c.created_at }}</td>
<td><a href="/complaint/{{ c.id }}">View</a></td>
</tr>
{% endfor %}
</table>
</div>

{% else %}
<div class="card">
<p>No complaints found.</p>
{% if not is_admin %}
<a class="btn" href="/report">Report Your First Issue</a>
{% endif %}
</div>
{% endif %}
"""


@app.route("/complaints")
def complaints():

    if not login_required():
        return redirect(url_for("login"))

    is_admin = session.get("role") == "admin"
    search = request.args.get("search","").strip()
    selected_status = request.args.get("status","")

    conn = get_db()

    query = """
    SELECT c.*,u.name AS citizen
    FROM complaints c
    JOIN users u ON c.user_id=u.id
    WHERE 1=1
    """

    params = []

    if not is_admin:
        query += " AND c.user_id=?"
        params.append(session["user_id"])

    if search:
        query += " AND (c.title LIKE ? OR c.location LIKE ?)"
        params.extend(["%"+search+"%","%"+search+"%"])

    if selected_status in STATUSES:
        query += " AND c.status=?"
        params.append(selected_status)

    query += " ORDER BY c.id DESC"

    results = conn.execute(query,params).fetchall()
    conn.close()

    return page(
        "Complaints",
        COMPLAINTS_HTML,
        complaints=results,
        is_admin=is_admin,
        search=search,
        selected_status=selected_status,
        statuses=STATUSES
    )


# ---------------- COMPLAINT DETAILS ----------------

DETAIL_HTML = """
<div class="card">

<h2>Complaint #{{ c.id }}</h2>
<h3>{{ c.title }}</h3>

<p><b>Category:</b> {{ c.category }}</p>
<p><b>Description:</b> {{ c.description }}</p>
<p><b>Location:</b> {{ c.location }}</p>
<p><b>Reported by:</b> {{ c.citizen }}</p>
<p><b>Date:</b> {{ c.created_at }}</p>

{% if c.latitude and c.longitude %}
<p><b>Coordinates:</b> {{ c.latitude }}, {{ c.longitude }}</p>
<a target="_blank" href="https://www.google.com/maps?q={{ c.latitude }},{{ c.longitude }}">
View on Google Maps
</a>
{% endif %}

{% if c.image %}
<p><b>Problem Photo:</b></p>
<img class="issue-image"
src="{{ url_for('static',filename='uploads/'+c.image) }}">
{% endif %}

<p><b>Status:</b>
<span class="status {{ c.status.replace(' ','-') }}">{{ c.status }}</span>
</p>

{% if is_admin %}
<h3>Update Complaint Status</h3>

<form method="POST" action="/update-status/{{ c.id }}"
style="padding:0;box-shadow:none;">

<select name="status">
{% for s in statuses %}
<option value="{{ s }}" {% if c.status == s %}selected{% endif %}>
{{ s }}
</option>
{% endfor %}
</select>

<button class="btn">Update Status</button>
</form>
{% endif %}

<a class="btn secondary"
href="{% if is_admin %}/admin{% else %}/complaints{% endif %}">
Back
</a>

</div>
"""


@app.route("/complaint/<int:complaint_id>")
def complaint_detail(complaint_id):

    if not login_required():
        return redirect(url_for("login"))

    conn = get_db()

    c = conn.execute("""
    SELECT c.*,u.name AS citizen
    FROM complaints c
    JOIN users u ON c.user_id=u.id
    WHERE c.id=?
    """,(complaint_id,)).fetchone()

    conn.close()

    if not c:
        flash("Complaint not found.","error")
        return redirect(url_for("complaints"))

    is_admin = session.get("role") == "admin"

    if not is_admin and c["user_id"] != session["user_id"]:
        flash("You cannot view another citizen's complaint.","error")
        return redirect(url_for("complaints"))

    return page(
        "Complaint Details",
        DETAIL_HTML,
        c=c,
        is_admin=is_admin,
        statuses=STATUSES
    )


# ---------------- ADMIN DASHBOARD ----------------

ADMIN_HTML = """
<h2>🛠️ Administrator Dashboard</h2>
<p>Welcome, {{ session.get('name') }}!</p>

<div class="cards">

<div class="stat">
<h2>{{ total }}</h2>
<p>Total Complaints</p>
</div>

<div class="stat">
<h2>{{ pending }}</h2>
<p>Pending</p>
</div>

<div class="stat">
<h2>{{ progress }}</h2>
<p>In Progress</p>
</div>

<div class="stat">
<h2>{{ resolved }}</h2>
<p>Resolved</p>
</div>

<div class="stat">
<h2>{{ citizens }}</h2>
<p>Registered Citizens</p>
</div>

</div>

<div class="card">
<h3>Complaint Management</h3>
<a class="btn" href="/complaints">View All Complaints</a>
<a class="btn secondary" href="/map">View Issue Map</a>
</div>

{% if complaints %}
<div class="table-wrap">
<table>
<tr>
<th>ID</th>
<th>Title</th>
<th>Citizen</th>
<th>Category</th>
<th>Location</th>
<th>Status</th>
<th>Action</th>
</tr>

{% for c in complaints %}
<tr>
<td>#{{ c.id }}</td>
<td>{{ c.title }}</td>
<td>{{ c.citizen }}</td>
<td>{{ c.category }}</td>
<td>{{ c.location }}</td>
<td>{{ c.status }}</td>
<td><a href="/complaint/{{ c.id }}">Manage</a></td>
</tr>
{% endfor %}
</table>
</div>
{% endif %}
"""


@app.route("/admin")
def admin():

    if not login_required():
        return redirect(url_for("login"))

    if session.get("role") != "admin":
        flash("Administrator access required.","error")
        return redirect(url_for("home"))

    conn = get_db()

    total = conn.execute("SELECT COUNT(*) FROM complaints").fetchone()[0]
    pending = conn.execute("SELECT COUNT(*) FROM complaints WHERE status='Pending'").fetchone()[0]
    progress = conn.execute("SELECT COUNT(*) FROM complaints WHERE status='In Progress'").fetchone()[0]
    resolved = conn.execute("SELECT COUNT(*) FROM complaints WHERE status='Resolved'").fetchone()[0]
    citizens = conn.execute("SELECT COUNT(*) FROM users WHERE role='citizen'").fetchone()[0]

    recent = conn.execute("""
    SELECT c.*,u.name AS citizen
    FROM complaints c
    JOIN users u ON c.user_id=u.id
    ORDER BY c.id DESC
    LIMIT 20
    """).fetchall()

    conn.close()

    return page(
        "Admin Dashboard",
        ADMIN_HTML,
        total=total,
        pending=pending,
        progress=progress,
        resolved=resolved,
        citizens=citizens,
        complaints=recent
    )


# ---------------- UPDATE STATUS ----------------

@app.route("/update-status/<int:complaint_id>",methods=["POST"])
def update_status(complaint_id):

    if not login_required():
        return redirect(url_for("login"))

    if session.get("role") != "admin":
        flash("Only admin can update status.","error")
        return redirect(url_for("home"))

    status = request.form.get("status")

    if status not in STATUSES:
        flash("Invalid status.","error")
        return redirect(url_for("admin"))

    conn = get_db()

    result = conn.execute(
        "UPDATE complaints SET status=? WHERE id=?",
        (status,complaint_id)
    )

    conn.commit()
    updated = result.rowcount
    conn.close()

    if updated:
        flash("Complaint status updated successfully!")
    else:
        flash("Complaint not found.","error")

    return redirect(url_for("complaint_detail",complaint_id=complaint_id))


# ---------------- INTERACTIVE MAP ----------------

MAP_HTML = """
<h2>🗺️ CivicFix Interactive Complaint Map</h2>

<p>View reported civic problems on the map.</p>

<div class="card">
<div id="map" style="height:500px;width:100%;border-radius:12px;"></div>
</div>

<div class="card">
<h3>Map Legend</h3>
<p>🟡 Pending</p>
<p>🔵 In Progress</p>
<p>🟢 Resolved</p>
<p><b>Total mapped complaints:</b> {{ map_data|length }}</p>
</div>

<link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
const complaints = {{ map_data|tojson }};

const map = L.map('map').setView([20.5937,78.9629],5);

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
    attribution:'&copy; OpenStreetMap contributors',
    maxZoom:19
}).addTo(map);

function safe(value) {
    return String(value ?? "").replace(/[&<>"']/g, function(char) {
        return {
            "&":"&amp;",
            "<":"&lt;",
            ">":"&gt;",
            '"':"&quot;",
            "'":"&#39;"
        }[char];
    });
}

const colors = {
    "Pending":"#e5ae35",
    "In Progress":"#287cc5",
    "Resolved":"#16a36a"
};

const markers = [];

complaints.forEach(function(c) {

    const lat = Number(c.latitude);
    const lng = Number(c.longitude);

    if (!Number.isFinite(lat) || !Number.isFinite(lng) ||
        lat < -90 || lat > 90 || lng < -180 || lng > 180) {
        return;
    }

    const color = colors[c.status] || "#777777";

    const marker = L.circleMarker([lat,lng],{
        radius:10,
        color:color,
        fillColor:color,
        fillOpacity:0.85
    }).addTo(map);

    marker.bindPopup(`
        <h3>${safe(c.title)}</h3>
        <p><b>Category:</b> ${safe(c.category)}</p>
        <p><b>Location:</b> ${safe(c.location)}</p>
        <p><b>Status:</b> ${safe(c.status)}</p>
        <p><b>Complaint ID:</b> #${safe(c.id)}</p>
    `);

    markers.push(marker);
});

if (markers.length > 0) {
    map.fitBounds(
        L.featureGroup(markers).getBounds().pad(0.2)
    );
} else {
    L.popup()
    .setLatLng([20.5937,78.9629])
    .setContent("No complaints with valid coordinates found.")
    .openOn(map);
}
</script>
"""


@app.route("/map")
def issue_map():

    if not login_required():
        return redirect(url_for("login"))

    conn = get_db()

    rows = conn.execute("""
    SELECT id,title,category,location,
           latitude,longitude,status
    FROM complaints
    WHERE latitude IS NOT NULL
      AND longitude IS NOT NULL
      AND TRIM(latitude) != ''
      AND TRIM(longitude) != ''
    ORDER BY id DESC
    """).fetchall()

    conn.close()

    map_data = []

    for c in rows:
        try:
            lat = float(c["latitude"])
            lng = float(c["longitude"])

            if not (-90 <= lat <= 90 and -180 <= lng <= 180):
                continue

            map_data.append({
                "id":c["id"],
                "title":c["title"],
                "category":c["category"],
                "location":c["location"],
                "latitude":lat,
                "longitude":lng,
                "status":c["status"]
            })

        except (ValueError,TypeError):
            continue

    return page(
        "Interactive Map",
        MAP_HTML,
        map_data=map_data
    )


# ---------------- ERROR HANDLING ----------------

@app.errorhandler(413)
def file_too_large(error):
    return page(
        "File Too Large",
        """
        <div class="card">
        <h2>File is too large</h2>
        <p>Upload a photo smaller than 5 MB.</p>
        <a href="/report" class="btn">Go Back</a>
        </div>
        """
    ),413


# ---------------- RUN APPLICATION ----------------

if __name__ == "__main__":
    app.run(debug=True, host="127.0.0.1", port=5000)
