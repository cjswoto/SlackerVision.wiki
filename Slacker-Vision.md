<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WebRTC Video Chat with Flask &amp; Socket.IO</h1>
<h2>Overview</h2>
<p>This is a <strong>WebRTC-based video chat application</strong> that allows real-time video calls between two users. It uses <strong>Flask</strong> as the backend, <strong>Flask-SocketIO</strong> for WebRTC signaling, and <strong>aiortc</strong> for peer-to-peer video streaming.</p>
<h2>Features</h2>
<ul>
<li><strong>Real-time Video Calls</strong>: Uses WebRTC for peer-to-peer video streaming.</li>
<li><strong>Flask-SocketIO Signaling</strong>: Manages WebRTC session setup (offer/answer, ICE candidates).</li>
<li><strong>Auto Webcam Access</strong>: Requests permission for camera and microphone.</li>
<li><strong>Simple UI</strong>: Click "Start" to begin a call.</li>
<li><strong>Runs in Browser</strong>: No additional software needed.</li>
</ul>
<h2>Installation</h2>
<h3><strong>1. Install Dependencies</strong></h3>
<p>Ensure you have Python installed, then run:</p>
<pre><code class="language-sh">pip install flask flask-socketio eventlet aiortc opencv-python
</code></pre>
<h3><strong>2. Clone the Repository</strong></h3>
<pre><code class="language-sh">git clone https://github.com/yourusername/webrtc-video-chat.git
cd webrtc-video-chat
</code></pre>
<h3><strong>3. Run the Server</strong></h3>
<pre><code class="language-sh">python server.py
</code></pre>
<h3><strong>4. Open the Web Application</strong></h3>
<ul>
<li>Open your browser and go to:
<pre><code>http://localhost:5000
</code></pre>
</li>
<li>Click <strong>Start</strong> to begin a video call.</li>
</ul>
<h2>How It Works</h2>
<h3><strong>1. Establishing a WebRTC Connection</strong></h3>
<ol>
<li>The user opens <code inline="">index.html</code>, which requests webcam access.</li>
<li>Clicking "Start" creates a <strong>WebRTC peer connection</strong>.</li>
<li>The browser sends an <strong>offer (SDP)</strong> to the Flask server via WebSocket (<code inline="">socket.emit('offer')</code>).</li>
<li>The server responds with an <strong>answer (SDP)</strong>.</li>
<li>Both peers exchange <strong>ICE candidates</strong> via WebSockets to establish a direct connection.</li>
<li>Once connected, video streams are exchanged between peers.</li>
</ol>
<h3><strong>2. WebRTC Signaling Steps</strong></h3>

Step | Action
-- | --
Offer | Browser sends WebRTC session offer to server
Answer | Server sends WebRTC session answer back to browser
ICE Candidates | Both peers exchange network connection details
Live Video | Once ICE negotiation is complete, the video is streamed


<h2>File Structure</h2>
<pre><code class="language-plaintext">webrtc-video-chat/
│── static/               # Frontend assets
│   ├── index.html       # Main UI page
│── server.py            # Flask backend with WebRTC signaling
│── requirements.txt     # Python dependencies
│── README.md            # Documentation
</code></pre>
<h2>Limitations</h2>
<ul>
<li><strong>One-to-one calls only</strong> (no group video chat yet).</li>
<li><strong>No STUN/TURN servers</strong> (connections might fail behind firewalls).</li>
<li><strong>No UI controls</strong> for ending the call or muting audio/video.</li>
</ul>
<h2>Troubleshooting</h2>
<h3><strong>1. Flask-SocketIO Not Working?</strong></h3>
<p>Try running:</p>
<pre><code class="language-sh">pip install flask-socketio eventlet
</code></pre>
<p>Then restart the server.</p>
<h3><strong>2. WebRTC Not Connecting?</strong></h3>
<ul>
<li>Ensure both users are <strong>on the same network</strong>.</li>
<li>Open browser <strong>Developer Console</strong> (<code inline="">F12 &gt; Console</code>) to check for WebRTC errors.</li>
<li>Try using <strong>Google Chrome</strong>.</li>
</ul>
<h3><strong>3. ICE Candidate Errors?</strong></h3>
<ul>
<li>Add a <strong>STUN/TURN server</strong> in <code inline="">server.py</code> to improve NAT traversal.</li>
<li>Example STUN server (Google):
<pre><code class="language-python">iceServers=[{"urls": "stun:stun.l.google.com:19302"}]
</code></pre>
</li>
</ul>
<h2>Future Improvements</h2>
<ul>
<li><strong>STUN/TURN support</strong> for better connectivity.</li>
<li><strong>Call management UI</strong> (mute, end call, etc.).</li>
<li><strong>Multi-user video conferencing</strong>.</li>
</ul>
<h2>License</h2>
<p>This project is licensed under the MIT License.</p></body></html><!--EndFragment-->
</body>
</html>