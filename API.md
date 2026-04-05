<h1>Rescue Alert API</h1>

<h2>Overview</h2>
<p>
  The Rescue Alert API is designed to manage users, locations, and group-based coordination
  for emergency response scenarios.
</p>

<p>It enables:</p>
<ul>
  <li>Real-time user location tracking</li>
  <li>Group organization of responders</li>
  <li>Retrieval of users and groups for dispatching</li>
</ul>

<h2>Base URL</h2>
<pre><code>http://&lt;your-server&gt;/api/</code></pre>

<h2>Authentication</h2>
<p>
  <em>(Define this later if not implemented yet — JWT / Token / None for now)</em>
</p>

<h2>Endpoints</h2>

<h3>👤 User Endpoints</h3>

<h4>1. Update User Location</h4>
<p><strong>Method:</strong> POST</p>
<p><strong>Path:</strong> <code>/user</code></p>
<p><strong>Description:</strong> Updates the current location of a user.</p>

<p><strong>Request Body Example</strong></p>
<pre><code>{
  "user_id": 1,
  "latitude": 31.7683,
  "longitude": 35.2137
}</code></pre>

<p><strong>Response</strong></p>
<pre><code>{
  "status": "success",
  "message": "Location updated"
}</code></pre>

<h4>2. Get All Users Locations</h4>
<p><strong>Method:</strong> GET</p>
<p><strong>Path:</strong> <code>/user/all</code></p>
<p><strong>Description:</strong> Retrieves the current location of all users.</p>

<p><strong>Response</strong></p>
<pre><code>[
  {
    "user_id": 1,
    "latitude": 31.7683,
    "longitude": 35.2137
  }
]</code></pre>

<h3>👥 Group Endpoints</h3>

<h4>3. Get All Groups</h4>
<p><strong>Method:</strong> GET</p>
<p><strong>Path:</strong> <code>/group</code></p>
<p><strong>Description:</strong> Returns a list of all user groups.</p>

<p><strong>Response</strong></p>
<pre><code>[
  {
    "group_id": 1,
    "name": "Medical Team"
  }
]</code></pre>

<h4>4. Get Users in a Specific Group</h4>
<p><strong>Method:</strong> GET</p>
<p><strong>Path:</strong> <code>/group</code></p>
<p><strong>Description:</strong> Retrieves users belonging to a specific group.</p>

<p><strong>⚠️ Note:</strong> This endpoint likely needs a query parameter (not defined yet).</p>

<p><strong>Suggested Format</strong></p>
<pre><code>GET /group?group_id=1</code></pre>

<p><strong>Response</strong></p>
<pre><code>[
  {
    "user_id": 1,
    "name": "John Doe"
  }
]</code></pre>

<h4>5. Add User to Group</h4>
<p><strong>Method:</strong> POST</p>
<p><strong>Path:</strong> <code>/group</code></p>
<p><strong>Description:</strong> Adds a user to a group.</p>

<p><strong>Request Body</strong></p>
<pre><code>{
  "user_id": 1,
  "group_id": 2
}</code></pre>

<p><strong>Response</strong></p>
<pre><code>{
  "status": "success",
  "message": "User added to group"
}</code></pre>