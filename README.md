
EX-1 Developing a Simple Webserver

Date:17/12/2026

AIM:

To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

DESIGN STEPS:

Step 1:
HTML content creation.

Step 2:
Design of webserver workflow.

Step 3:
Implementation using Python code.

Step 4:
Import the necessary modules.

Step 5:
Define a custom request handler.

Step 6:
Start an HTTP server on a specific port.

Step 7:
Run the Python script to serve web pages.

Step 8:
Serve the HTML pages.

Step 9:
Start the server script and check for errors.

Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

PROGRAM:
<!DOCTYPE html>
<html>
<head>
    <title>My Simple Web Server</title>
</head>
<body>
    <h1>Welcome to My Web Server!</h1>
    <p>This webpage is hosted using Python.</p>
    <h2>Web Server is Running Successfully!</h2>
</body>
</html> 
import http.server
import socketserver

# Define the server port
PORT = 8000

# Create a request handler
Handler = http.server.SimpleHTTPRequestHandler

# Start the HTTP server
with socketserver.TCPServer(("", PORT), Handler) as server:
    print("Server started successfully!")
    print("Open http://localhost:8000 in your browser")

    # Keep the server running
    server.serve_forever()


OUTPUT:<img width="1322" height="843" alt="Screenshot 2026-12-17 130023" src="https://github.com/user-attachments/assets/e8a9b458-566e-4e71-aa1f-a7face3e189f" />


RESULT:

The program for implementing simple webserver is executed successfully.
