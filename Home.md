## How to Use
### 1. Start the server.
> Open the terminal and run QuizServer. The server will begin listening connections on port 8888.
### 2. Connect clients.
> Run QuizClient from one or more terminals. Client gets server ip and port number from server.dat file. Each client connects to server and starts quiz section.
### 3. Answer questions.
> Each client will receive questions from the server. Enter answers directly into terminal.
### 4. Receive feedback.
> For each answer, the server provides immediate feedback. Correct or Incorrect.
### 5. Check final score.
> At the end of the quiz, the server sends the final score to clients.

## Code explanation
### Server Code
The QuizServer handles client connections and assigns each client to a ClientHandler thread.
Core Components:
* ServerSocket: Listens for client connections.
* Socket: Represents a connection to a single client.
* ClientHandler: Manages communication with one client. 

## Client Code
The QuizClient connects to the server, sends answers, and displays feedback.

