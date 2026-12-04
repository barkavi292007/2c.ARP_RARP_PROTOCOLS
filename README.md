# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
SERVER:
```
# arp_server.py
import socket

# Predefined ARP table (IP -> MAC)
arp_table = {
    "192.168.1.1": "AA:BB:CC:DD:EE:01",
    "192.168.1.2": "AA:BB:CC:DD:EE:02",
    "192.168.1.3": "AA:BB:CC:DD:EE:03"
}

# Create TCP socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(("localhost", 9999))
server_socket.listen(1)

print("ARP Server is running...")

conn, addr = server_socket.accept()
print(f"Connection from {addr}")

while True:
    ip_address = conn.recv(1024).decode()
    if not ip_address:
        break
    print(f"Received IP: {ip_address}")

    mac_address = arp_table.get(ip_address, "MAC not found")
    conn.send(mac_address.encode())

conn.close()
server_socket.close()
```
CLIENT:
```
# arp_client.py
import socket

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect(("localhost", 9999))

ip_address = input("Enter IP Address to find MAC: ")
client_socket.send(ip_address.encode())

mac_address = client_socket.recv(1024).decode()
print(f"MAC Address for {ip_address} is: {mac_address}")

client_socket.close()
```
## OUPUT - ARP
<img width="1631" height="702" alt="image" src="https://github.com/user-attachments/assets/569e2265-c2cd-4eba-89fe-0cf57db2f08e" />

## PROGRAM - RARP
SERVER:
```
import socket 
s=socket.socket() 
s.bind(('localhost',6000)) 
s.listen(5)

c, addr = s.accept()
address = {
    "6A:08:AA:C2": "192.168.1.100",
    "8A:BC:E3:FA": "192.168.1.99"
}

while True:
    ip = c.recv(1024).decode()
    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```
CLIENT:
```
import socket
s = socket.socket()
s.connect(('localhost', 6000))
while True:
    ip = input("Enter MAC Address : ")
    s.send(ip.encode())
    print("Logical Address", s.recv(1024).decode())
```
## OUPUT -RARP
<img width="1575" height="641" alt="image" src="https://github.com/user-attachments/assets/93cd7a9f-6804-44f6-9292-f08caae4ae68" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
