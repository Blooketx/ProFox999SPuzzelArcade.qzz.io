<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ProFox999'S Puzzle Arcade</title>
    <style>
        :root {
            /* Vibrant Purple & Gold Theme Variables */
            --bg-gradient-1: #1e0034;
            --bg-gradient-2: #3d0066;
            --text-main: #FFFFFF;
            --purple: #bf5fff;
            --light-purple: #e0b0ff;
            --gold: #FFD700;
            --gold-glow: rgba(255, 215, 0, 0.6);
            --dark-gold: #C5A000;
            --card-default: #4d008c;
            --card-text: #FFFFFF;
            --card-border: #7a00de;
            --nav-bg: rgba(255, 255, 255, 0.08);
            --modal-bg: rgba(20, 0, 35, 0.95);
            
            /* Game state feedback colors */
            --tile-bg: rgba(255, 255, 255, 0.08);
            --tile-border: #7a00de;
            --tile-border-active: #bf5fff;
            --key-bg: #4d008c;
            --key-text: #ffffff;
            
            --color-correct: #538d4e;
            --color-present: #b59f3b;
            --color-absent: #3a3a3c;
        }

        [data-theme="light"] {
            /* Light Theme Variables */
            --bg-gradient-1: #f3e8ff;
            --bg-gradient-2: #e9d5ff;
            --text-main: #2e004f;
            --purple: #9333ea;
            --light-purple: #6b21a8;
            --gold: #d97706;
            --gold-glow: rgba(217, 119, 6, 0.4);
            --dark-gold: #b45309;
            --card-default: #f3e8ff;
            --card-text: #581c87;
            --card-border: #c084fc;
            --nav-bg: rgba(0, 0, 0, 0.05);
            --modal-bg: rgba(255, 255, 255, 0.95);
            
            --tile-bg: #ffffff;
            --tile-border: #c084fc;
            --tile-border-active: #9333ea;
            --key-bg: #e9d5ff;
            --key-text: #2e004f;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, var(--bg-gradient-1), var(--bg-gradient-2));
            background-size: 200% 200%;
            animation: gradientShift 10s ease infinite;
            color: var(--text-main);
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
            transition: color 0.3s ease;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* --- Graphics Optimizations --- */
        body.performance-mode {
            background: var(--bg-gradient-1) !important;
            animation: none !important;
        }
        body.performance-mode * {
            box-shadow: none !important;
            text-shadow: none !important;
            transition: none !important;
            animation: none !important;
        }

        body.reduced-motion *, body.reduced-motion {
            animation: none !important;
            transition: none !important;
        }

        /* --- Header Navigation --- */
        header {
            width: 100%;
            max-width: 900px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 20px;
            background-color: var(--nav-bg);
            border-bottom: 2px solid var(--gold);
            backdrop-filter: blur(10px);
            box-sizing: border-box;
            z-index: 10;
        }

        .header-title-container {
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
        }

        h1 {
            margin: 0;
            font-size: 1.4rem;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            color: var(--gold);
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
            font-weight: 900;
        }

        .stats-summary {
            display: flex;
            gap: 12px;
            align-items: center;
        }

        .datetime {
            font-size: 0.85rem;
            font-weight: 600;
            opacity: 0.8;
            letter-spacing: 0.5px;
        }

        .game-info-badge {
            font-size: 0.9rem;
            font-weight: bold;
            color: var(--gold);
            background: rgba(255, 215, 0, 0.15);
            padding: 4px 10px;
            border-radius: 15px;
            border: 1px solid var(--gold);
            display: none;
        }

        .icon-btn {
            background: none;
            border: none;
            color: var(--text-main);
            font-size: 1.25rem;
            cursor: pointer;
            padding: 5px;
            transition: transform 0.2s;
        }
        .icon-btn:hover { transform: scale(1.15); }

        .text-btn {
            background: none;
            border: 2px solid var(--gold);
            color: var(--gold);
            font-size: 0.85rem;
            font-weight: bold;
            text-transform: uppercase;
            padding: 4px 12px;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .text-btn:hover {
            background-color: var(--gold);
            color: #1e0034;
            transform: scale(1.05);
        }

        /* --- UI Screens --- */
        #menu-screen, #connections-screen, #word-streak-screen, #word-chain-screen {
            width: 100%;
            max-width: 900px;
            padding: 20px;
            box-sizing: border-box;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            flex-grow: 1;
        }

        #connections-screen, #word-streak-screen, #word-chain-screen {
            display: none;
        }

        .menu-logo {
            font-size: 4rem;
            margin: 15px 0 5px 0;
            animation: floatLogo 3s ease-in-out infinite alternate;
        }

        @keyframes floatLogo {
            from { transform: translateY(0px); }
            to { transform: translateY(-12px); }
        }

        .subtitle {
            color: var(--light-purple);
            margin-bottom: 20px;
            font-size: 1.1rem;
            max-width: 80%;
            line-height: 1.4;
        }

        /* --- Profile Bar with Pointing Arrow --- */
        .profile-bar {
            background-color: rgba(255, 215, 0, 0.1);
            border: 3px solid var(--gold);
            border-radius: 20px;
            padding: 10px 20px;
            font-size: 1rem;
            margin-bottom: 20px;
            color: var(--gold);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            box-shadow: 0 0 10px rgba(255, 215, 0, 0.2);
        }

        .profile-bar .arrow-indicator {
            font-size: 1.4rem;
            animation: arrowBlink 1s infinite alternate;
        }

        @keyframes arrowBlink {
            0% { transform: translateX(-5px); opacity: 0.5; }
            100% { transform: translateX(5px); opacity: 1; text-shadow: 0 0 8px var(--gold); }
        }

        /* --- Arcade Option Cards --- */
        .arcade-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            width: 100%;
            margin-top: 10px;
            max-width: 900px;
        }

        @media (max-width: 768px) {
            .arcade-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .arcade-grid {
                grid-template-columns: 1fr;
            }
        }

        .arcade-card {
            background: rgba(255, 255, 255, 0.05);
            border: 3px solid var(--tile-border);
            border-radius: 15px;
            padding: 15px 20px;
            cursor: pointer;
            transition: all 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: left;
            position: relative;
            overflow: hidden;
        }

        .arcade-card:hover {
            transform: translateY(-4px);
            border-color: var(--gold);
            box-shadow: 0 6px 20px rgba(255, 215, 0, 0.15);
            background: rgba(255, 255, 255, 0.08);
        }

        .arcade-card h2 {
            margin: 0 0 4px 0;
            color: var(--gold);
            font-size: 1.25rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 800;
        }

        .arcade-card p {
            margin: 0;
            font-size: 0.9rem;
            opacity: 0.8;
            color: var(--text-main);
        }

        /* --- Buttons --- */
        .btn {
            background-color: var(--gold);
            color: #1e0034;
            border: none;
            padding: 12px 28px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 4px 15px rgba(255, 215, 0, 0.25);
            margin: 5px;
            text-transform: uppercase;
            min-width: 150px;
        }

        .btn:hover {
            background-color: #FFFFFF;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 255, 255, 0.4);
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--gold);
            border: 3px solid var(--gold);
            box-shadow: none;
            font-weight: 800;
        }

        .btn-secondary:hover {
            background-color: rgba(255, 215, 0, 0.1);
            color: var(--gold);
        }

        .btn-danger {
            border-color: #ff4444;
            color: #ff4444;
        }
        .btn-danger:hover {
            background-color: rgba(255, 68, 68, 0.15);
            color: #ff4444;
        }

        /* --- GAME 1: CONNECTIONS STYLE --- */
        .grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-bottom: 20px;
            width: 100%;
            max-width: 480px;
            background: rgba(0,0,0,0.15);
            border: 4px solid var(--gold); /* Thick gold borders! */
            border-radius: 14px;
            padding: 10px;
            box-sizing: border-box;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.3);
        }

        .card {
            background-color: var(--card-default);
            color: var(--card-text);
            border: 2px solid var(--card-border);
            border-radius: 10px;
            aspect-ratio: 1.25;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            font-size: 0.85rem;
            text-transform: uppercase;
            cursor: pointer;
            user-select: none;
            transition: all 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            padding: 6px;
            word-break: break-word;
            box-sizing: border-box;
        }

        .card:hover {
            transform: scale(1.03);
            border-color: var(--purple);
        }

        .card.selected {
            background-color: var(--gold);
            color: #1e0034;
            border-color: #FFFFFF;
            box-shadow: 0 0 12px var(--gold-glow);
            animation: popIn 0.1s ease-out;
        }

        .solved-row {
            grid-column: span 4;
            background-color: var(--purple);
            border: 2px solid var(--gold);
            color: var(--text-main);
            border-radius: 10px;
            padding: 12px;
            font-weight: bold;
            animation: popIn 0.3s ease forwards;
        }

        .solved-category {
            font-size: 1.1rem;
            text-transform: uppercase;
            margin-bottom: 4px;
            color: var(--gold);
        }

        .solved-words {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* --- WORD STREAK MATCH LAYOUT --- */
        .arcade-match-layout {
            display: flex;
            width: 100%;
            gap: 20px;
            justify-content: center;
            align-items: flex-start;
            margin-bottom: 15px;
            flex-wrap: wrap;
        }

        .match-column {
            flex: 1;
            min-width: 250px;
            max-width: 280px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .match-column h3 {
            margin: 0 0 8px 0;
            color: var(--gold);
            letter-spacing: 1px;
            text-transform: uppercase;
            font-size: 1rem;
            font-weight: 800;
        }

        /* --- GAME 2: WORD STREAK STYLE --- */
        .streak-board {
            display: grid;
            grid-template-rows: repeat(6, 1fr);
            gap: 6px;
            width: 100%;
            aspect-ratio: 5/6;
            background: rgba(0, 0, 0, 0.2);
            border: 4px solid var(--gold); /* Thick bold gold border! */
            border-radius: 12px;
            padding: 8px;
            box-sizing: border-box;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.3);
        }

        .streak-row {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 6px;
        }

        .streak-tile {
            background-color: var(--tile-bg);
            border: 3px solid var(--tile-border);
            border-radius: 8px;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            font-size: 1.6rem;
            font-weight: 900;
            text-transform: uppercase;
            box-sizing: border-box;
            user-select: none;
            color: var(--text-main);
            transition: border-color 0.15s, transform 0.15s, background-color 0.25s;
        }

        .streak-tile[data-state="active"] {
            border-color: var(--tile-border-active);
            animation: popIn 0.1s ease-out;
        }

        .streak-tile.flip {
            animation: flipTile 0.4s ease-out forwards;
        }

        @keyframes flipTile {
            0% { transform: rotateX(0); }
            50% { transform: rotateX(-90deg); background-color: transparent; }
            100% { transform: rotateX(0); }
        }

        .streak-tile[data-status="correct"] { background-color: var(--color-correct); border-color: var(--color-correct); color: #ffffff; }
        .streak-tile[data-status="present"] { background-color: var(--color-present); border-color: var(--color-present); color: #ffffff; }
        .streak-tile[data-status="absent"] { background-color: var(--color-absent); border-color: var(--color-absent); color: #ffffff; }

        /* Opponent Blur Styling */
        .opponent-board .streak-tile {
            filter: blur(5.5px);
            pointer-events: none;
            user-select: none;
        }

        /* --- GAME 3: WORD CHAIN STYLE --- */
        .chain-board {
            display: flex;
            flex-direction: column;
            gap: 12px;
            width: 100%;
            max-width: 380px;
            background: rgba(0,0,0,0.15);
            border: 4px solid var(--gold);
            border-radius: 14px;
            padding: 15px;
            box-sizing: border-box;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.3);
            margin: 0 auto 20px auto;
        }

        .chain-word {
            background-color: var(--card-default);
            border: 3px solid var(--tile-border);
            border-radius: 10px;
            padding: 15px;
            font-size: 1.4rem;
            font-weight: 900;
            text-transform: uppercase;
            color: var(--text-main);
            letter-spacing: 2px;
            text-align: center;
        }

        .chain-word.fixed {
            background-color: var(--purple);
            border-color: var(--gold);
            color: var(--gold);
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .chain-input {
            background-color: rgba(255,255,255,0.05);
            border: 3px dashed var(--tile-border);
            border-radius: 10px;
            padding: 15px;
            font-size: 1.4rem;
            font-weight: 900;
            text-transform: uppercase;
            color: var(--text-main);
            text-align: center;
            outline: none;
            width: 100%;
            box-sizing: border-box;
            transition: all 0.2s ease;
        }

        .chain-input:focus {
            border-color: var(--gold);
            border-style: solid;
            background-color: rgba(255,255,255,0.1);
        }

        .chain-input.correct {
            background-color: var(--color-correct);
            border: 3px solid var(--color-correct);
            border-style: solid;
            pointer-events: none;
            color: #ffffff;
        }

        .chain-input.wrong {
            animation: shake 0.4s ease-in-out;
            border-color: #ff4444;
            border-style: solid;
            background-color: rgba(255, 68, 68, 0.1);
        }

        .chain-input::placeholder {
            color: rgba(255, 255, 255, 0.3);
            font-weight: 500;
        }

        /* --- Virtual Keyboard --- */
        .keyboard {
            width: 100%;
            max-width: 480px;
            margin-top: 10px;
        }

        .keyboard-row {
            display: flex;
            justify-content: center;
            margin-bottom: 6px;
            touch-action: manipulation;
        }

        .key {
            background-color: var(--key-bg);
            color: var(--key-text);
            border: none;
            border-radius: 4px;
            margin: 0 3px;
            height: 48px;
            flex: 1;
            font-size: 1rem;
            font-weight: bold;
            text-transform: uppercase;
            cursor: pointer;
            user-select: none;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: background-color 0.15s, transform 0.05s;
        }

        .key:active { transform: scale(0.93); }
        .key.large-key { flex: 1.5; font-size: 0.85rem; }

        .key[data-status="correct"] { background-color: var(--color-correct); color: white; }
        .key[data-status="present"] { background-color: var(--color-present); color: white; }
        .key[data-status="absent"] { background-color: var(--color-absent); color: white; opacity: 0.5; }

        /* --- Global Animations --- */
        @keyframes popIn {
            0% { transform: scale(0.85); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }

        .shake-element {
            animation: shake 0.4s ease-in-out;
        }

        /* --- Creator / Branding Credits --- */
        .credits {
            margin: 30px 0 10px 0;
            font-size: 1.15rem;
            color: var(--gold);
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 3px;
            text-shadow: 0 2px 5px rgba(0, 0, 0, 0.5), 0 0 15px rgba(255, 215, 0, 0.5);
            animation: pulse-glow 2s infinite alternate;
        }

        @keyframes pulse-glow {
            from { text-shadow: 0 2px 5px rgba(0, 0, 0, 0.5), 0 0 10px rgba(255, 215, 0, 0.4); }
            to { text-shadow: 0 2px 5px rgba(0, 0, 0, 0.5), 0 0 20px rgba(255, 215, 0, 0.8); }
        }

        /* --- Custom Dialogs & Modals --- */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: var(--modal-bg);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            backdrop-filter: blur(5px);
            padding: 15px;
            box-sizing: border-box;
        }

        .modal-overlay.active {
            display: flex;
            animation: fadeIn 0.25s ease;
        }

        @keyframes fadeIn {
            0% { opacity: 0; }
            100% { opacity: 1; }
        }

        .modal-content {
            background-color: var(--bg-gradient-1);
            border: 4px solid var(--gold); /* Gold bold border for modals */
            padding: 25px;
            border-radius: 18px;
            text-align: center;
            box-shadow: 0 10px 40px rgba(0,0,0,0.6);
            max-width: 440px;
            width: 100%;
            box-sizing: border-box;
        }

        .modal-title {
            color: var(--gold);
            font-size: 1.8rem;
            margin: 0 0 18px 0;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 800;
        }

        .input-field {
            width: 100%;
            padding: 12px;
            font-size: 1.1rem;
            border-radius: 8px;
            border: 3px solid var(--card-border);
            background-color: rgba(255, 255, 255, 0.05);
            color: white;
            box-sizing: border-box;
            margin-bottom: 15px;
            text-align: center;
        }

        .input-field:focus {
            border-color: var(--gold);
            outline: none;
        }

        /* --- Leaderboard List --- */
        .leaderboard-list {
            list-style: none;
            padding: 0;
            margin: 15px 0;
            text-align: left;
        }

        .leaderboard-item {
            display: flex;
            justify-content: space-between;
            padding: 10px 14px;
            margin-bottom: 8px;
            background-color: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            border-left: 4px solid var(--purple);
            font-size: 1.05rem;
        }

        .leaderboard-item.highlight {
            border-left-color: var(--gold);
            background-color: rgba(255, 215, 0, 0.15);
            font-weight: bold;
        }

        /* --- Settings Panel Elements --- */
        .settings-section {
            text-align: left;
            margin-bottom: 25px;
            width: 100%;
        }

        .settings-section h3 {
            color: var(--light-purple);
            border-bottom: 1px solid rgba(255, 215, 0, 0.3);
            padding-bottom: 5px;
            margin-bottom: 15px;
            font-size: 1.2rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .settings-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            font-size: 1.05rem;
            color: var(--text-main);
        }

        .setting-btn {
            background-color: var(--card-default);
            color: var(--gold);
            border: 2px solid var(--gold);
            padding: 6px 12px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.9rem;
            min-width: 110px;
            text-align: center;
            transition: all 0.2s;
        }
        
        .setting-btn.binding {
            background-color: var(--gold);
            color: #1e0034;
            animation: pulse-glow 1s infinite alternate;
        }

        /* --- Left Side Toast Warnings --- */
        .toast {
            position: fixed;
            top: 50%;
            left: -100%;
            transform: translateY(-50%);
            background-color: var(--purple);
            color: var(--gold);
            border: 4px solid var(--gold);
            padding: 20px 30px;
            border-radius: 12px;
            font-size: 1.8rem;
            font-weight: bold;
            box-shadow: 0 5px 25px rgba(0,0,0,0.6);
            transition: left 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            z-index: 2000;
        }
        .toast.show {
            left: 20px;
        }
    </style>
</head>
<body>

    <!-- TOP NAVIGATION & STATUS -->
    <header>
        <div class="header-title-container" onclick="backToMainMenu()">
            <span style="font-size: 1.4rem;">🦊</span>
            <h1>ProFox Suite</h1>
        </div>
        <div class="stats-summary">
            <div class="datetime" id="datetime-display">Loading...</div>
            <div class="game-info-badge" id="hud-stats-badge">Streak: 0</div>
            <button class="text-btn" onclick="openLeaderboard()">Leaderboard</button>
            <button class="icon-btn" onclick="openSettings()" title="Settings">⚙️</button>
        </div>
    </header>

    <!-- MAIN ARCADE MENU -->
    <div id="menu-screen">
        <div class="menu-logo">👾</div>
        <h1>ProFox999'S Puzzle Arcade</h1>
        
        <!-- Updated Profile Bar with pointing arrow to log in -->
        <div class="profile-bar" id="menu-profile-bar">
            <span>👉 Please log in or sign up to save streaks!</span>
            <span class="arrow-indicator">👉</span>
            <button class="text-btn" style="padding: 4px 14px; font-size:0.9rem;" onclick="openLoginModal()">Login / Sign Up 🔑</button>
        </div>

        <p class="subtitle">Select a premium word game challenge to begin!</p>
        
        <div class="arcade-grid">
            <div class="arcade-card" onclick="enterGameMode('connections-normal')">
                <h2>Connections (Normal) ☀️</h2>
                <p>Group 16 words into 4 secret categories with 4 lives.</p>
            </div>
            
            <div class="arcade-card" style="border-color: #ff4444;" onclick="enterGameMode('connections-hard')">
                <h2>Connections (Hard Mode) 💀</h2>
                <p>Ultra tricky categories. One mistake and you lose!</p>
            </div>

            <div class="arcade-card" onclick="enterGameMode('word-streak-solo')">
                <h2>Word Streak (Solo Mode) 👤</h2>
                <p>Relax and narrow down the 5-letter target at your own pace!</p>
            </div>
            
            <div class="arcade-card" onclick="enterGameMode('word-streak-vs')">
                <h2>Word Streak (VS Bot) 🤖</h2>
                <p>Race against the quick-thinking Bot to crack the word first!</p>
            </div>

            <!-- NEW GAMES: WORD CHAIN -->
            <div class="arcade-card" style="border-color: var(--purple);" onclick="enterGameMode('word-chain-easy')">
                <h2>Word Chain (Easy) 🔗</h2>
                <p>Connect a short sequence of 3-4 words!</p>
            </div>

            <div class="arcade-card" style="border-color: #ff4444;" onclick="enterGameMode('word-chain-hard')">
                <h2>Word Chain (Hard) 🔗</h2>
                <p>Connect a long sequence of 5 words. Tough!</p>
            </div>
        </div>

        <p class="credits">Made by ProFox999/Brandon</p>
    </div>

    <!-- GAMEPLAY VIEW 1: CONNECTIONS -->
    <div id="connections-screen">
        <h1 id="connections-title">Connections</h1>
        <p class="subtitle" id="connections-lives-display">Mistakes remaining: <span id="lives-dots">●●●●</span></p>
        
        <div class="grid" id="connections-grid">
            <!-- Populated dynamically -->
        </div>

        <div class="controls">
            <button class="btn btn-secondary" onclick="backToMainMenu()">Menu 🏠</button>
            <button class="btn btn-secondary" onclick="shuffleConnectionsGrid()">Randomize 🌀</button>
            <button class="btn btn-secondary" onclick="restartConnectionsGame()">Restart 🔁</button>
            <button class="btn" onclick="submitConnectionsGuess()">Submit Guess ✔️</button>
        </div>
    </div>

    <!-- GAMEPLAY VIEW 2: WORD STREAK -->
    <div id="word-streak-screen">
        <h1 id="word-streak-title">Word Streak</h1>
        <p class="subtitle" id="word-streak-instructions" style="margin-bottom: 10px;">Find the secret 5-letter word!</p>
        
        <div class="arcade-match-layout">
            <!-- Your Board Column -->
            <div class="match-column" id="player-match-column">
                <h3 id="player-board-header">Your Board</h3>
                <div class="streak-board" id="streak-board">
                    <!-- Loaded dynamically -->
                </div>
            </div>

            <!-- Opponent Board Column -->
            <div class="match-column" id="opponent-match-column">
                <h3>Bot 🤖</h3>
                <div class="streak-board opponent-board" id="opponent-board">
                    <!-- Loaded dynamically -->
                </div>
            </div>
        </div>

        <div class="keyboard" id="streak-keyboard">
            <!-- Loaded dynamically -->
        </div>

        <div class="controls" style="margin-top: 15px;">
            <button class="btn btn-secondary" onclick="backToMainMenu()">Menu 🏠</button>
            <button class="btn btn-secondary" onclick="restartStreakGame()">Reset Board 🔁</button>
        </div>
    </div>

    <!-- GAMEPLAY VIEW 3: WORD CHAIN -->
    <div id="word-chain-screen">
        <h1 id="word-chain-title">Word Chain 🔗</h1>
        <p class="subtitle" id="chain-lives-display" style="margin-bottom: 10px;">Mistakes remaining: <span>●●●●●●●●●●</span></p>
        
        <div class="chain-board" id="chain-board">
            <!-- Populated dynamically -->
        </div>

        <div class="controls" style="margin-top: 15px;">
            <button class="btn btn-secondary" onclick="backToMainMenu()">Menu 🏠</button>
            <button class="btn btn-secondary" onclick="startChainGame()">Randomize 🌀</button>
            <button class="btn" onclick="submitChainGuesses()">Submit Guesses ✔️</button>
        </div>
    </div>

    <!-- SECURE PASSWORD LOGIN MODAL -->
    <div class="modal-overlay" id="username-modal">
        <div class="modal-content">
            <span style="font-size: 3.2rem;">🔐</span>
            <h2 class="modal-title">Arcade Profile</h2>
            <p style="margin-bottom: 20px; font-size: 0.95rem; opacity: 0.85;">Enter your unique nickname and password. If the profile doesn't exist, a new secure account will be created!</p>
            
            <input type="text" id="username-input" class="input-field" placeholder="Username" maxlength="15" autocomplete="off">
            <input type="password" id="pin-input" class="input-field" placeholder="Password" maxlength="20" autocomplete="off">
            
            <button class="btn" onclick="submitUsername()">Login / Register</button>
            <button class="btn btn-secondary" onclick="closeModal('username-modal')" style="min-width:auto; margin-top:5px;">Cancel</button>
        </div>
    </div>

    <!-- LEADERBOARD MODAL -->
    <div class="modal-overlay" id="leaderboard-modal">
        <div class="modal-content">
            <h2 class="modal-title">🏆 Top Streaks</h2>
            <ul class="leaderboard-list" id="leaderboard-container">
                <!-- Loaded dynamically -->
            </ul>
            <button class="btn" onclick="closeModal('leaderboard-modal')">Close</button>
        </div>
    </div>

    <!-- GENERAL SETTINGS MODAL -->
    <div class="modal-overlay" id="settings-modal">
        <div class="modal-content">
            <h2 class="modal-title">Arcade Settings</h2>
            
            <div class="settings-section">
                <h3>Preferences</h3>
                <div class="settings-row">
                    <span>Theme</span>
                    <button class="setting-btn" onclick="toggleThemeSetting()" id="setting-theme-btn">Dark</button>
                </div>
                <div class="settings-row">
                    <span>Performance (Max FPS)</span>
                    <button class="setting-btn" onclick="togglePerformanceSetting()" id="setting-perf-btn">High Quality</button>
                </div>
                <div class="settings-row">
                    <span>Wrong Guess Shake</span>
                    <button class="setting-btn" onclick="toggleShakeSetting()" id="setting-shake-btn">On</button>
                </div>
                <div class="settings-row">
                    <span>Reduced Motion</span>
                    <button class="setting-btn" onclick="toggleMotionSetting()" id="setting-motion-btn">Off</button>
                </div>
                <div class="settings-row">
                    <span>Switch Arcade Account</span>
                    <button class="setting-btn" onclick="triggerEditNickname()">Switch</button>
                </div>
            </div>

            <div class="settings-section">
                <h3>Shortcuts / Keybinds</h3>
                <div class="settings-row">
                    <span>Submit Choice</span>
                    <button class="setting-btn" id="hk-submit" onclick="startBindingKey('submit')">Enter</button>
                </div>
                <div class="settings-row">
                    <span>Randomize Grid</span>
                    <button class="setting-btn" id="hk-randomize" onclick="startBindingKey('randomize')">Space</button>
                </div>
                <div class="settings-row">
                    <span>Quick Restart</span>
                    <button class="setting-btn" id="hk-restart" onclick="startBindingKey('restart')">R</button>
                </div>
                <div class="settings-row">
                    <span>Clear Selections</span>
                    <button class="setting-btn" id="hk-clear" onclick="startBindingKey('clear')">Escape</button>
                </div>
            </div>

            <button class="btn" onclick="closeModal('settings-modal')">Save Settings</button>
        </div>
    </div>

    <!-- GAME OVER / SUCCESS NOTIFICATION MODAL -->
    <div class="modal-overlay" id="notification-modal">
        <div class="modal-content">
            <h2 class="modal-title" id="notification-title">Result</h2>
            <p id="notification-message" style="font-size: 1.15rem; margin-bottom: 25px; line-height: 1.4;"></p>
            <button class="btn" onclick="handleNotificationAction()" id="notification-action-btn">Continue</button>
            <button class="btn btn-secondary" onclick="returnToMainMenuFromModal()" id="notification-menu-btn" style="display:none;">Main Menu</button>
        </div>
    </div>

    <!-- SIDE TOAST NOTIFICATION -->
    <div id="toast" class="toast"></div>

    <script>
        // --- Massive 5-Letter Word Set ---
        const validWords = new Set([
            "ABOUT", "ABOVE", "ABUSE", "ACTOR", "ACUTE", "ADMIT", "ADOPT", "ADULT", "AFTER", "AGAIN", "AGENT", "AGREE", 
            "AHEAD", "ALARM", "ALBUM", "ALERT", "ALIKE", "ALIVE", "ALLOW", "ALONE", "ALONG", "ALTER", "AMONG", "ANGER", 
            "ANGLE", "ANGRY", "APART", "APPLE", "APPLY", "ARENA", "ARGUE", "ARISE", "ARRAY", "ARROW", "ASSET", "AUDIO", 
            "AUDIT", "AVOID", "AWARD", "AWARE", "BADGE", "BAKER", "BASIC", "BASIS", "BEACH", "BEARD", "BEAST", "BEGIN", 
            "BEING", "BELOW", "BENCH", "BERTH", "BIBLE", "BIRCH", "BIRTH", "BLACK", "BLADE", "BLAME", "BLANK", "BLAST", 
            "BLEND", "BLIND", "BLOCK", "BLOOD", "BOARD", "BOAST", "BONUS", "BOOST", "BOUND", "BRAIN", "BRAND", "BRASS", 
            "BRAVE", "BREAD", "BREAK", "BREED", "BRICK", "BRIDE", "BRIEF", "BRING", "BROAD", "BROTH", "BROWN", "BRUSH", 
            "BUILD", "BUILT", "BUYER", "CABLE", "CAMEL", "CAMPUS", "CANAL", "CANDY", "CARDS", "CARRY", "CARVE", "CATCH", 
            "CAUSE", "CHAIN", "CHAIR", "CHAMP", "CHART", "CHASE", "CHEAP", "CHECK", "CHEEK", "CHEER", "CHEST", "CHIEF", 
            "CHILD", "CHIPS", "CHOIR", "CHOSE", "CHUCK", "CIVIL", "CLAIM", "CLASS", "CLEAN", "CLEAR", "CLERK", "CLICK", 
            "CLIFF", "CLIMB", "CLOCK", "CLOSE", "CLOUD", "COACH", "COAST", "COCOA", "COLON", "COLOR", "COMBO", "CORAL", 
            "COUCH", "COUNT", "COURT", "COVER", "COVET", "CRACK", "CRAFT", "CRANE", "CRASH", "CREAM", "CREED", "CREEP", 
            "CREW", "CRIME", "CRISP", "CROWN", "CRUDE", "CRUEL", "CRUST", "CRYPT", "CUBIC", "CYCLE", "DAILY", "DANCE", 
            "DEATH", "DEBUT", "DELAY", "DEPTH", "DEVIL", "DIARY", "DIRTY", "DISCO", "DITCH", "DOUBT", "DRAFT", "DRAIN", 
            "DRAMA", "DREAD", "DREAM", "DRESS", "DRIFT", "DRILL", "DRINK", "DRIVE", "DROWN", "DUSTY", "DWELL", "DYING", 
            "EAGER", "EAGLE", "EARLY", "EARTH", "EIGHT", "ELBOW", "ELDER", "ELECT", "ELITE", "EMPTY", "ENEMY", "ENJOY", 
            "ENTER", "ENTRY", "EQUAL", "EQUIP", "ERROR", "ESSAY", "ETHER", "ETHIC", "EVADE", "EVENT", "EVERY", "EXACT", 
            "EXCEL", "EXERT", "EXILE", "EXIST", "EXTRA", "FAINT", "FAIRY", "FAITH", "FALSE", "FANCY", "FATAL", "FAVOR", 
            "FEAST", "FENCE", "FERRY", "FETCH", "FEVER", "FIBER", "FIELD", "FIFTH", "FIFTY", "FIGHT", "FILET", "FINAL", 
            "FIRST", "FIXED", "FLAIR", "FLAKE", "FLAME", "FLANK", "FLARE", "FLASH", "FLASK", "FLEET", "FLESH", "FLICK", 
            "FLING", "FLINT", "FLIRT", "FLOAT", "FLOCK", "FLOOD", "FLOOR", "FLOUR", "FLOUT", "FLUID", "FLUTE", "FLYER", 
            "FOCAL", "FOCUS", "FOGGY", "FOLLY", "FORCE", "FORGE", "FORGO", "FORTH", "FORTY", "FORUM", "FOUND", "FRAME", 
            "FRANK", "FRAUD", "FRESH", "FRONT", "FROST", "FROWN", "FRUIT", "FUDGE", "FUNNY", "GAMER", "GAMMA", "GEESE", 
            "GENIE", "GENRE", "GHOST", "GIANT", "GLAND", "GLASS", "GLAZE", "GLEAM", "GLIDE", "GLOBE", "GLOOM", "GLORY", 
            "GLOVE", "GLOWS", "GOOSE", "GRACE", "GRADE", "GRAFT", "GRAIL", "GRAIN", "GRAND", "GRANT", "GRAPE", "GRAPH", 
            "GRASP", "GRASS", "GRATE", "GRAVE", "GRAVY", "GREAT", "GREED", "GREEN", "GREET", "GRIEF", "GRILL", "GRIND", 
            "GROAN", "GROOM", "GROSS", "GROUP", "GROVE", "GROWL", "GROWN", "GRUNT", "GUARD", "GUESS", "GUEST", "GUIDE", 
            "GUILD", "GUILT", "HABIT", "HAIRY", "HALVE", "HANDY", "HAPPY", "HARSH", "HASTE", "HASTY", "HATCH", "HAVOC", 
            "HAZEL", "HEARD", "HEART", "HEAVY", "HEDGE", "HELLO", "HERBS", "HINGE", "HITCH", "HOARD", "HOBBY", "HOLLY", 
            "HONEY", "HONOR", "HORSE", "HOTEL", "HOUSE", "HOVER", "HOWDY", "HUMAN", "HUMID", "HUMOR", "HUNCH", "HURRY", 
            "HUSKY", "HYDRA", "HYENA", "HYPER", "IDEAL", "IDEAS", "IDIOT", "IMAGE", "IMPLY", "INDEX", "INNER", "INPUT", 
            "INTER", "IRONY", "IVORY", "JELLY", "JEWEL", "JOLLY", "JUDGE", "JUICE", "JUICY", "JUMBO", "JUMPY", "JUROR", 
            "KAYAK", "KHAKI", "KINGS", "KIOSK", "KNIFE", "KNOCK", "KNOTS", "KOALA", "LABEL", "LABOR", "LACKS", "LADDER", 
            "LADLE", "LAGER", "LAKES", "LAMBS", "LAMPS", "LANCE", "LANDS", "LAPEL", "LAPSE", "LARGE", "LARVA", "LASER", 
            "LASSO", "LATCH", "LATER", "LATEX", "LATIN", "LAUGH", "LEACH", "LEAFY", "LEAKS", "LEANS", "LEAPS", "LEARN", 
            "LEASE", "LEASH", "LEAST", "LEAVE", "LEDGE", "LEMON", "LEMUR", "LEVEL", "LEVER", "LIGHT", "LIMIT", "LINEN", 
            "LINKS", "LIONS", "LIVED", "LIVER", "LIVES", "LLAMA", "LOBBY", "LOCAL", "LOCKS", "LOCUS", "LODGE", "LOFTY", 
            "LOGIC", "LOOPS", "LOOSE", "LOSER", "LOTUS", "LOVED", "LOVER", "LOWER", "LOYAL", "LUCKY", "LUMEN", "LUNCH", 
            "LUNGS", "LUSTY", "LYING", "LYRIC", "MACRO", "MAFIA", "MAGIC", "MAGMA", "MAJOR", "MAKER", "MANGO", "MANIA", 
            "MANIC", "MANOR", "MAPLE", "MARCH", "MARRY", "MARSH", "MASON", "MATCH", "MAYOR", "MAZES", "MEALS", "MEANS", 
            "MEANT", "MEATS", "MEDAL", "MEDIA", "MELON", "MELTS", "MERCY", "MERGE", "MERIT", "MERRY", "METAL", "METER", 
            "METRO", "MICRO", "MIDST", "MIGHT", "MILES", "MINCE", "MINDS", "MINER", "MINOR", "MINTS", "MIRTH", "MISER", 
            "MIXED", "MIXER", "MODEL", "MODEM", "MOIST", "MOLAR", "MONEY", "MONKS", "MONTH", "MOODY", "MOOSE", "MORAL", 
            "MOTEL", "MOTOR", "MOTTO", "MOUNT", "MOURN", "MOUSE", "MOUTH", "MOVED", "MOVIE", "MUDDY", "MULCH", "MUSEUM", 
            "MUSIC", "NAIVE", "NAKED", "NAMES", "NASTY", "NAVAL", "NAVY", "NEEDS", "NERDY", "NERVE", "NEVER", "NEWER", 
            "NICER", "NICHE", "NIGHT", "NINJA", "NINTH", "NOBLE", "NOISE", "NOISY", "NOMAD", "NORTH", "NOTCH", "NOTES", 
            "NOVEL", "NUDGE", "NURSE", "NYMPH", "OASIS", "OBESE", "OCCUR", "OCEAN", "OCTET", "ODDLY", "OFFER", "OFTEN", 
            "OLDER", "OLIVE", "OMEGA", "ONION", "ONSET", "OPERA", "OPTIC", "ORBIT", "ORDER", "ORGAN", "OTHER", "OTTER", 
            "OUGHT", "OUNCE", "OUTER", "OVALS", "OVARY", "OVENS", "OVERT", "OWING", "OWNER", "OXIDE", "OZONE", "PACKS", 
            "PAGES", "PAINS", "PAINT", "PAIRS", "PALMS", "PANEL", "PANIC", "PANTS", "PAPER", "PARKS", "PARSE", "PARTS", 
            "PARTY", "PASTA", "PASTE", "PATCH", "PATIO", "PATTY", "PAUSE", "PEACH", "PEAKS", "PEARL", "PEARS", "PEDAL", 
            "PEELS", "PENNY", "PERCH", "PERIL", "PETAL", "PETTY", "PHASE", "PHONE", "PHONY", "PHOTO", "PIANO", "PICKS", 
            "PIECE", "PIGGY", "PILOT", "PINCH", "PINKY", "PINTO", "PIOUS", "PIPES", "PITCH", "PIVOT", "PIXEL", "PIZZA", 
            "PLACE", "PLAID", "PLAIN", "PLANE", "PLANK", "PLANS", "PLANT", "PLATE", "PLAYS", "PLAZA", "PLEAD", "PLUCK", 
            "PLUGS", "PLUMB", "PLUME", "PLUSH", "POEMS", "POETS", "POINT", "POKER", "POLAR", "POLLS", "PONDS", "POOCH", 
            "POOLS", "POPPY", "PORCH", "PORTS", "POSED", "POSIT", "POSTS", "POUCH", "POUND", "POWER", "PRANK", "PRESS", 
            "PRICE", "PRICK", "PRIDE", "PRIME", "PRINT", "PRIOR", "PRISM", "PRIVY", "PRIZE", "PROBE", "PRONE", "PROOF", 
            "PROSE", "PROUD", "PROVE", "PRUNE", "PSALM", "PUDGY", "PULLS", "PULP", "PULSE", "PUMPS", "PUNCH", "PUPIL", 
            "PUPPY", "PUREE", "PURGE", "PURSE", "QUACK", "QUAKE", "QUALM", "QUART", "QUEEN", "QUEER", "QUICK", "QUIET", 
            "QUILT", "QUIRK", "QUITE", "QUOTA", "QUOTE", "RABBI", "RABID", "RACER", "RACES", "RACKS", "RADAR", "RADIO", 
            "RAIDS", "RAILS", "RAINY", "RAISE", "RALLY", "RAMEN", "RAMPS", "RANCH", "RANGE", "RANKS", "RAPID", "RATES", 
            "RATIO", "RAVEN", "RAZOR", "REACH", "REACT", "READS", "READY", "REALM", "REBEL", "REBUS", "REBUT", "RECAP", 
            "RECUR", "REEDY", "REEFS", "REFER", "REGAL", "REIGN", "RELAX", "RELAY", "REMIX", "RENEW", "REPAY", "REPEL", 
            "REPLY", "RESET", "RESIN", "RETRO", "RETRY", "REUSE", "REVEL", "RHEUM", "RHINO", "RHYME", "RIDER", "RIDES", 
            "RIDGE", "RIFLE", "RIGHT", "RIGID", "RINGS", "RINSE", "ROAST", "ROBIN", "ROBOT", "ROCKS", "ROCKY", "RODEO", 
            "ROGUE", "ROLES", "ROLLS", "ROMAN", "ROOFS", "ROOMS", "ROOST", "ROOTS", "ROPES", "ROSES", "ROTOR", "ROUGH", 
            "ROUND", "ROUSE", "ROUTE", "ROVER", "ROWDY", "ROYAL", "RUBY", "RUDDY", "RUGBY", "RUINS", "RULER", "RULES", 
            "RUMOR", "RUNNY", "RUSTY", "SABER", "SABLE", "SACKS", "SADLY", "SAFER", "SAFES", "SAILS", "SAINT", "SALAD", 
            "SALON", "SALSA", "SALTS", "SALTY", "SALVE", "SAMBA", "SANDS", "SANDY", "SANER", "SAPPY", "SASSY", "SATIN", 
            "SAUCE", "SAUCY", "SAUNA", "SAVED", "SAVER", "SAVES", "SAVOR", "SCALE", "SCALP", "SCALY", "SCAMP", "SCANS", 
            "SCANT", "SCARE", "SCARF", "SCARS", "SCARY", "SCENE", "SCENT", "SCOFF", "SCONE", "SCOOP", "SCOUT", "SCRAP", 
            "SCREW", "SCUBA", "SEALS", "SEAMS", "SEATS", "SEDAN", "SEEDS", "SEEDY", "SEEKS", "SEEMS", "SEIZE", "SENSE", 
            "SERUM", "SERVE", "SEVEN", "SEVER", "SEWER", "SHACK", "SHADE", "SHADY", "SHAFT", "SHAKE", "SHAKY", "SHALE", 
            "SHALL", "SHAME", "SHANK", "SHAPE", "SHARE", "SHARK", "SHARP", "SHAVE", "SHAWL", "SHEEP", "SHEER", "SHEET", 
            "SHELF", "SHELL", "SHIFT", "SHINE", "SHINY", "SHIPS", "SHIRT", "SHOCK", "SHOES", "SHONE", "SHOOT", "SHOPS", 
            "SHORE", "SHORN", "SHORT", "SHOTS", "SHOUT", "SHOVE", "SHOWN", "SHOWS", "SHOWY", "SHRED", "SHREW", "SHRUB", 
            "SHRUG", "SHUCK", "SHUNT", "SIGHT", "SIGMA", "SIGNS", "SILENT", "SILKS", "SILLY", "SILOS", "SINCE", "SINGS", 
            "SINKS", "SINUS", "SIREN", "SITES", "SIXTH", "SIXTY", "SIZED", "SIZES", "SKATE", "SKETCH", "SKEW", "SKIER", 
            "SKIES", "SKILL", "SKIMP", "SKINS", "SKIRT", "SKULL", "SKUNK", "SLACK", "SLATE", "SLEEK", "SLEEP", "SLEET", 
            "SLEPT", "SLICE", "SLICK", "SLIDE", "SLIME", "SLIMY", "SLING", "SLIPS", "SLOPE", "SLOTS", "SLOTH", "SLUMP", 
            "SMART", "SMASH", "SMEAR", "SMELL", "SMILE", "SMIRK", "SMITH", "SMOKE", "SMOKY", "SNACK", "SNAIL", "SNAKE", 
            "SNARE", "SNARL", "SNEAK", "SNEER", "SNIFF", "SNOOP", "SNORE", "SNORT", "SNOUT", "SNOWY", "SOAP", "SOBER", 
            "SOCKS", "SODA", "SOFAS", "SOFTY", "SOILS", "SOLAR", "SOLES", "SOLID", "SOLOS", "SOLVE", "SONAR", "SONGS", 
            "SONIC", "SOOTY", "SORRY", "SORTS", "SOUND", "SOUPS", "SOUTH", "SPACE", "SPADE", "SPARE", "SPARK", "SPASM", 
            "SPATE", "SPEAK", "SPEAR", "SPECK", "SPEED", "SPELL", "SPEND", "SPENT", "SPHERE", "SPICE", "SPICY", "SPIES", 
            "SPIKE", "SPILL", "SPILT", "SPINE", "SPINY", "SPIRE", "SPITE", "SPLIT", "SPOIL", "SPOKE", "SPOOF", "SPOOK", 
            "SPOOL", "SPOON", "SPORE", "SPORT", "SPOTS", "SPOUT", "SPRAY", "SPREE", "SPUD", "SPURS", "SQUAD", "SQUAT", 
            "SQUID", "STACK", "STAFF", "STAGE", "STAIN", "STAIR", "STAKE", "STALE", "STALK", "STALL", "STAMP", "STAND", 
            "STARE", "STARK", "STARS", "START", "STASH", "STATE", "STATS", "STAVE", "STAYS", "STEAD", "STEAK", "STEAL", 
            "STEAM", "STEED", "STEEL", "STEEP", "STEER", "STEMS", "STEPS", "STERN", "STEWS", "STICK", "STIFF", "STILL", 
            "STILT", "STING", "STINK", "STINT", "STIR", "STOCK", "STOIC", "STOKE", "STOLE", "STOMP", "STONE", "STONY", 
            "STOOD", "STOOL", "STOOP", "STOPS", "STORE", "STORK", "STORM", "STORY", "STOUT", "STOVE", "STRAP", "STRAW", 
            "STRAY", "STRIP", "STRUT", "STUCK", "STUDY", "STUFF", "STUMP", "STUNG", "STUNT", "STYLE", "SUAVE", "SUGAR", 
            "SUITE", "SUITS", "SULLY", "SUNNY", "SUPER", "SURGE", "SURLY", "SUSHI", "SWEAR", "SWEAT", "SWEEP", "SWEET", 
            "SWELL", "SWEPT", "SWIFT", "SWIMS", "SWINE", "SWING", "SWIPE", "SWIRL", "SWISH", "SWORD", "SWORE", "SWORN", 
            "SYRUP", "TABLE", "TABOO", "TACIT", "TACKY", "TACO", "TAILS", "TAINT", "TAKEN", "TAKER", "TAKES", "TALES", 
            "TALKS", "TALLY", "TALON", "TAMED", "TANGY", "TANKS", "TAPES", "TAPER", "TAPIR", "TARDY", "TASTE", "TASTY", 
            "TAXES", "TAXIS", "TEACH", "TEAMS", "TEARS", "TEASE", "TEETH", "TELLS", "TEMPO", "TENDS", "TENET", "TENOR", 
            "TENSE", "TENTH", "TENTS", "TEPEE", "TERMS", "TERSE", "TESTS", "TESTY", "TEXTS", "THANK", "THEFT", "THEIR", 
            "THEME", "THERE", "THESE", "THICK", "THIEF", "THIGH", "THING", "THINK", "THIRD", "THONG", "THORN", "THOSE", 
            "THREE", "THREW", "THROW", "THUGS", "THUMB", "THUMP", "THYME", "TIARA", "TIBIA", "TICKS", "TIDES", "TIDAL", 
            "TIDY", "TIGER", "TIGHT", "TILED", "TILES", "TILTS", "TIMED", "TIMER", "TIMES", "TIMID", "TINGE", "TINSEL", 
            "TINTS", "TIPSY", "TIRED", "TIRES", "TITAN", "TITLE", "TOAST", "TODAY", "TOKEN", "TOLLS", "TONAL", "TONES", 
            "TONGS", "TONIC", "TOOLS", "TOOTH", "TOPAZ", "TOPIC", "TORCH", "TORSO", "TOTAL", "TOTEM", "TOUCH", "TOUGH", 
            "TOURS", "TOWEL", "TOWER", "TOWNS", "TOXIC", "TOXIN", "TRACE", "TRACK", "TRACT", "TRADE", "TRAIL", "TRAIN", 
            "TRAIT", "TRAMP", "TRAPS", "TRASH", "TRAWL", "TRAYS", "TREAD", "TREAT", "TREES", "TREND", "TRIAD", "TRIAL", 
            "TRIBE", "TRICK", "TRIED", "TRIES", "TRILL", "TRIMS", "TRIPE", "TRIPS", "TRITE", "TROLL", "TROOP", "TROPE", 
            "TROPHY", "TROUT", "TROVE", "TRUCE", "TRUCK", "TRULY", "TRUMP", "TRUNK", "TRUSS", "TRUST", "TRUTH", "TRYING", 
            "TUBES", "TULIP", "TUMMY", "TUMOR", "TUNES", "TUNIC", "TURBO", "TURFS", "TURNS", "TURTLE", "TUSKS", "TUTOR", 
            "TWAIN", "TWANG", "TWEED", "TWEET", "TWICE", "TWIGS", "TWINE", "TWINS", "TWIRL", "TWIST", "TYING", "TYPED", 
            "TYPES", "TYPIC", "ULCER", "ULTRA", "UNCLE", "UNDER", "UNDUE", "UNION", "UNITE", "UNITS", "UNITY", "UNTIE", 
            "UNTIL", "UPPER", "UPSET", "URBAN", "URGED", "URGES", "USING", "USUAL", "UTTER", "VACATE", "VAGUE", "VALET", 
            "VALID", "VALOR", "VALUE", "VALVE", "VAPID", "VAPOR", "VASE", "VAULT", "VEGAN", "VEILS", "VEINS", "VELDT", 
            "VENOM", "VENUS", "VERBS", "VERGE", "VERSE", "VERVE", "VESTS", "VIALS", "VIBES", "VICE", "VICAR", "VICES", "VIDEO", 
            "VIEWS", "VIGIL", "VIGOR", "VILLA", "VINES", "VINYL", "VIOLA", "VIPER", "VIRAL", "VIRUS", "VISAS", "VISIT", 
            "VISOR", "VISTA", "VITAL", "VIVID", "VOCAL", "VODKA", "VOGUE", "VOICE", "VOIDS", "VOLTS", "VOMIT", "VOTED", 
            "VOTER", "VOTES", "VOUCH", "VOWED", "VOWEL", "VOWS", "WACKY", "WADER", "WADES", "WAFER", "WAGES", "WAGON", 
            "WAILS", "WAIST", "WAITS", "WAIVE", "WAKED", "WAKEN", "WAKES", "WALKS", "WALLS", "WALTZ", "WANDS", "WANTS", 
            "WARDS", "WARMS", "WARNS", "WARP", "WASTE", "WATCH", "WATER", "WATTS", "WAVED", "WAVER", "WAVES", "WAXEN", 
            "WAXES", "WEARY", "WEAVE", "WEDGE", "WEEDS", "WEEDY", "WEEKS", "WEIGH", "WEIRD", "WELLS", "WELSH", "WENCH", 
            "WERE", "WESTS", "WHACK", "WHALE", "WHARF", "WHEAT", "WHEEL", "WHERE", "WHICH", "WHILE", "WHIMS", "WHINE", 
            "WHIPS", "WHIRL", "WHISK", "WHITE", "WHOLE", "WHOOP", "WHORL", "WHOSE", "WICKS", "WIDEN", "WIDER", "WIDOW", 
            "WIDTH", "WIELD", "WINDY", "WINES", "WINGS", "WIPED", "WIPER", "WIPES", "WIRED", "WIRES", "WISER", "WISHY", 
            "WISPS", "WISPY", "WITCH", "WITTY", "WIVES", "WOMAN", "WOMBS", "WOMEN", "WONKY", "WOODS", "WOODY", "WOOLS", 
            "WOOLY", "WORDS", "WORDY", "WORKS", "WORLD", "WORMS", "WORRY", "WORSE", "WORST", "WORTH", "WOULD", "WOUND", 
            "WOVEN", "WRAPS", "WRATH", "WREAK", "WRECK", "WREST", "WRING", "WRIST", "WRITE", "WRONG", "WROTE", "WRUNG", 
            "XENON", "XEROX", "YACHT", "YARDS", "YARNS", "YAWNS", "YEARN", "YEARS", "YEAST", "YELLS", "YIELDS", "YOUNG", 
            "YOURS", "YOUTH", "ZEBRA", "ZEST", "ZESTY", "ZILCH", "ZIPPY", "ZONAL", "ZONED", "ZONES", "ZOOMS",
            "TREES", "LIONS", "SNAKS", "BIRDS", "GAMES", "KICKS", "PLANS", "WINS", "STARS", "GEMS", "BEARS", "PENS",
            "CARDS", "BOARDS", "TILES", "KEYS", "BOTTLES", "CANS", "BOOKS", "FACES", "PINS", "EGGES", "NUTS", "TACOS",
            "WALLS", "BUSSES", "COLDS", "FEELS", "HINTS", "NAMES", "BEATS", "SOCKS", "SHIRT", "GLOVE", "PIZZS", "SPOON"
        ]);

        // --- Connections Pools ---
        const normalCategoriesPool = [
            { title: "Types of Gems", words: ["AMETHYST", "RUBY", "EMERALD", "SAPPHIRE"] },
            { title: "Pizza Toppings", words: ["PEPPERONI", "MUSHROOM", "OLIVE", "ONION"] },
            { title: "Things with Keys", words: ["PIANO", "KEYBOARD", "MAP", "LOCKSMITH"] },
            { title: "Tech Giants", words: ["APPLE", "GOOGLE", "MICROSOFT", "AMAZON"] },
            { title: "Dividing Structures", words: ["FENCE", "GATE", "HEDGE", "WALL"] },
            { title: "Winter Olympics Sports", words: ["CURL", "LUGE", "SKATE", "SKI"] },
            { title: "Common Recyclables", words: ["BOTTLE", "BOX", "CAN", "NEWSPAPER"] },
            { title: "Planets", words: ["MARS", "VENUS", "JUPITER", "SATURN"] },
            { title: "Deck of Cards Components", words: ["HEART", "CLUB", "SPADE", "DIAMOND"] },
            { title: "Synonyms for Fast", words: ["QUICK", "SWIFT", "RAPID", "FLEET"] }
        ];

        const hardCategoriesPool = [
            { title: "Anagrams", words: ["LISTEN", "SILENT", "ENLIST", "TINSEL"] },
            { title: "Words with 'CAT' inside", words: ["SCATTER", "VACATE", "EDUCATE", "DELICATE"] },
            { title: "Prefixes for 'CYCLE'", words: ["BI", "TRI", "UNI", "MOTOR"] },
            { title: "Greek Alphabet Letters", words: ["ALPHA", "BETA", "GAMMA", "DELTA"] },
            { title: "Fictional Bears", words: ["POOH", "PADDINGTON", "BALOO", "YOGI"] },
            { title: "Words ending in 'BERRY'", words: ["STRAW", "BLUE", "BLACK", "RASP"] },
            { title: "Types of Knots", words: ["BOWLINE", "HITCH", "SQUARE", "SLIP"] },
            { title: "Starts with a Body Part", words: ["HANDBOOK", "FOOTNOTE", "EARDRUM", "EYEBALL"] },
            { title: "___ Board Compounds", words: ["DART", "HOVER", "KEY", "SURF"] },
            { title: "Things that are pitched", words: ["TENT", "BASEBALL", "IDEA", "VOICE"] },
            { title: "Things you can catch", words: ["COLD", "BUS", "BREATH", "FEELINGS"] },
            { title: "Synonyms for 'Nonsense'", words: ["BALONEY", "HOGWASH", "MALARKEY", "DRIVEL"] },
            { title: "Can be cracked", words: ["EGG", "JOKE", "SAFE", "WHIP"] },
            { title: "Things that have rings", words: ["SATURN", "TREE", "TELEPHONE", "CIRCUS"] },
            { title: "Words with silent 'B'", words: ["COMB", "DEBT", "THUMB", "DOUBT"] },
            { title: "Things you can draw", words: ["PICTURE", "BREATH", "BLOOD", "BLANK"] },
            { title: "Things you can strike", words: ["MATCH", "POSE", "DEAL", "BALANCE"] },
            { title: "___ Cake Varieties", words: ["POUND", "SPONGE", "CARROT", "MARBLE"] },
            { title: "Words pronounced like letters", words: ["BEE", "EYE", "JAY", "TEA"] },
            { title: "Palindromes", words: ["RACECAR", "KAYAK", "RADAR", "LEVEL"] },
            { title: "Vowel-Heavy Words", words: ["EDUCATION", "DIALOGUE", "SEQUOIA", "FACETIOUS"] },
            { title: "Things with a 'Head'", words: ["NAIL", "LETTUCE", "BED", "PIN"] },
            { title: "Homophones of Animals", words: ["BARE", "DEAR", "HOARSE", "WAIL"] },
            { title: "Associated with 'Time'", words: ["MACHINE", "CAPSULE", "ZONE", "WARP"] },
            { title: "Things you can break", words: ["HEART", "PROMISE", "RECORD", "ICE"] },
            { title: "Starts with a Musical Note", words: ["DONUT", "REPLY", "MIRROR", "FABLE"] },
            { title: "Things with 'Teeth'", words: ["COMB", "GEAR", "SAW", "ZIPPER"] },
            { title: "Excellent Synonyms", words: ["STELLAR", "SUPERB", "OUTSTANDING", "PRIME"] },
            { title: "Things that run", words: ["RIVER", "NOSE", "CANDIDATE", "FRIDGE"] },
            { title: "Things you can drop", words: ["BEAT", "HINT", "NAME", "PIN"] },
            { title: "___ Paper Varieties", words: ["WAX", "TOILET", "SCRAP", "WALL"] },
            { title: "Things with shells", words: ["TURTLE", "EGG", "NUT", "TACO"] }
        ];

        // --- Word Chain Puzzles (Valid two-word phrases or compound words) ---
        const chainPuzzlesEasy = [
            ["FIRE", "WOOD", "WORK", "SHOP", "LIFT"],
            ["PLAY", "GROUND", "WATER", "MARK", "DOWN"],
            ["FOOT", "BALL", "PARK", "WAY", "SIDE"],
            ["STAR", "FISH", "BOWL", "GAME", "PLAN"],
            ["BASE", "BALL", "BOY", "SCOUT", "MASTER"],
            ["OVER", "TIME", "PIECE", "WORK", "HORSE"],
            ["BACK", "PACK", "MULE", "KICK", "STAND"],
            ["OUT", "SIDE", "TRACK", "SUIT", "CASE", "WORK"],
            ["ICE", "CREAM", "PUFF", "PASTRY", "CHEF", "HAT"],
            ["SNOW", "MAN", "POWER", "PLAY", "TIME", "KEEPER"]
        ];

        const chainPuzzlesHard = [
            ["BLACK", "MAIL", "BOX", "CAR", "WASH", "OUT", "POST", "CARD"],
            ["BLUE", "BERRY", "BUSH", "FIRE", "WOOD", "WORK", "SHOP", "LIFT"],
            ["GRAND", "STAND", "POINT", "BLANK", "CHECK", "BOOK", "MARK", "DOWN"],
            ["GREEN", "HOUSE", "FLY", "PAPER", "WEIGHT", "ROOM", "MATE", "SHIP"],
            ["WHITE", "WASH", "OUT", "POST", "CARD", "BOARD", "WALK", "WAY"],
            ["EARTH", "WORM", "HOLE", "PUNCH", "BOWL", "GAME", "PLAN", "BOOK"],
            ["NIGHT", "CLUB", "HOUSE", "BOAT", "SHOE", "LACE", "WORK", "OUT"],
            ["RAIN", "BOW", "TIE", "BREAK", "DOWN", "FALL", "OUT", "CAST"],
            ["HEAD", "LIGHT", "HOUSE", "WORK", "HORSE", "SHOE", "HORN", "PIPE"],
            ["CROSS", "BOW", "STRING", "BEAN", "BAG", "PIPE", "LINE", "UP"]
        ];

        // --- System State ---
        let currentMode = "menu"; // "menu", "connections", "word-streak-solo", "word-streak-vs", "word-chain-easy", "word-chain-hard"
        let currentUsername = "";
        let currentPin = "";
        let activeBindingAction = null;
        const keybinds = { submit: 'Enter', randomize: ' ', restart: 'r', clear: 'Escape' };
        
        let wrongAnswerShake = true;
        let performanceMode = false;
        let reducedMotion = false;

        // User Stats
        let userHighStreak = 0;
        let currentStreak = 0;
        let userChainHighStreak = 0;
        let currentChainStreak = 0;

        // Connections State
        let connectionsHardMode = false;
        let connectionsLives = 4;
        let currentConnCategories = [];
        let connectionsActiveWords = [];
        let connectionsSelected = [];
        let connectionsSolved = [];

        // Word Streak State
        let targetWord = "";
        let streakRow = 0;
        let streakCol = 0;
        let currentStreakGuess = "";
        let isStreakGameOver = false;
        const maxStreakRows = 6;
        const maxStreakCols = 5;

        // Opponent Simulated State
        let opponentStreakRow = 0;
        let isOpponentFinished = false;

        // Word Chain State
        let currentChainDifficulty = "easy";
        let currentChainPuzzle = [];
        let chainGuesses = [];
        let chainHints = [];
        let chainLives = 10;
        let isChainGameOver = false;
        
        // Timeout Tracker to prevent race conditions & control Bot
        let activeTimeouts = [];

        function safeTimeout(fn, delay) {
            const id = setTimeout(fn, delay);
            activeTimeouts.push(id);
            return id;
        }

        function clearAllTimeouts() {
            activeTimeouts.forEach(id => clearTimeout(id));
            activeTimeouts = [];
        }

        // --- Initial Window Setup ---
        window.onload = function() {
            updateDateTime();
            setInterval(updateDateTime, 1000);
            
            const activeSession = localStorage.getItem('profox_active_session');
            if (activeSession) {
                const sessionParts = activeSession.split('_');
                if (sessionParts.length === 2) {
                    currentUsername = sessionParts[0];
                    currentPin = sessionParts[1];
                    loadAccountStats();
                    closeModal('username-modal');
                }
            } else {
                renderNotLoggedInProfileBar();
            }
            loadLeaderboard();
        };

        function updateDateTime() {
            const now = new Date();
            const options = { weekday: 'short', month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' };
            const dateTimeDisplay = document.getElementById('datetime-display');
            if (dateTimeDisplay) {
                dateTimeDisplay.innerText = now.toLocaleString('en-US', options);
            }
        }

        function renderNotLoggedInProfileBar() {
            document.getElementById('menu-profile-bar').innerHTML = `
                <span>👉 Please log in or sign up to save streaks!</span>
                <span class="arrow-indicator">👉</span>
                <button class="text-btn" style="padding: 4px 14px; font-size:0.9rem;" onclick="openLoginModal()">Login / Sign Up 🔑</button>
            `;
        }

        // --- Nickname & Password Account Management ---
        function submitUsername() {
            const nameInput = document.getElementById('username-input');
            const pinInput = document.getElementById('pin-input');
            const valName = nameInput.value.trim();
            const valPin = pinInput.value.trim();

            if (valName.length < 2) {
                showToast("Name must be at least 2 characters!");
                return;
            }
            if (valPin.length < 4) {
                showToast("Password must be at least 4 characters!");
                return;
            }

            const lowerName = valName.toLowerCase();
            let credentials = localStorage.getItem('profox_credentials_db');
            credentials = credentials ? JSON.parse(credentials) : {};

            if (credentials[lowerName]) {
                if (credentials[lowerName].password === valPin) {
                    currentUsername = credentials[lowerName].originalName;
                    currentPin = valPin;
                    showToast(`Successfully logged in as ${currentUsername}!`);
                } else {
                    // Strict security check for incorrect passwords
                    showToast("Incorrect password! Access Denied. 🚫");
                    pinInput.value = ""; // Clear the wrong password so they have to re-type
                    
                    // Add a shake animation to the modal to indicate failure
                    const loginModal = document.querySelector('#username-modal .modal-content');
                    loginModal.classList.remove('shake-element');
                    void loginModal.offsetWidth; // Trigger DOM reflow
                    loginModal.classList.add('shake-element');
                    return;
                }
            } else {
                credentials[lowerName] = { originalName: valName, password: valPin };
                localStorage.setItem('profox_credentials_db', JSON.stringify(credentials));
                currentUsername = valName;
                currentPin = valPin;
                showToast(`New account created: ${currentUsername}!`);
            }

            localStorage.setItem('profox_active_session', `${currentUsername}_${currentPin}`);
            loadAccountStats();
            closeModal('username-modal');
            backToMainMenu();
        }

        function loadAccountStats() {
            if (!currentUsername || !currentPin) return;
            const profileKey = `profox_user_${currentUsername.toLowerCase()}_${currentPin}`;
            let stats = localStorage.getItem(profileKey);

            if (stats) {
                try {
                    const parsed = JSON.parse(stats);
                    userHighStreak = parsed.highStreak || 0;
                    currentStreak = parsed.currentStreak || 0;
                    userChainHighStreak = parsed.chainHighStreak || 0;
                    currentChainStreak = parsed.chainCurrentStreak || 0;
                } catch(e) {
                    userHighStreak = 0;
                    currentStreak = 0;
                    userChainHighStreak = 0;
                    currentChainStreak = 0;
                }
            } else {
                userHighStreak = 0;
                currentStreak = 0;
                userChainHighStreak = 0;
                currentChainStreak = 0;
                saveAccountStats();
            }

            document.getElementById('menu-profile-bar').innerHTML = `
                <span>👤 Logged in as: <strong>${currentUsername}</strong></span>
                <button class="text-btn" style="padding: 2px 10px; font-size:0.75rem; margin-left: 10px;" onclick="triggerEditNickname()">Switch Account</button>
            `;
            updateHUDStats();
            loadLeaderboard();
        }

        function saveAccountStats() {
            if (!currentUsername || !currentPin) return;
            const profileKey = `profox_user_${currentUsername.toLowerCase()}_${currentPin}`;
            const statsObj = { 
                highStreak: userHighStreak, 
                currentStreak: currentStreak,
                chainHighStreak: userChainHighStreak,
                chainCurrentStreak: currentChainStreak
            };
            localStorage.setItem(profileKey, JSON.stringify(statsObj));
            
            let scoresIndex = localStorage.getItem('profox_scores_index');
            let index = scoresIndex ? JSON.parse(scoresIndex) : {};
            index[currentUsername] = Math.max(index[currentUsername] || 0, userHighStreak);
            localStorage.setItem('profox_scores_index', JSON.stringify(index));
        }

        function openLoginModal() {
            document.getElementById('username-input').value = currentUsername || "";
            document.getElementById('pin-input').value = ""; // Security wipe: always require password when switching
            document.getElementById('username-modal').classList.add('active');
        }

        function triggerEditNickname() {
            closeModal('settings-modal');
            openLoginModal();
        }

        // --- Navigation Routing ---
        function enterGameMode(mode) {
            if (!currentUsername || !currentPin) {
                openLoginModal();
                showToast("Please log in or sign up first!");
                return;
            }

            currentMode = mode;
            document.getElementById('menu-screen').style.display = 'none';
            
            const connScreen = document.getElementById('connections-screen');
            const streakScreen = document.getElementById('word-streak-screen');
            const chainScreen = document.getElementById('word-chain-screen');
            const hudBadge = document.getElementById('hud-stats-badge');

            connScreen.style.display = 'none';
            streakScreen.style.display = 'none';
            chainScreen.style.display = 'none';

            if (mode.startsWith('connections')) {
                connScreen.style.display = 'flex';
                hudBadge.style.display = 'block';
                
                connectionsHardMode = (mode === 'connections-hard');
                document.getElementById('connections-title').innerText = connectionsHardMode ? "Connections (Hard Mode) 💀" : "Connections ☀️";
                restartConnectionsGame();
            } else if (mode.startsWith('word-streak')) {
                streakScreen.style.display = 'flex';
                hudBadge.style.display = 'block';
                
                const opponentColumn = document.getElementById('opponent-match-column');
                const wordStreakTitle = document.getElementById('word-streak-title');
                const instructions = document.getElementById('word-streak-instructions');

                if (mode === 'word-streak-solo') {
                    opponentColumn.style.display = 'none';
                    wordStreakTitle.innerText = "Word Streak (Solo) 👤";
                    instructions.innerText = "Narrow down the secret 5-letter word!";
                } else if (mode === 'word-streak-vs') {
                    opponentColumn.style.display = 'flex';
                    wordStreakTitle.innerText = "Word Streak (VS Bot) 🤖";
                    instructions.innerText = "Race against the Bot to crack the secret word!";
                }

                startNewWordStreakGame();
            } else if (mode.startsWith('word-chain')) {
                chainScreen.style.display = 'flex';
                hudBadge.style.display = 'block';
                
                currentChainDifficulty = mode === 'word-chain-hard' ? 'hard' : 'easy';
                document.getElementById('word-chain-title').innerText = currentChainDifficulty === 'hard' ? "Word Chain (Hard) 💀" : "Word Chain (Easy) 🔗";
                
                startChainGame();
            }
        }

        function backToMainMenu() {
            // Anti-cheat checks for mid-match abandoning
            if (currentMode.startsWith('word-streak') && streakRow > 0 && !isStreakGameOver) {
                currentStreak = 0;
                saveAccountStats();
                showToast("Streak reset! No leaving mid-match! ⚠️");
            } else if (currentMode.startsWith('word-chain') && !isChainGameOver && chainGuesses.some(g => g.length > 0)) {
                currentChainStreak = 0;
                saveAccountStats();
                showToast("Chain Streak reset! No leaving mid-match! ⚠️");
            }

            clearAllTimeouts();
            currentMode = "menu";
            
            document.getElementById('connections-screen').style.display = 'none';
            document.getElementById('word-streak-screen').style.display = 'none';
            document.getElementById('word-chain-screen').style.display = 'none';
            document.getElementById('menu-screen').style.display = 'flex';
            document.getElementById('hud-stats-badge').style.display = 'none';
            
            if (!currentUsername) {
                renderNotLoggedInProfileBar();
            }
            updateHUDStats();
        }

        // --- GAME 1: CONNECTIONS LOGIC ---
        function restartConnectionsGame() {
            clearAllTimeouts();
            closeModal('notification-modal');
            connectionsLives = connectionsHardMode ? 1 : 4;
            updateConnectionsLivesHUD();

            const pool = connectionsHardMode ? hardCategoriesPool : normalCategoriesPool;
            const shuffledPool = [...pool].sort(() => 0.5 - Math.random());
            currentConnCategories = shuffledPool.slice(0, 4);

            connectionsActiveWords = [];
            connectionsSelected = [];
            connectionsSolved = [];

            currentConnCategories.forEach(cat => {
                cat.words.forEach(word => {
                    connectionsActiveWords.push({ text: word, categoryTitle: cat.title });
                });
            });

            shuffleArray(connectionsActiveWords);
            renderConnectionsGrid();
            updateHUDStats();
        }

        function shuffleConnectionsGrid() {
            shuffleArray(connectionsActiveWords);
            connectionsSelected = [];
            renderConnectionsGrid();
        }

        function updateConnectionsLivesHUD() {
            const dotsElement = document.getElementById('lives-dots');
            if (connectionsHardMode) {
                dotsElement.innerHTML = "INSTANT DEATH (1 Life)";
                dotsElement.className = "lives-hard-mode";
            } else {
                dotsElement.className = "";
                let dots = "";
                for (let i = 0; i < connectionsLives; i++) dots += "●";
                for (let i = connectionsLives; i < 4; i++) dots += "○";
                dotsElement.innerText = dots;
            }
        }

        function renderConnectionsGrid() {
            const grid = document.getElementById('connections-grid');
            grid.innerHTML = '';

            connectionsSolved.forEach(cat => {
                const row = document.createElement('div');
                row.className = 'solved-row';
                row.innerHTML = `
                    <div class="solved-category">${cat.title}</div>
                    <div class="solved-words">${cat.words.join(', ')}</div>
                `;
                grid.appendChild(row);
            });

            connectionsActiveWords.forEach((wordObj, index) => {
                const card = document.createElement('div');
                card.className = 'card';
                card.textContent = wordObj.text;
                card.dataset.index = index;
                if (connectionsSelected.includes(index)) card.classList.add('selected');
                card.addEventListener('click', () => toggleSelectConnection(index, card));
                grid.appendChild(card);
            });
        }

        function toggleSelectConnection(index, el) {
            const pos = connectionsSelected.indexOf(index);
            if (pos > -1) {
                connectionsSelected.splice(pos, 1);
                el.classList.remove('selected');
            } else {
                if (connectionsSelected.length < 4) {
                    connectionsSelected.push(index);
                    el.classList.add('selected');
                }
            }
        }

        function submitConnectionsGuess() {
            if (connectionsSelected.length !== 4) {
                showToast("Select 4 items first!");
                return;
            }

            const selectedObjs = connectionsSelected.map(idx => connectionsActiveWords[idx]);
            const firstCategory = selectedObjs[0].categoryTitle;
            const isMatch = selectedObjs.every(word => word.categoryTitle === firstCategory);

            if (isMatch) {
                const matchedCat = currentConnCategories.find(c => c.title === firstCategory);
                connectionsSolved.push(matchedCat);
                const wordsToRemove = selectedObjs.map(o => o.text);
                connectionsActiveWords = connectionsActiveWords.filter(o => !wordsToRemove.includes(o.text));

                connectionsSelected = [];
                renderConnectionsGrid();

                if (connectionsActiveWords.length === 0) {
                    safeTimeout(() => {
                        showPopupResult("🎉 Excellent Work!", "You successfully classified all categories!", "connections", true);
                    }, 300);
                }
            } else {
                connectionsLives--;
                updateConnectionsLivesHUD();

                if (wrongAnswerShake) {
                    const gridEl = document.getElementById('connections-grid');
                    gridEl.classList.remove('shake-element');
                    void gridEl.offsetWidth; // trigger reflow
                    gridEl.classList.add('shake-element');
                }

                if (connectionsLives <= 0) {
                    showPopupResult("💀 Out of Moves", connectionsHardMode ? "Hard Mode allows zero mistakes!" : "No remaining mistakes available. Give it another try!", "connections", false);
                    return;
                }

                const counts = {};
                selectedObjs.forEach(o => { counts[o.categoryTitle] = (counts[o.categoryTitle] || 0) + 1; });
                if (Math.max(...Object.values(counts)) === 3) showToast("One Away!");

                document.querySelectorAll('.card.selected').forEach(card => card.classList.remove('selected'));
                connectionsSelected = [];
            }
        }


        // --- GAME 2: WORD STREAK LOGIC ---
        function startNewWordStreakGame() {
            clearAllTimeouts();

            const poolArray = Array.from(validWords);
            targetWord = poolArray[Math.floor(Math.random() * poolArray.length)].toUpperCase();
            
            streakRow = 0;
            streakCol = 0;
            currentStreakGuess = "";
            isStreakGameOver = false;

            opponentStreakRow = 0;
            isOpponentFinished = false;

            createStreakBoard("streak-board", false);
            if (currentMode === 'word-streak-vs') {
                createStreakBoard("opponent-board", true);
                startBotLoop(); // Trigger asynchronous bot play
            }
            createStreakKeyboard();
            updateHUDStats();
        }

        function restartStreakGame() {
            closeModal('notification-modal');
            if (streakRow > 0 && !isStreakGameOver) {
                currentStreak = 0;
                saveAccountStats();
                updateHUDStats();
                showToast("Streak reset! No quitting mid-match! ⚠️");
            }
            startNewWordStreakGame();
        }

        function createStreakBoard(boardId, isOpponent) {
            const board = document.getElementById(boardId);
            if (!board) return;
            board.innerHTML = '';
            for (let r = 0; r < maxStreakRows; r++) {
                const row = document.createElement('div');
                row.className = 'streak-row';
                row.id = `${isOpponent ? 'orow' : 'srow'}-${r}`;
                for (let c = 0; c < maxStreakCols; c++) {
                    const tile = document.createElement('div');
                    tile.className = 'streak-tile';
                    tile.id = `${isOpponent ? 'otile' : 'stile'}-${r}-${c}`;
                    row.appendChild(tile);
                }
                board.appendChild(row);
            }
        }

        function createStreakKeyboard() {
            const layout = [
                ["Q", "W", "E", "R", "T", "Y", "U", "I", "O", "P"],
                ["A", "S", "D", "F", "G", "H", "J", "K", "L"],
                ["ENTER", "Z", "X", "C", "V", "B", "N", "M", "DELETE"]
            ];
            const kbContainer = document.getElementById('streak-keyboard');
            kbContainer.innerHTML = '';

            layout.forEach(keys => {
                const row = document.createElement('div');
                row.className = 'keyboard-row';
                keys.forEach(k => {
                    const btn = document.createElement('button');
                    btn.textContent = k;
                    btn.className = 'key';
                    btn.id = `skey-${k}`;
                    if (k === "ENTER" || k === "DELETE") btn.classList.add('large-key');

                    btn.addEventListener('click', () => handleStreakKeyPress(k));
                    row.appendChild(btn);
                });
                kbContainer.appendChild(row);
            });
        }

        function handleStreakKeyPress(key) {
            if (isStreakGameOver) return;

            if (key === 'DELETE') {
                if (streakCol > 0) {
                    streakCol--;
                    currentStreakGuess = currentStreakGuess.slice(0, -1);
                    const tile = document.getElementById(`stile-${streakRow}-${streakCol}`);
                    if (tile) {
                        tile.textContent = "";
                        tile.removeAttribute('data-state');
                    }
                }
            } else if (key === 'ENTER') {
                if (currentStreakGuess.length === maxStreakCols) {
                    submitStreakGuess();
                } else {
                    shakeStreakRow(streakRow);
                    showToast("Need 5 letters!");
                }
            } else {
                if (streakCol < maxStreakCols) {
                    const tile = document.getElementById(`stile-${streakRow}-${streakCol}`);
                    if (tile) {
                        tile.textContent = key;
                        tile.setAttribute('data-state', 'active');
                        currentStreakGuess += key;
                        streakCol++;
                    }
                }
            }
        }

        function submitStreakGuess() {
            const guess = currentStreakGuess.toUpperCase();
            
            if (!validWords.has(guess)) {
                shakeStreakRow(streakRow);
                showToast("Not in word list!");
                return;
            }

            const activeRowToFlip = streakRow;
            const target = targetWord;
            const guessLetters = guess.split('');
            const targetLetters = target.split('');
            const rowStatuses = Array(maxStreakCols).fill('absent');

            for (let i = 0; i < maxStreakCols; i++) {
                if (guessLetters[i] === targetLetters[i]) {
                    rowStatuses[i] = 'correct';
                    targetLetters[i] = null;
                    guessLetters[i] = null;
                }
            }

            for (let i = 0; i < maxStreakCols; i++) {
                if (guessLetters[i] === null) continue;
                const matchIdx = targetLetters.indexOf(guessLetters[i]);
                if (matchIdx !== -1) {
                    rowStatuses[i] = 'present';
                    targetLetters[matchIdx] = null;
                }
            }

            const playerWonThisTurn = (guess === target);
            if (!playerWonThisTurn && streakRow < maxStreakRows - 1) {
                streakRow++;
                streakCol = 0;
                currentStreakGuess = "";
            } else {
                isStreakGameOver = true;
            }

            for (let i = 0; i < maxStreakCols; i++) {
                const tile = document.getElementById(`stile-${activeRowToFlip}-${i}`);
                const letter = guess[i];
                safeTimeout(() => {
                    if (tile) {
                        tile.classList.add('flip');
                        safeTimeout(() => {
                            tile.setAttribute('data-status', rowStatuses[i]);
                            updateStreakKeyStatus(letter, rowStatuses[i]);
                        }, 200);
                    }
                }, i * 100);
            }

            safeTimeout(() => {
                if (playerWonThisTurn) {
                    handleStreakWin();
                } else if (isStreakGameOver) {
                    handleStreakLoss();
                }
            }, maxStreakCols * 100 + 250);
        }

        // --- BOT SIMULATOR ---
        function startBotLoop() {
            if (currentMode !== 'word-streak-vs' || isStreakGameOver || isOpponentFinished) return;
            const botDelay = Math.floor(Math.random() * 3000) + 2500; 
            safeTimeout(() => {
                if (!isStreakGameOver && !isOpponentFinished) {
                    executeBotTurn();
                }
            }, botDelay);
        }

        function executeBotTurn() {
            if (isOpponentFinished || opponentStreakRow >= maxStreakRows || isStreakGameOver) return;

            let botGuess = "";
            const currentTurn = opponentStreakRow;
            const targetArr = targetWord.split('');
            const pool = Array.from(validWords);

            if (currentTurn === 0) {
                const starters = ["ARISE", "STARE", "ROAST", "CRANE", "SLATE", "AUDIO", "REACT", "TRAIN"];
                botGuess = starters[Math.floor(Math.random() * starters.length)];
            } else {
                if (Math.random() < 0.25) {
                    botGuess = pool[Math.floor(Math.random() * pool.length)];
                } else {
                    let matches = pool.filter(w => {
                        let shareCount = 0;
                        for (let x = 0; x < 5; x++) {
                            if (w[x] === targetArr[x]) shareCount++;
                        }
                        return shareCount >= Math.floor(currentTurn / 2) + 1; 
                    });
                    botGuess = matches.length > 0 ? matches[Math.floor(Math.random() * matches.length)] : pool[Math.floor(Math.random() * pool.length)];
                }
            }

            botGuess = botGuess.toUpperCase();
            const botRow = opponentStreakRow;
            const botGuessLetters = botGuess.split('');
            const botTargetLetters = targetWord.split('');
            const botStatuses = Array(maxStreakCols).fill('absent');

            for (let i = 0; i < maxStreakCols; i++) {
                if (botGuessLetters[i] === botTargetLetters[i]) {
                    botStatuses[i] = 'correct';
                    botTargetLetters[i] = null;
                    botGuessLetters[i] = null;
                }
            }
            for (let i = 0; i < maxStreakCols; i++) {
                if (botGuessLetters[i] === null) continue;
                const matchIdx = botTargetLetters.indexOf(botGuessLetters[i]);
                if (matchIdx !== -1) {
                    botStatuses[i] = 'present';
                    botTargetLetters[matchIdx] = null;
                }
            }

            for (let i = 0; i < maxStreakCols; i++) {
                const tile = document.getElementById(`otile-${botRow}-${i}`);
                if (tile) {
                    tile.textContent = botGuess[i];
                    safeTimeout(() => {
                        tile.classList.add('flip');
                        safeTimeout(() => {
                            tile.setAttribute('data-status', botStatuses[i]);
                        }, 200);
                    }, i * 100);
                }
            }

            if (botGuess === targetWord) {
                isOpponentFinished = true;
                safeTimeout(() => {
                    if (!isStreakGameOver) { 
                        handleStreakLoss(`The Bot guessed <strong>${targetWord}</strong> before you!`);
                    }
                }, maxStreakCols * 100 + 250);
            } else {
                opponentStreakRow++;
                if (opponentStreakRow >= maxStreakRows) {
                    isOpponentFinished = true;
                    showToast("The Bot ran out of guesses! 🤖👎");
                } else {
                    startBotLoop();
                }
            }
        }

        function updateStreakKeyStatus(letter, status) {
            const btn = document.getElementById(`skey-${letter}`);
            if (!btn) return;
            const curr = btn.getAttribute('data-status');
            if (curr === 'correct') return;
            if (curr === 'present' && status === 'absent') return;
            btn.setAttribute('data-status', status);
        }

        function handleStreakWin() {
            isStreakGameOver = true;
            currentStreak++;
            if (currentStreak > userHighStreak) {
                userHighStreak = currentStreak;
            }
            saveAccountStats();
            updateHUDStats();

            let message = `You guessed <strong>${targetWord}</strong> correctly! `;
            if (currentMode === 'word-streak-vs') {
                if (isOpponentFinished) {
                    message += "You outsmarted the Bot after it failed!";
                } else {
                    message += "You beat the Bot to the answer!";
                }
            }

            safeTimeout(() => {
                showPopupResult("🎉 Victory!", `${message}<br>Your current consecutive streak is <strong>${currentStreak}</strong>!`, "streak", true);
            }, 600);
        }

        function handleStreakLoss(customMsg) {
            isStreakGameOver = true;
            const correctWord = targetWord;
            currentStreak = 0;
            saveAccountStats();
            updateHUDStats();

            let outcomeMsg = customMsg || `The target word was <strong>${correctWord}</strong>. You ran out of turns!`;

            safeTimeout(() => {
                showPopupResult("💔 Match Lost", `${outcomeMsg}<br>Your current streak has reset back to 0.`, "streak", false);
            }, 600);
        }

        function shakeStreakRow(rowId) {
            const row = document.getElementById(`srow-${rowId}`);
            if (!row) return;
            row.classList.add('shake');
            setTimeout(() => row.classList.remove('shake'), 400);
        }


        // --- GAME 3: WORD CHAIN LOGIC ---
        function startChainGame() {
            clearAllTimeouts();
            closeModal('notification-modal');
            isChainGameOver = false;
            chainLives = 10;
            
            const pool = currentChainDifficulty === 'hard' ? chainPuzzlesHard : chainPuzzlesEasy;
            currentChainPuzzle = pool[Math.floor(Math.random() * pool.length)];
            
            chainGuesses = Array(currentChainPuzzle.length - 2).fill("");
            chainHints = Array(currentChainPuzzle.length - 2).fill(0);
            
            updateChainHUD();
            renderChainBoard();
            updateHUDStats();
        }

        function updateChainHUD() {
            const display = document.getElementById('chain-lives-display');
            if (display) {
                display.innerHTML = `Mistakes remaining: <span id="chain-lives-dots">` + 
                    "●".repeat(chainLives) + "○".repeat(10 - chainLives) + `</span>`;
            }
        }

        function renderChainBoard() {
            const board = document.getElementById('chain-board');
            board.innerHTML = '';
            
            const startDiv = document.createElement('div');
            startDiv.className = 'chain-word fixed';
            startDiv.innerText = currentChainPuzzle[0];
            board.appendChild(startDiv);

            for(let i = 1; i < currentChainPuzzle.length - 1; i++) {
                const inputIdx = i - 1;
                const input = document.createElement('input');
                input.type = 'text';
                input.className = 'chain-input';
                input.id = `chain-input-${inputIdx}`;
                
                if (chainHints[inputIdx] > 0) {
                    const targetWord = currentChainPuzzle[i];
                    const hintStr = targetWord.substring(0, chainHints[inputIdx]);
                    input.placeholder = hintStr + "_".repeat(targetWord.length - hintStr.length);
                } else {
                    input.placeholder = "???";
                }

                if (chainGuesses[inputIdx] === currentChainPuzzle[i]) {
                    input.value = currentChainPuzzle[i];
                    input.classList.add('correct');
                    input.readOnly = true;
                } else {
                    input.value = chainGuesses[inputIdx]; 
                }

                input.addEventListener('input', (e) => {
                    chainGuesses[inputIdx] = e.target.value.toUpperCase();
                    e.target.value = chainGuesses[inputIdx];
                });

                board.appendChild(input);
            }

            const endDiv = document.createElement('div');
            endDiv.className = 'chain-word fixed';
            endDiv.innerText = currentChainPuzzle[currentChainPuzzle.length - 1];
            board.appendChild(endDiv);
        }

        function submitChainGuesses() {
            if (isChainGameOver) return;
            
            let allCorrect = true;
            let madeMistake = false;

            for(let i = 1; i < currentChainPuzzle.length - 1; i++) {
                const inputIdx = i - 1;
                if (chainGuesses[inputIdx] === currentChainPuzzle[i]) {
                    continue; 
                }

                const inputEl = document.getElementById(`chain-input-${inputIdx}`);
                
                if (chainGuesses[inputIdx] === currentChainPuzzle[i]) {
                    inputEl.classList.add('correct');
                } else {
                    allCorrect = false;
                    if (chainGuesses[inputIdx].length > 0) { 
                        madeMistake = true;
                        chainHints[inputIdx] = Math.min(chainHints[inputIdx] + 1, currentChainPuzzle[i].length - 1);
                        
                        inputEl.classList.remove('wrong');
                        void inputEl.offsetWidth; 
                        inputEl.classList.add('wrong');
                        
                        // Automatically type the hinted letters into the input field!
                        chainGuesses[inputIdx] = currentChainPuzzle[i].substring(0, chainHints[inputIdx]); 
                    }
                }
            }

            if (allCorrect) {
                handleChainWin();
            } else if (madeMistake) {
                chainLives--;
                updateChainHUD();
                showToast("Incorrect! A hint letter has been revealed.");
                renderChainBoard(); 
                
                if (chainLives <= 0) {
                    handleChainLoss();
                }
            } else {
                showToast("Please fill in the missing words!");
            }
        }

        function handleChainWin() {
            isChainGameOver = true;
            currentChainStreak++;
            if (currentChainStreak > userChainHighStreak) {
                userChainHighStreak = currentChainStreak;
            }
            saveAccountStats();
            updateHUDStats();

            showPopupResult("🎉 Chain Complete!", `Great logic! Your current Chain Streak is <strong>${currentChainStreak}</strong>!`, "chain", true);
        }

        function handleChainLoss() {
            isChainGameOver = true;
            currentChainStreak = 0;
            saveAccountStats();
            updateHUDStats();
            
            const missingWords = currentChainPuzzle.slice(1, -1).join(", ");
            showPopupResult("💀 Broken Link", `You ran out of mistakes! The missing words were: <strong>${missingWords}</strong>.`, "chain", false);
        }


        // --- MODALS & NOTIFICATION MANAGER ---
        let currentModalCallbackAction = null;

        function showPopupResult(title, message, gameMode, isWin) {
            document.getElementById('notification-title').innerText = title;
            document.getElementById('notification-message').innerHTML = message;
            
            const actionBtn = document.getElementById('notification-action-btn');
            const menuBtn = document.getElementById('notification-menu-btn');
            menuBtn.style.display = 'inline-block';

            if (gameMode === "connections") {
                actionBtn.innerText = "Try Again";
                currentModalCallbackAction = restartConnectionsGame;
            } else if (gameMode === "streak") {
                actionBtn.innerText = "Next Match";
                currentModalCallbackAction = restartStreakGame;
            } else if (gameMode === "chain") {
                actionBtn.innerText = "Next Puzzle";
                currentModalCallbackAction = startChainGame;
            }

            document.getElementById('notification-modal').classList.add('active');
        }

        function handleNotificationAction() {
            if (currentModalCallbackAction) {
                currentModalCallbackAction();
            }
        }

        function returnToMainMenuFromModal() {
            closeModal('notification-modal');
            backToMainMenu();
        }

        // --- GLOBAL TOASTS ---
        let toastTimeout;
        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.innerText = message;
            toast.classList.add('show');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => toast.classList.remove('show'), 2500);
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('active');
            activeBindingAction = null;
        }

        // --- PREFERENCES & SETTINGS ---
        function openSettings() {
            document.getElementById('settings-modal').classList.add('active');
        }

        function toggleThemeSetting() {
            const body = document.documentElement;
            const isDark = body.getAttribute('data-theme') === 'dark';
            body.setAttribute('data-theme', isDark ? 'light' : 'dark');
            document.getElementById('setting-theme-btn').innerText = isDark ? 'Light' : 'Dark';
        }

        function togglePerformanceSetting() {
            performanceMode = !performanceMode;
            if (performanceMode) {
                document.body.classList.add('performance-mode');
                document.getElementById('setting-perf-btn').innerText = "Fast FPS";
            } else {
                document.body.classList.remove('performance-mode');
                document.getElementById('setting-perf-btn').innerText = "High Quality";
            }
        }

        function toggleShakeSetting() {
            wrongAnswerShake = !wrongAnswerShake;
            document.getElementById('setting-shake-btn').innerText = wrongAnswerShake ? "On" : "Off";
        }

        function toggleMotionSetting() {
            reducedMotion = !reducedMotion;
            if (reducedMotion) {
                document.body.classList.add('reduced-motion');
                document.getElementById('setting-motion-btn').innerText = "On";
            } else {
                document.body.classList.remove('reduced-motion');
                document.getElementById('setting-motion-btn').innerText = "Off";
            }
        }

        // --- SHORTCUTS KEY BINDING ---
        function startBindingKey(action) {
            document.querySelectorAll('.setting-btn').forEach(b => b.classList.remove('binding'));
            activeBindingAction = action;
            const btn = document.getElementById(`hk-${action}`);
            btn.innerText = "Press key...";
            btn.classList.add('binding');
        }

        document.addEventListener('keydown', (e) => {
            if (activeBindingAction) {
                e.preventDefault();
                keybinds[activeBindingAction] = e.key;
                const btn = document.getElementById(`hk-${activeBindingAction}`);
                btn.innerText = e.key === ' ' ? 'Space' : e.key.toUpperCase();
                btn.classList.remove('binding');
                activeBindingAction = null;
                return;
            }

            if (document.querySelector('.modal-overlay.active')) return;

            if (currentMode.startsWith('word-chain') && document.activeElement && document.activeElement.classList.contains('chain-input')) {
                if (e.key === 'Enter') {
                    submitChainGuesses();
                }
                return; 
            }

            if (currentMode.startsWith('connections')) {
                if (e.key === keybinds.submit) submitConnectionsGuess();
                if (e.key === keybinds.randomize) { e.preventDefault(); shuffleConnectionsGrid(); }
                if (e.key === keybinds.restart) { e.preventDefault(); restartConnectionsGame(); }
                if (e.key === keybinds.clear) {
                    document.querySelectorAll('.card.selected').forEach(c => c.classList.remove('selected'));
                    connectionsSelected = [];
                }
            } else if (currentMode.startsWith('word-streak')) {
                const key = e.key.toUpperCase();
                if (key === 'ENTER') {
                    handleStreakKeyPress('ENTER');
                } else if (key === 'BACKSPACE') {
                    handleStreakKeyPress('DELETE');
                } else if (/^[A-Z]$/.test(key)) {
                    handleStreakKeyPress(key);
                }
            } else if (currentMode.startsWith('word-chain')) {
                if (e.key === keybinds.submit) submitChainGuesses();
                if (e.key === keybinds.randomize) { e.preventDefault(); startChainGame(); }
                if (e.key === keybinds.restart) { e.preventDefault(); startChainGame(); }
            }
        });

        // --- LEADERBOARDS & STATS ---
        function loadLeaderboard() {
            const container = document.getElementById('leaderboard-container');
            container.innerHTML = '';
            
            let displayList = [];

            const scoresIndex = localStorage.getItem('profox_scores_index');
            if (scoresIndex) {
                try {
                    const parsed = JSON.parse(scoresIndex);
                    Object.keys(parsed).forEach(name => {
                        displayList.push({ name: name, streak: parsed[name] });
                    });
                } catch(e) {
                    console.log("Error loading leaderboard elements", e);
                }
            }

            displayList.sort((a, b) => b.streak - a.streak);

            if (displayList.length === 0) {
                const li = document.createElement('li');
                li.className = 'leaderboard-item';
                li.style.justifyContent = 'center';
                li.innerHTML = `<span>No players registered yet! Be the first! 👉</span>`;
                container.appendChild(li);
            } else {
                displayList.forEach((entry, idx) => {
                    const li = document.createElement('li');
                    li.className = 'leaderboard-item';
                    if (currentUsername && entry.name.toLowerCase() === currentUsername.toLowerCase()) {
                        li.classList.add('highlight');
                    }
                    li.innerHTML = `
                        <span>#${idx + 1} <strong>${entry.name}</strong></span>
                        <span>${entry.streak} 🔥</span>
                    `;
                    container.appendChild(li);
                });
            }
        }

        function updateLeaderboardData(name, streakVal) {
            saveAccountStats();
            loadLeaderboard();
        }

        function openLeaderboard() {
            saveAccountStats();
            loadLeaderboard();
            document.getElementById('leaderboard-modal').classList.add('active');
        }

        function updateHUDStats() {
            const badge = document.getElementById('hud-stats-badge');
            if (currentMode.startsWith('word-streak')) {
                badge.innerText = `Streak: ${currentStreak}`;
            } else if (currentMode.startsWith('word-chain')) {
                badge.innerText = `Chain Streak: ${currentChainStreak}`;
            } else if (currentMode.startsWith('connections')) {
                badge.innerText = connectionsHardMode ? "Hard Mode" : "Normal Mode";
            }
        }

        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
        }
    </script>
</body>
</html>
