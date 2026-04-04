<h1>⚙️ Local Development Setup</h1>

<p>
  This project is fully containerized using Docker to ensure a consistent and reproducible development environment across all operating systems.
</p>

<p>
  No local installation of PostgreSQL, PostGIS, or GIS libraries is required.
</p>

<hr>

<h2>🧩 Prerequisites</h2>

<ul>
  <li><strong>Git</strong></li>
  <li><strong>Docker</strong></li>
  <li><strong>Docker Compose</strong></li>
</ul>

<p>
  Make sure Docker is installed and running before proceeding.
</p>

<hr>

<h2>🚀 Initial Setup</h2>

<h3>1. Clone the repository</h3>

<pre>
git clone https://github.com/ShimonNavon/rescue-alert-system.git
cd rescue-alert-system
</pre>

<h3>2. Create environment file</h3>

<pre>
cp .env.example .env
</pre>

<p>
  The <code>.env</code> file contains local configuration such as database credentials and Django settings.
</p>

<h3>3. Build and start containers</h3>

<pre>
docker compose up --build
</pre>

<p>
  This will start:
</p>

<ul>
  <li><strong>db</strong> — PostgreSQL with PostGIS</li>
  <li><strong>backend</strong> — Django application</li>
</ul>

<hr>

<h2>🗄️ Database Setup</h2>

<h3>Run migrations</h3>

<pre>
docker compose exec backend python manage.py migrate
</pre>

<p>
  This initializes the database schema.
</p>

<hr>

<h2>🌐 Access the Application</h2>

<p>
  Once running, the backend is available at:
</p>

<pre>
http://127.0.0.1:8000
</pre>

<hr>

<h2>🛠 Common Commands</h2>

<h3>Start containers</h3>

<pre>
docker compose up
</pre>

<h3>Stop containers</h3>

<pre>
docker compose down
</pre>

<h3>Rebuild containers</h3>

<pre>
docker compose up --build
</pre>

<h3>Run Django commands</h3>

<pre>
docker compose exec backend python manage.py &lt;command&gt;
</pre>

<hr>

<h2>🧪 Development Workflow</h2>

<ul>
  <li>Code changes are reflected automatically (volume-mounted)</li>
  <li>No need to restart the container for most changes</li>
  <li>Use <code>docker compose exec backend</code> for management commands</li>
</ul>

<hr>

<h2>🐛 Troubleshooting</h2>

<h3>Reset database</h3>

<pre>
docker compose down -v
docker compose up --build
</pre>

<h3>Check container logs</h3>

<pre>
docker compose logs
</pre>

<h3>Check specific service logs</h3>

<pre>
docker compose logs backend
docker compose logs db
</pre>

<hr>

<h2>🔐 Environment Variables</h2>

<p>
  The <code>.env</code> file is used for local configuration and is <strong>not committed</strong> to the repository.
</p>

<p>
  Use <code>.env.example</code> as a template.
</p>

<ul>
  <li>Do not commit real secrets</li>
  <li>Do not share sensitive credentials</li>
</ul>

<hr>

<h2>🤝 Notes for Contributors</h2>

<p>
  This setup is designed to remove OS-specific issues and make onboarding simple.
</p>

<ul>
  <li>No manual installation of PostgreSQL or GDAL required</li>
  <li>Everything runs through Docker</li>
  <li>Consistent behavior across Mac, Windows, and Linux</li>
</ul>

<p>
  If you encounter issues, please open an issue or ask in the developer group.
</p>