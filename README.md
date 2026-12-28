# Number guessing game

Play a short guessing game in the terminal.

[![CI](https://github.com/Sohail-AI-Architect/cli_number_guessing_game/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_number_guessing_game/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_number_guessing_game/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_number_guessing_game/issues)

## How it works

The command reads a guess, compares it with a generated number and reports the result.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_number_guessing_game.git
cd cli_number_guessing_game
npm ci --ignore-scripts
npm run build
npm start
~~~

Run another round to try a new number.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
npm run build
node --check dist/index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
