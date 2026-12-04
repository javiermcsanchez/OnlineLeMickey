<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Multiplayer Tic-Tac-Toe</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a; /* Tailwind slate-900 */
            color: #f8fafc;
            touch-action: manipulation;
        }

        .cell {
            transition: all 0.2s ease;
        }
        
        .cell:hover:not(:disabled) {
            background-color: #1e293b; /* slate-800 */
        }

        .cell:active:not(:disabled) {
            transform: scale(0.95);
        }

        /* X and O Colors */
        .text-x { color: #38bdf8; text-shadow: 0 0 15px rgba(56, 189, 248, 0.4); } /* light blue */
        .text-o { color: #f43f5e; text-shadow: 0 0 15px rgba(244, 63, 94, 0.4); } /* rose */

        /* Smooth UI transitions */
        .screen {
            display: none;
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        .screen.active {
            display: flex;
            opacity: 1;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center p-4">

    <!-- App Container -->
    <div class="w-full max-w-md bg-slate-800 rounded-3xl shadow-2xl overflow-hidden border border-slate-700 relative min-h-[500px]">
        
        <!-- Loading Overlay (Shown during Auth) -->
        <div id="loading-screen" class="screen active absolute inset-0 bg-slate-800 z-50 flex-col items-center justify-center">
            <svg class="animate-spin h-10 w-10 text-indigo-500 mb-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
            <p class="text-slate-400 font-semibold animate-pulse">Connecting to server...</p>
        </div>

        <!-- MAIN MENU -->
        <div id="menu-screen" class="screen flex-col h-full p-8 items-center justify-center text-center">
            <h1 class="text-4xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-cyan-400 mb-2">Tic-Tac-Toe</h1>
            <p class="text-slate-400 mb-10 text-sm">Real-time Multiplayer</p>

            <div class="w-full space-y-6">
                <!-- Create Game -->
                <div class="bg-slate-700/50 p-6 rounded-2xl border border-slate-600">
                    <h2 class="text-lg font-bold text-white mb-4">Start a New Game</h2>
                    <button id="btn-create" class="w-full bg-indigo-500 hover:bg-indigo-600 text-white font-bold py-3 px-6 rounded-xl shadow-lg shadow-indigo-500/30 transition-all active:scale-95">
                        Create Game
                    </button>
                </div>

                <!-- Join Game -->
                <div class="bg-slate-700/50 p-6 rounded-2xl border border-slate-600">
                    <h2 class="text-lg font-bold text-white mb-4">Join a Friend</h2>
                    <div class="flex gap-2">
                        <input type="text" id="join-input" placeholder="Room ID (e.g. A1B2)" maxlength="5" class="w-full bg-slate-900 border border-slate-600 rounded-xl px-4 py-3 text-white text-center font-mono uppercase focus:outline-none focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 transition-all placeholder:text-slate-500 placeholder:normal-case">
                        <button id="btn-join" class="bg-slate-600 hover:bg-slate-500 text-white font-bold py-3 px-6 rounded-xl transition-all active:scale-95">
                            Join
                        </button>
                    </div>
                    <p id="join-error" class="text-rose-400 text-xs mt-2 hidden">Room not found.</p>
                </div>
            </div>
            
            <p class="text-slate-500 text-xs mt-8">Your Player ID: <span id="display-uid" class="font-mono">...</span></p>
        </div>

        <!-- WAITING LOBBY -->
        <div id="lobby-screen" class="screen flex-col h-full p-8 items-center justify-center text-center">
            <h2 class="text-2xl font-bold mb-2">Waiting for opponent...</h2>
            <p class="text-slate-400 mb-8">Share this Room ID with your friend:</p>
            
            <div class="bg-slate-900 border-2 border-dashed border-slate-600 rounded-2xl p-6 mb-8 w-full">
                <p id="lobby-room-id" class="text-5xl font-mono font-black text-indigo-400 tracking-widest uppercase">----</p>
            </div>

            <div class="flex items-center gap-3 text-slate-400">
                <svg class="animate-spin h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
                Waiting for Player 2 to join
            </div>
            
            <button id="btn-cancel-lobby" class="mt-8 text-slate-500 hover:text-white underline text-sm transition-colors">
                Cancel
            </button>
        </div>

        <!-- GAME BOARD -->
        <div id="game-screen" class="screen flex-col h-full p-6 relative">
            <!-- Header -->
            <div class="flex justify-between items-center mb-6">
                <div>
                    <p class="text-xs text-slate-400 uppercase tracking-wider font-bold">Room</p>
                    <p id="game-room-id" class="text-lg font-mono font-bold text-white">----</p>
                </div>
                <div class="text-right">
                    <p class="text-xs text-slate-400 uppercase tracking-wider font-bold">You are</p>
                    <p id="player-symbol" class="text-2xl font-black leading-none">?</p>
                </div>
            </div>

            <!-- Status Indicator -->
            <div class="bg-slate-900 rounded-xl p-3 mb-6 text-center border border-slate-700">
                <p id="game-status" class="font-semibold text-lg text-white">Waiting...</p>
            </div>

            <!-- The Grid -->
            <div class="grid grid-cols-3 gap-2 mx-auto w-full aspect-square max-w-[320px] mb-6">
                <!-- Buttons 0-8 -->
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="0"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="1"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="2"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="3"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="4"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="5"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="6"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="7"></button>
                <button class="cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed" data-index="8"></button>
            </div>

            <!-- Action Buttons -->
            <div class="flex gap-4 mt-auto">
                <button id="btn-leave" class="flex-1 bg-slate-700 hover:bg-slate-600 text-white font-semibold py-3 rounded-xl transition-all">
                    Leave Game
                </button>
                <button id="btn-rematch" class="flex-1 bg-indigo-500 hover:bg-indigo-600 text-white font-bold py-3 rounded-xl transition-all hidden">
                    Rematch
                </button>
            </div>
        </div>
    </div>

    <!-- Firebase SDK Setup -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, updateDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- Environment Setup ---
        // Handle environment variables dynamically provided by the platform
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'multiplayer-tictactoe-dev';
        const rawConfig = typeof __firebase_config !== 'undefined' ? __firebase_config : '{}';
        let firebaseConfig = {};
        try {
            firebaseConfig = typeof rawConfig === 'string' ? JSON.parse(rawConfig) : rawConfig;
        } catch(e) {
            console.warn("Could not parse firebase config, using empty object.");
        }
        
        // --- Initialization ---
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        // --- Global State ---
        let currentUser = null;
        let currentRoomId = null;
        let unsubscribeSnapshot = null;
        let mySymbol = null; // 'X' or 'O'

        // --- UI Elements ---
        const screens = {
            loading: document.getElementById('loading-screen'),
            menu: document.getElementById('menu-screen'),
            lobby: document.getElementById('lobby-screen'),
            game: document.getElementById('game-screen')
        };
        const cells = document.querySelectorAll('.cell');
        const statusText = document.getElementById('game-status');
        const joinError = document.getElementById('join-error');

        // --- Authentication Flow ---
        async function initAuth() {
            try {
                // Prioritize custom token if provided by the environment
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                
                currentUser = auth.currentUser;
                document.getElementById('display-uid').innerText = currentUser.uid.substring(0, 8);
                showScreen('menu');
            } catch (error) {
                console.error("Authentication failed:", error);
                statusText.innerText = "Connection failed. Please refresh.";
            }
        }

        // --- Navigation ---
        function showScreen(screenName) {
            Object.values(screens).forEach(s => s.classList.remove('active'));
            screens[screenName].classList.add('active');
        }

        // --- Database Helpers ---
        // STRICT RULE 1: Use specific public path
        function getGameDocRef(roomId) {
            return doc(db, 'artifacts', appId, 'public', 'data', 'games', roomId.toUpperCase());
        }

        // Generate a short 4-character ID (A-Z, 0-9)
        function generateRoomId() {
            const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
            let result = '';
            for (let i = 0; i < 4; i++) {
                result += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return result;
        }

        // --- Game Logic Actions ---

        // 1. Create a Game
        document.getElementById('btn-create').addEventListener('click', async () => {
            if (!currentUser) return; // STRICT RULE 3: Auth guard
            
            const newRoomId = generateRoomId();
            const docRef = getGameDocRef(newRoomId);

            const initialGameState = {
                board: Array(9).fill(null), // Empty board
                player1: currentUser.uid,   // Creator is always Player 1 ('X')
                player2: null,              // Waiting for Player 2
                turn: 'X',                  // X goes first
                status: 'waiting',          // 'waiting', 'playing', 'won', 'draw'
                winner: null                // 'X' or 'O'
            };

            try {
                // Use setDoc to create the initial document
                await setDoc(docRef, initialGameState);
                
                currentRoomId = newRoomId;
                mySymbol = 'X';
                
                // Update UI
                document.getElementById('lobby-room-id').innerText = newRoomId;
                document.getElementById('game-room-id').innerText = newRoomId;
                
                // Setup Real-time listener
                subscribeToGame(newRoomId);
                showScreen('lobby');
            } catch (error) {
                console.error("Error creating game:", error);
                showError("Failed to create room.");
            }
        });

        // 2. Join a Game
        document.getElementById('btn-join').addEventListener('click', async () => {
            if (!currentUser) return; // STRICT RULE 3: Auth guard
            
            const inputVal = document.getElementById('join-input').value.trim().toUpperCase();
            if (inputVal.length !== 4) {
                showJoinError("Invalid Room ID format (4 characters).");
                return;
            }

            const docRef = getGameDocRef(inputVal);
            
            try {
                // STRICT RULE 2: Simple getDoc (no complex queries)
                const docSnap = await getDoc(docRef);
                
                if (!docSnap.exists()) {
                    showJoinError("Room does not exist.");
                    return;
                }

                const data = docSnap.data();
                
                // Check if room is full
                if (data.player2 !== null && data.player2 !== currentUser.uid && data.player1 !== currentUser.uid) {
                    showJoinError("Room is already full.");
                    return;
                }

                currentRoomId = inputVal;
                document.getElementById('game-room-id').innerText = currentRoomId;

                // Determine roles based on existing data
                if (data.player1 === currentUser.uid) {
                    // Rejoining own game
                    mySymbol = 'X';
                } else if (data.player2 === currentUser.uid) {
                    // Rejoining as player 2
                    mySymbol = 'O';
                } else {
                    // New joiner
                    mySymbol = 'O';
                    await updateDoc(docRef, {
                        player2: currentUser.uid,
                        status: 'playing' // Once P2 joins, start game
                    });
                }

                subscribeToGame(currentRoomId);
                
            } catch (error) {
                console.error("Error joining game:", error);
                showJoinError("Failed to join room.");
            }
        });

        function showJoinError(msg) {
            joinError.innerText = msg;
            joinError.classList.remove('hidden');
            setTimeout(() => joinError.classList.add('hidden'), 3000);
        }

        function showError(msg) {
            // Replaces alert() requirement
            const errorDiv = document.createElement('div');
            errorDiv.className = "absolute top-4 left-1/2 transform -translate-x-1/2 bg-rose-500 text-white px-4 py-2 rounded-xl shadow-lg z-50 transition-opacity";
            errorDiv.innerText = msg;
            document.body.appendChild(errorDiv);
            setTimeout(() => {
                errorDiv.style.opacity = '0';
                setTimeout(() => errorDiv.remove(), 300);
            }, 3000);
        }

        // 3. Make a Move
        cells.forEach(cell => {
            cell.addEventListener('click', async (e) => {
                if (!currentUser || !currentRoomId) return;

                const index = parseInt(e.target.dataset.index);
                const docRef = getGameDocRef(currentRoomId);

                // Need latest snapshot to validate locally before network call
                // (Though Firestore rules usually handle this, we do client prediction/validation)
                const snap = await getDoc(docRef);
                const data = snap.data();

                // Validation: Game must be playing, must be empty cell, must be user's turn
                if (data.status !== 'playing') return;
                if (data.board[index] !== null) return;
                if (data.turn !== mySymbol) {
                    // Not your turn, add a little shake effect maybe (omitted for brevity)
                    return;
                }

                // Calculate new state
                const newBoard = [...data.board];
                newBoard[index] = mySymbol;

                // Check Win/Draw locally
                let newStatus = 'playing';
                let winner = null;
                const nextTurn = mySymbol === 'X' ? 'O' : 'X';

                if (checkWin(newBoard, mySymbol)) {
                    newStatus = 'won';
                    winner = mySymbol;
                } else if (!newBoard.includes(null)) {
                    newStatus = 'draw';
                }

                // Push to Firestore
                try {
                    await updateDoc(docRef, {
                        board: newBoard,
                        turn: nextTurn,
                        status: newStatus,
                        winner: winner
                    });
                } catch (error) {
                    console.error("Error making move:", error);
                    showError("Failed to save move.");
                }
            });
        });

        // 4. Rematch Logic
        document.getElementById('btn-rematch').addEventListener('click', async () => {
            if (!currentUser || !currentRoomId) return;
            const docRef = getGameDocRef(currentRoomId);
            
            try {
                // Reset board, but swap who goes first to be fair (O goes first next game)
                // For simplicity, we'll just let X go first again
                await updateDoc(docRef, {
                    board: Array(9).fill(null),
                    status: 'playing',
                    winner: null,
                    turn: 'X'
                });
            } catch(e) {
                showError("Failed to restart.");
            }
        });

        // 5. Leave/Cancel Handlers
        document.getElementById('btn-cancel-lobby').addEventListener('click', leaveGame);
        document.getElementById('btn-leave').addEventListener('click', leaveGame);

        function leaveGame() {
            if (unsubscribeSnapshot) {
                unsubscribeSnapshot();
                unsubscribeSnapshot = null;
            }
            currentRoomId = null;
            mySymbol = null;
            showScreen('menu');
        }


        // --- Real-time Sync (The Core Multiplayer Logic) ---
        function subscribeToGame(roomId) {
            if (unsubscribeSnapshot) unsubscribeSnapshot();

            const docRef = getGameDocRef(roomId);

            // STRICT RULE 1 & Mandatory Error Callback Requirement
            unsubscribeSnapshot = onSnapshot(docRef, 
                (docSnap) => {
                    if (!docSnap.exists()) {
                        showError("The room was closed.");
                        leaveGame();
                        return;
                    }
                    
                    const data = docSnap.data();
                    updateUIBasedOnState(data);
                },
                (error) => {
                    console.error("Real-time sync error:", error);
                    showError("Lost connection to the game.");
                }
            );
        }

        // --- Render UI from Data ---
        function updateUIBasedOnState(data) {
            // 1. Handle Routing
            if (data.status === 'waiting') {
                showScreen('lobby');
                return;
            } else {
                showScreen('game');
            }

            // 2. Setup Player Identification
            const playerSymbolEl = document.getElementById('player-symbol');
            playerSymbolEl.innerText = mySymbol;
            playerSymbolEl.className = `text-2xl font-black leading-none ${mySymbol === 'X' ? 'text-x' : 'text-o'}`;

            // 3. Update Board Visuals
            data.board.forEach((cellValue, i) => {
                const btn = cells[i];
                btn.innerText = cellValue || ''; // Empty string if null
                
                // Styling
                btn.className = 'cell bg-slate-900 rounded-xl border border-slate-700 text-5xl font-black flex items-center justify-center cursor-pointer disabled:cursor-not-allowed';
                if (cellValue === 'X') btn.classList.add('text-x');
                if (cellValue === 'O') btn.classList.add('text-o');
                
                // Disable filled cells or if game is over
                if (cellValue !== null || data.status !== 'playing') {
                    btn.disabled = true;
                } else {
                    btn.disabled = false;
                }
            });

            // 4. Update Status and Rematch Button
            const rematchBtn = document.getElementById('btn-rematch');
            rematchBtn.classList.add('hidden'); // Hide by default

            if (data.status === 'playing') {
                if (data.turn === mySymbol) {
                    statusText.innerText = "Your turn!";
                    statusText.className = "font-semibold text-lg text-emerald-400";
                } else {
                    statusText.innerText = "Opponent is thinking...";
                    statusText.className = "font-semibold text-lg text-slate-400";
                }
            } 
            else if (data.status === 'won') {
                rematchBtn.classList.remove('hidden');
                if (data.winner === mySymbol) {
                    statusText.innerText = "🎉 You Won! 🎉";
                    statusText.className = "font-extrabold text-xl text-yellow-400 drop-shadow-[0_0_10px_rgba(250,204,21,0.5)]";
                } else {
                    statusText.innerText = "You Lost. Better luck next time.";
                    statusText.className = "font-semibold text-lg text-rose-400";
                }
            } 
            else if (data.status === 'draw') {
                rematchBtn.classList.remove('hidden');
                statusText.innerText = "It's a Draw!";
                statusText.className = "font-semibold text-lg text-slate-300";
            }
        }

        // --- Helper: Win Logic ---
        function checkWin(board, symbol) {
            const winPatterns = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // Rows
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // Cols
                [0, 4, 8], [2, 4, 6]             // Diagonals
            ];

            return winPatterns.some(pattern => {
                const [a, b, c] = pattern;
                return board[a] === symbol && board[b] === symbol && board[c] === symbol;
            });
        }

        // Kick off Authentication on page load
        window.addEventListener('DOMContentLoaded', () => {
            initAuth();
        });

    </script>
</body>
</html>
