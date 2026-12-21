# DNS Client-Server Application Using Python

## Aim
To implement a simple DNS (Domain Name System) client-server application using Python socket programming and TCP communication.

## Project Description
This project demonstrates how a DNS client communicates with a DNS server to resolve a domain name into its corresponding IPv4 address.

The client sends a domain name to the server using a TCP connection. The server receives the domain name, performs DNS resolution using Python's socket library, and sends the resolved IP address back to the client.

## Technologies Used
- Programming Language: Python
- Networking: TCP/IP
- Library: Python `socket`
- Interface: Command Prompt / Terminal

## Project Structure

```text
DNS-Client-Server/
│
├── DNS_server.py
├── DNS_client.py
└── README.md
```

## Features
- TCP-based client-server communication.
- Accepts domain names from the user.
- Resolves domain names into IPv4 addresses.
- Sends DNS resolution results to the client.
- Handles invalid domain names.
- Handles server connection errors.
- Supports client requests through socket communication.

## Requirements
- Python 3.x
- Two terminal windows or command prompts.
- Internet connection for resolving public domain names.

## How to Run the Project

### Step 1: Download or Clone the Project
Save both Python files in the same folder.

### Step 2: Start the DNS Server

Open the first terminal and execute:

```bash
python DNS_server.py
```

Expected output:

```text
DNS Server is running...
Waiting for client connection...
```

### Step 3: Start the DNS Client

Open a second terminal and execute:

```bash
python DNS_client.py
```

### Step 4: Enter a Domain Name

Enter a domain name when prompted.

Example:

```text
Enter domain name: google.com
```

Expected output:

```text
DNS Resolution Result:
IP Address(es): <resolved IPv4 address>
```

The actual IP address may vary depending on DNS resolution.

## Working Principle

1. The DNS server creates a TCP socket.
2. The server binds to `127.0.0.1` on port `5000`.
3. The server listens for incoming client connections.
4. The client establishes a TCP connection with the server.
5. The client accepts a domain name from the user.
6. The domain name is sent to the server.
7. The server resolves the domain using `socket.gethostbyname_ex()`.
8. The resolved IPv4 address is sent back to the client.
9. The client displays the DNS resolution result.
10. The connection is closed.

## Error Handling
The application handles the following errors:

- `ConnectionRefusedError`: Displayed when the DNS server is not running.
- `socket.gaierror`: Displayed when the domain name cannot be resolved.
- `UnicodeDecodeError`: Displayed when an invalid query is received.
- `O
