# EX01 Developing a Simple Webserver

# Date:29/11/2026

# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler
content=    """
   <!DOCTYPE html>
<html>
<head>
    <title>Laptop Configuration</title>

<style>

    body {
        background-color: #FAF7F2;
        font-family: Arial, sans-serif;
    }

    h2 {
        color: #5D4037;
    }

    table {
        width: 70%;
        margin: 30px auto;
        border-collapse: collapse;
        background-color: white;
    }

    th {
        background-color: #5D4037;
        color: white;
        padding: 12px;
    }

    td {
        padding: 12px;
        text-align: center;
        border: 1px solid #D7CCC8;
    }

    tr:nth-child(even) {
        background-color: #EFEBE9;
    }

    tr:hover {
        background-color: #D7CCC8;
    }


</style>
</head>
<body>

    <h2 align="center">Laptop Configuration</h2>

    <table border="1" cellpadding="10" cellspacing="0" align="center">
        <tr>
            <th>S.No</th>
            <th>Component</th>
            <th>Configuration</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Laptop Brand</td>
            <td>Acer</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Model</td>
            <td>TravelLite TL15-53M-G2</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Processor</td>
            <td>Intel Core 5 210H</td>
        </tr>
        <tr>
            <td>4</td>
            <td>Processor Speed</td>
            <td>2.20 GHz</td>
        </tr>
        <tr>
            <td>5</td>
            <td>Processor Cores</td>
            <td>8 Cores</td>
        </tr>
        <tr>
            <td>6</td>
            <td>Logical Processors</td>
            <td>12</td>
        </tr>
        <tr>
            <td>7</td>
            <td>RAM</td>
            <td>16 GB</td>
        </tr>
        <tr>
            <td>8</td>
            <td>Operating System</td>
            <td>Windows 11 Home Single Language</td>
        </tr>
        <tr>
            <td>9</td>
            <td>System Type</td>
            <td>64-bit</td>
        </tr>
        <tr>
            <td>10</td>
            <td>BIOS Mode</td>
            <td>UEFI</td>
        </tr>
        <tr>
            <td>11</td>
            <td>Secure Boot</td>
            <td>Enabled</td>
        </tr>
        <tr>
            <td>12</td>
            <td>System Manufacturer</td>
            <td>Acer</td>
        </tr>
    </table>

</body>
</html>
"""

class MyServer(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Get request received...")
        self.send_response(200)
        self.send_header("content-type","text/html")
        self.end_header()
        self.wfile.write(content.encode())
print("This is my webserver")
server_address=('',8000)
httpd=HTTPServer(server_address,MyServer)

```
# OUTPUT:

![alt text](./image.png)

![alt text](./image-1.png)
# RESULT:
The program for implementing simple webserver is executed successfully.
