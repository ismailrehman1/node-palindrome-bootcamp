# Palindrome Checker (Node)

**Live site:** https://palindrome-ismail.onrender.com

Type in a word and a Node server tells you if it reads the same backwards. No Express, no frameworks, just the built-in http and fs modules.

The hardest part is the routing, done entirely by hand. Every request gets matched against a list: homepage? CSS file? JS file? Then read the right file off disk and send it back with the correct content type. You really appreciate Express after writing this.

Run it with `node server.js`.
