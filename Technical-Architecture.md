<h2>🏗️ System Architecture</h2>

<p>
  This system is designed as a modular, scalable, and geo-aware platform for real-time emergency response coordination.
</p>

<h3>High-Level Components</h3>

<ul>
  <li>
    <strong>Mobile App (Flutter)</strong><br>
    Used by volunteers to receive alerts, share location, and respond.
  </li>
  <li>
    <strong>Backend API (Django + DRF)</strong><br>
    Handles business logic, alert management, and dispatch coordination.
  </li>
  <li>
    <strong>Database (PostgreSQL + PostGIS)</strong><br>
    Stores alerts and volunteer locations with geospatial capabilities.
  </li>
  <li>
    <strong>Notification Service (FCM)</strong><br>
    Sends real-time push notifications to nearby volunteers.
  </li>
</ul>